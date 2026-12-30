# Requirements by app

What each app must do on top of the [shared requirements](shared.md). **Done** means it is in the code on 2026-12-22.

## Pulse Hub

| ID | Requirement | State |
|---|---|---|
| H-1 | HTTP API for devices: profiles, exercises, workout upload, promotion | Done |
| H-2 | Web page: people, history, workout charts and sets, exercises, recycle bin | Done |
| H-3 | Exercise library grouped by body part, with a starter set | Done |
| H-4 | Admins can edit workouts and assign unassigned ones to a person | Done |
| H-5 | Deleting a person takes their workouts along; restoring brings them back | Done |
| H-6 | Keep each record exactly as sent | Done |
| H-7 | Import older workouts, with a check before anything is stored | Part: Pulse JSON only |
| H-8 | Runs as one container against an existing Postgres; updates its own tables | Done |
| H-9 | Reports: training calendar, weekly time by activity and heart-rate zone, strength progress, body-part balance and cardio fitness per person | Done |
| H-10 | Export to FIT/TCX, for Strava | Later |
| H-11 | Live data: broker, and live view on the hub | Later |
| H-12 | Coaching | Later |
| H-13 | Weekly and monthly summary emails, for people who turn them on | Done |
| H-14 | A private link per person, to change their own email choices | Done |

## Pulse Run

Safety comes first. The rules, with their exact limits, are in
[SAFETY.md](https://github.com/jackxuhong/pulse-run/blob/main/SAFETY.md), which stays the only copy.

| ID | Requirement | State |
|---|---|---|
| R-1 | Every rule in SAFETY.md holds, on the real motor board and on the simulator | Done |
| R-2 | Drive belt and incline over USB (FitPro board); follow the console's START and STOP keys | Done |
| R-3 | Free run | Done |
| R-4 | Programs: Hills, Rolling hills, Intervals, Pyramid, Long climb; 10-120 minutes, levels 1-5 | Done |
| R-5 | GPX routes: as recorded, reversed, there and back | Done |
| R-6 | Programs and routes drive the incline; pace is only suggested | Done |
| R-7 | Heart rate from a Bluetooth strap, or the hand grips, with zones | Done |
| R-8 | Zwift and similar apps can follow over Bluetooth, read only | Done |
| R-9 | Built-in simulator, clearly marked, never replacing a real board by itself | Done |
| R-10 | Can start when the console turns on | Done |
| R-11 | Keep at least the latest 1,000 runs on the device | Done |

A run is saved only if its main part lasted at least a minute or covered at least 200 m.

## Pulse Ride

Ported from [Echelon Console](https://github.com/jackxuhong/echelon_win) 1.2.2 on 2026-12-23, and the hub link added
the same day. **Ported** = in the code; CI builds it, draws its screens with a simulated bike and tries the installer,
but Pulse Ride itself hasn't been tried on the tablet or the bike yet. Echelon Console, the same code, is in use there.
**Done** for the hub link = in the code and tried in CI against a stand-in hub, with each record checked by the hub's own
code; not yet against the real hub.

| ID | Requirement | State |
|---|---|---|
| B-1 | Native app for the bike's Windows 8.1 touch tablet, replacing today's app; its data copied on first install | Ported |
| B-2 | Read cadence and resistance over Bluetooth, set resistance; speed and power worked out from them | Ported |
| B-3 | Free ride, and preset programs: Hills, Intervals, Pyramid, Fat burn, Cardio; 20-45 minutes | Ported |
| B-4 | Heart rate from a Bluetooth strap, with zones; Fat burn and Cardio steer resistance by heart rate | Ported |
| B-5 | "Who's riding?" home screen; ride screen with tiles, chart, pause and end; history per person | Ported |
| B-6 | GPX routes: resistance follows the road's grade for the rider's weight | Ported |
| B-7 | Updates itself from the repo's GitHub Releases | Ported |
| B-8 | Hub link: people from the hub, rides sent from an outbox; address and name in Settings | Done |
| B-9 | Live data: cadence, power, resistance, heart rate | Planned |
| B-10 | Send old rides from the tablet to the hub | Done |

The programs differ from the first scope, which named Pulse Run's four (Hills, Intervals, Pyramid, Long climb). The
port keeps the bike app's own; see [open items](open-items.md).

Its records are described in [workout-record.md](../architecture/workout-record.md#pulse-rides-records), and how it
works with the hub in [device-integration.md](../architecture/device-integration.md#how-pulse-ride-does-it).

## Pulse Timer

Ported from [GymClock](https://github.com/jackxuhong/gym_clock) 2.3.0. **Ported** = in the code, and the app runs on the
tablet; each function hasn't been checked there one by one. **Done** for the hub link = tried on the tablet, and in CI
against the real hub's code.

| ID | Requirement | State |
|---|---|---|
| T-1 | Native app for the gym's Windows 8.1 touch tablet, replacing today's app | Ported |
| T-2 | Large clock; interval and round timers from work and rest plans | Ported |
| T-3 | Count laps and rounds as you go | Ported |
| T-4 | Log lifts by exercise and set | Ported |
| T-5 | The languages of today's app | Ported |
| T-8 | Hub link: people from the hub, finished workouts sent, waiting while it is down; its address in Settings | Done |
| T-6 | Live data: time left, round, what's next | Planned |
| T-7 | Send old sessions from the tablet to the hub | Done |

Not in scope: heart rate. Its records are described in
[workout-record.md](../architecture/workout-record.md#pulse-timers-records), and how it works with the hub in
[device-integration.md](../architecture/device-integration.md#how-pulse-timer-does-it).
