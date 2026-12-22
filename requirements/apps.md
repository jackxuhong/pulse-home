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
| H-9 | Reports: trends and heart-rate zones per person | Later |
| H-10 | Export to FIT/TCX, for Strava | Later |
| H-11 | Live data: broker, and live view on the hub | Later |
| H-12 | Coaching | Later |

## Pulse Run

Safety comes first. The rules, with their exact limits, are in
[SAFETY.md](https://github.com/jackxuhong/pulse-run/blob/main/SAFETY.md), which stays the only copy.

| ID | Requirement | State |
|---|---|---|
| R-1 | Every rule in SAFETY.md holds, on the real motor board and on the simulator | Done |
| R-2 | Drive belt and incline over USB (FitPro board); follow the console's START and STOP keys | Done |
| R-3 | Free run | Done |
| R-4 | Programs: Hills, Intervals, Pyramid, Long climb; 10-120 minutes, levels 1-5 | Done |
| R-5 | GPX routes: as recorded, reversed, there and back | Done |
| R-6 | Programs and routes drive the incline; pace is only suggested | Done |
| R-7 | Heart rate from a Bluetooth strap, or the hand grips, with zones | Done |
| R-8 | Zwift and similar apps can follow over Bluetooth, read only | Done |
| R-9 | Built-in simulator, clearly marked, never replacing a real board by itself | Done |
| R-10 | Can start when the console turns on | Done |
| R-11 | Keep at least the latest 1,000 runs on the device | Done |

A run is saved only if its main part lasted at least a minute or covered at least 200 m.

## Pulse Ride

No code yet. From the [scope](https://github.com/jackxuhong/pulse-ride):

| ID | Requirement | State |
|---|---|---|
| B-1 | Native app for the bike's Windows 8.1 touch tablet, replacing today's app | Planned |
| B-2 | Read cadence, speed, power and resistance over Bluetooth; set resistance | Planned |
| B-3 | Free ride, and the same four programs as Pulse Run | Planned |
| B-4 | Heart rate from a Bluetooth strap, with zones | Planned |
| B-5 | "Who's riding?" home screen; ride screen with tiles, chart, pause and end | Planned |
| B-6 | Send old rides from the tablet to the hub | Planned |

Its records use `"app": "pulse-ride"`, `"activity": "bike"`, a `bike` block, and samples with `cadence_rpm`, `power_w`
and `resistance`. The hub already stores all of these.

## Pulse Timer

Ported from [GymClock](https://github.com/jackxuhong/gym_clock) 2.3.0. **Ported** = in the code, and the app runs on the
tablet; each function hasn't been checked there one by one.

| ID | Requirement | State |
|---|---|---|
| T-1 | Native app for the gym's Windows 8.1 touch tablet, replacing today's app | Ported |
| T-2 | Large clock; interval and round timers from work and rest plans | Ported |
| T-3 | Count laps and rounds as you go | Ported |
| T-4 | Log lifts by exercise and set | Ported |
| T-5 | The languages of today's app | Ported |
| T-6 | Live data: time left, round, what's next | Planned |
| T-7 | Send old sessions from the tablet to the hub | Planned |

Not in scope: heart rate. How lifts are sent is an [open item](open-items.md).
