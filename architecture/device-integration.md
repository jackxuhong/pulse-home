# Device integration

What a device app (Pulse Run, Ride, Timer) must do to work with Pulse Hub and Home Assistant. Pulse Run is the working
example. The full list of API calls is in [api.md](api.md).

## Settings on the device

- **Hub address**, e.g. `http://your-hub:8080`. Empty means no hub, and the app must still work.
- **Device name**, lower case, unique in the house. It goes into record ids and MQTT topics, so two machines with the
  same name would mix. Pulse Run's default is `treadmill`.
- **Live data** on or off, and the broker port (1883). The broker's host is taken from the hub address.

## People

- `GET /api/v1/profiles` at start and about every 10 minutes. Cache the result and work from the cache when offline.
- Replace all cached hub people with each good download. Keep device-only people untouched. Ignore an unusable reply.
- Keep only the fields the app needs.
- Show `names[<app language>]` when it is there, otherwise `name`.
- Keep `id` as text.

| Person | Kept on device | Sent to the hub |
|---|---|---|
| From the hub | Yes | Yes |
| Device-only | Yes | No |
| Guest | Yes | Never |

No app sends people to the hub: regulars are added on the hub, everyone else uses Guest
([decision 17](decisions.md)). The hub's API still has the call.

**Promoting** a device-only person or exercise is always the user's choice:

1. `POST /api/v1/profiles/promote` (or `/exercises/promote`) with `device`, a stable `ref`, and the fields. Repeating it
   returns the same entry.
2. The reply has the hub `id`. Workouts can use it straight away, so queue that person's earlier workouts with the new
   id.
3. The person is **not** in `GET /profiles` until an admin approves them. Keep the local copy until then; check
   `GET /api/v1/profiles/:id` for `status`.

## Workouts

1. Save the finished workout on the device first, writing it so that a crash can't leave half a file.
2. If it should be sent, put a copy in the **outbox**.
3. Send the outbox oldest first: after each workout, at start, and every minute.
4. Set `device_time_ms` to the device's clock **at the moment of sending**, not when the workout ended.
5. Act on the reply:

| Reply | Do |
|---|---|
| `200`, `201`, `202`, `204` | Sent. Remove it from the outbox. |
| `409` | The hub already has it. Remove it from the outbox. |
| `400`, `422` | The hub can't accept this record. Set it aside, keep it, and go on to the next. |
| Anything else, or no reply | Stop, keep everything, try again later. |

Workouts from a simulator carry `"simulated": true` and stay on the device unless the user switches sending on.

## How Pulse Ride does it

Pulse Ride follows the rules above, with these choices of its own (in `src/hub.cpp`, `src/record.cpp` and
`src/store.cpp`):

- **Settings:** hub address and device name in `Data\settings.txt`, changed on its Settings screen. The address is built
  in as `http://pulse-hub:8080`, a name and not a number, so the repo holds no home-network address: give the hub that
  name on the home network's DNS, or type the real address in Settings. An empty address means no hub. The device name
  defaults to `bike`.
- **People:** each person is a folder in `Data\`, so a hub person gets one too, with `hub_id` in its `profile.txt`.
  A person already on the tablet is linked to the hub person with the **same name** (any case), so their earlier rides
  become that person's. Name, age and weight then come from the hub and can't be changed on the tablet; a rename on the
  hub renames the folder. Someone the hub stops listing is kept, with their rides, as a person on the tablet only.
  Someone with **another name** on the tablet is linked by hand, in Settings → **Link people** (from 0.11.0): their rides
  move to the hub person's folder and the old person is removed. It can't be undone.
  To put someone from the tablet on the hub, add them there with the same name.
- **Rides:** a hub person's finished ride is saved as its CSV first, then built into a record in `Data\Outbox\`.
  The outbox is sent after each ride, at start and every minute. Ids of rides the hub has go into `Outbox\sent.txt`;
  a ride the hub refuses is kept as `.refused`.
- **Earlier rides:** Settings → **Send earlier rides** queues every saved ride of the hub people that isn't sent or
  waiting. Record ids come from the start time, so a ride is never stored twice.
- **Simulator:** rides on the `--sim` bike are marked `simulated` in their CSV and never sent.
- **Not yet:** live data over MQTT ([open item 7](../requirements/open-items.md)).

## How Pulse Timer does it

In `src/hub.cpp`, and "talking to the hub" in `src/main.cpp`:

- **Settings:** Settings → **Pulse Hub** has the address; none is built in. The device name is `gym-tablet`, changed only
  in `Data\settings.txt`.
- **People:** hub people aren't added by themselves. **Link** asks who each one is on the tablet: someone already there, who
  keeps their history, or someone new. Their name then comes from the hub in the app's language.
- **Exercises:** the tablet keeps a copy of the hub's list, without cardio. Ones it already has are linked by name and keep
  their translated names; the others are added under the hub's one name. One deleted on the hub is hidden, and its history
  stays. Changing the hub's address clears the links, and they are made again by name.
- **Workouts:** no separate outbox. Each workout in the history is marked waiting, sent or refused. They are sent after a
  workout, at start and every minute while the hub is down, but never during a workout.
- **Earlier workouts:** **Send older workouts** marks those of linked people as waiting.
- **Checks:** it asks for the people and exercises first, and sends only if those are a real hub's replies. Redirects are
  off. So another web server at that address can't look like a success.
- **Not yet:** live data over MQTT ([open item 7](../requirements/open-items.md)).

## Clock correction

Some devices have no internet time. If `device_time_ms` differs from the hub's clock by more than 2 minutes
(`PULSE_CLOCK_TOLERANCE_S`), the hub shifts the start time by the whole difference; a smaller difference is left alone.
The hub keeps the original time and the shift.

This is right only if the device clock was equally wrong at the workout and at the upload. A clock that is reset in
between gives a wrong start time, which an admin can correct in the web page.

## Live data (MQTT)

Pulse Run's topics. New apps follow the same pattern with their own name in place of `run`.

| Topic | Payload | QoS | Retained |
|---|---|---|---|
| `pulse/run/<device>/availability` | `online` / `offline` (`offline` is also the last will) | 1 | Yes |
| `pulse/run/<device>/state` | JSON, every 2 s while the app is open | 0 | Yes |
| `homeassistant/sensor/pulse_run_<device>_<key>/config` | Home Assistant discovery, on each connect | 1 | Yes |

```json
{"state": "running", "person": "Sam", "phase": "main", "program": "Hills", "speed_kmh": 8.5, "incline_pct": 4.0,
 "hr": 142, "distance_m": 1200, "elapsed_s": 510, "calories_kcal": 96}
```

- `state` is `idle`, `ready`, `running`, `paused`, `stop_ask` or `finished`.
- `distance_m`, `elapsed_s` and `calories_kcal` cover the main part only.
- Sensor keys: `state`, `person`, `phase`, `speed`, `incline`, `heart_rate`, `distance`, `elapsed`, `calories`.
- The app only publishes; it takes no commands. It sends no login, so the broker must accept anonymous clients.

Payloads for Pulse Ride and Pulse Timer are not defined yet. See [open items](../requirements/open-items.md).
