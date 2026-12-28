# Architecture overview

Pulse is a set of home-gym apps, each on its own machine, around one server on the home network. There is no cloud
service. The one thing that can leave the home is a summary email, for people who turn it on.

```mermaid
flowchart LR
  subgraph gym[Gym devices]
    run["Pulse Run<br/>treadmill, Android"]
    ride["Pulse Ride<br/>bike, Windows"]
    timer["Pulse Timer<br/>gym timer, Windows"]
  end
  subgraph server[Home server]
    hub["Pulse Hub<br/>API + web page, :8080"]
    mqtt["MQTT broker<br/>:1883 (set up separately)"]
  end
  pg[("Postgres")]
  browser[Browser]
  ha[Home Assistant]
  zwift["Zwift and similar"]
  resend["Resend<br/>(email, optional)"]

  run -->|HTTP| hub
  ride -->|HTTP| hub
  timer -->|HTTP| hub
  run -->|live data| mqtt
  ride -.->|live data| mqtt
  timer -.->|live data| mqtt
  hub --> pg
  hub -->|opt-in summary emails| resend
  browser -->|HTTP| hub
  ha -->|subscribes| mqtt
  run -->|"Bluetooth, read only"| zwift
```

Solid lines exist today; dotted lines are planned.

## Principles

1. **Devices start every connection.** The hub never calls a device, so no opening from the server into the device
   network is needed.
2. **Offline first.** A device works from its cached people and keeps finished workouts until the hub has them.
3. **The hub owns shared data.** Profiles and the exercise library are edited on the hub; devices hold copies.
4. **Uploads only add.** A record is keyed on its `id`. Sending it again is harmless and never changes what is stored.
5. **Keep what was sent.** The hub stores the original record beside the parsed one.
6. **Metric inside.** Values are stored in metric, with the unit as entered kept where it matters.
7. **Machine safety is local.** The hub and outside apps can't control a machine.

## The parts

| Part | Built with | Main pieces |
|---|---|---|
| Pulse Hub | Node 22, Express 5, React 19 (Vite), Postgres 13+ | `server/` API, `web/` page, `db/migrations/` schema; one Docker image |
| Pulse Run | Kotlin, Android 7+ (API 24), Eclipse Paho for MQTT | `core` (protocol, safety, workouts; no Android needed) and `app` (USB, Bluetooth, hub link, screens) |
| Pulse Timer | C++17, Win32, Direct2D; one exe, Windows 8.1+ (32-bit). Hub link without live data | `engine.h` (timers), `store.cpp` (files on the tablet), `hub.cpp` (people, workouts as records), `main.cpp` (screens, when to sync) |
| Pulse Ride | C++17, Win32, Direct2D, Win32 Bluetooth LE; one exe, Windows 8.1+ (32-bit). Hub link without live data | `workout.h` (rides, presets, power), `bike.cpp` (bike and strap), `store.cpp` (files on the tablet), `record.cpp` (rides as records), `hub.cpp` (people, outbox), `main.cpp` (screens) |
| MQTT broker | Mosquitto, as named in the hub's first scope | Not part of the hub's image. Devices expect it on the hub's host name |

## How data moves

**A finished workout**

```mermaid
sequenceDiagram
  participant D as Device
  participant O as Outbox (on device)
  participant H as Pulse Hub
  participant P as Postgres
  D->>O: save the finished workout
  loop every minute and after each workout, oldest first
    O->>H: POST /api/v1/workouts, stamped with the device clock
    H->>H: check, correct the start time, split into core, samples and sets
    H->>P: store everything in one transaction
    H-->>O: 201 stored, or 409 already stored
    O->>O: remove from the outbox
  end
```

**People.** The device downloads `GET /api/v1/profiles` at start and then about every 10 minutes, and replaces its
cached hub people. People kept on that device only are left alone.

**Live data.** While a device app is open it publishes its state to the broker every 2 seconds. Home Assistant finds
the sensors by itself. The hub takes no part in this and stores none of it.

Details: [device-integration.md](device-integration.md) and [workout-record.md](workout-record.md).

## What the hub stores

```mermaid
erDiagram
  profiles |o--o{ workouts : "does"
  workouts ||--o{ workout_samples : "cardio points"
  workouts ||--o{ workout_sets : "strength sets"
  exercises |o--o{ workout_sets : "used in"
```

| Table | Holds |
|---|---|
| `profiles` | People, with `status` `active` or `pending` (waiting for approval) |
| `exercises` | The library, grouped by body part; live names are unique, ignoring case |
| `workouts` | One row per workout: shared core in columns, summary block in `details`, the original in `raw` |
| `workout_samples` | One row per data point; unknown columns go in `extra` |
| `workout_sets` | One row per set, with kilograms and the weight and unit as lifted |
| `mail_log` | One row per summary email, so none is sent twice |
| `settings` | Admin password hash and session secret |
| `schema_migrations` | Migrations already applied |

A workout with no known person is **unassigned**. Deleted profiles, exercises and workouts have `deleted_at` set (the
recycle bin) and are removed for good after 30 days by default. The schema itself is in
[pulse-hub/db/migrations](https://github.com/jackxuhong/pulse-hub/tree/main/db/migrations).

## Who can do what

| | Anyone on the network | Admin password |
|---|---|---|
| See profiles, workouts, exercises, recycle bin | Yes | Yes |
| See a person's email | No | Yes |
| Upload a workout; send a person or exercise for approval | Yes | Yes |
| Add, edit, approve, delete, restore, import | No | Yes |
| Turn a person's summary emails on | Only with that person's private link | Turn off only |

**The home network is the security boundary.** Traffic is plain HTTP and MQTT, so the admin password and heart-rate data
cross the network unencrypted, and anyone on it can read the family's history. Don't expose port 8080 or 1883 to the
internet. For access from outside, use a VPN into the home network.
