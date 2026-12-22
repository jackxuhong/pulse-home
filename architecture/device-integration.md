# Device integration

What a device app (Pulse Run, Ride, Timer) must do to work with Pulse Hub and Home Assistant. Pulse Run is the working
example. The full list of API calls is in the hub's
[docs/api.md](https://github.com/jackxuhong/pulse-hub/blob/main/docs/api.md).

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
| Device-only | Yes | Not until promoted |
| Guest | Yes | Never |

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
