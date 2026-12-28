# Pulse Home

Shared documents for the Pulse apps: what they must do, how they fit together, and how to run them. Documents only, no
code.

| Repo | What it is | Runs on | State (2026-12-22) |
|---|---|---|---|
| [pulse-hub](https://github.com/jackxuhong/pulse-hub) | Home server: profiles, exercises, workout history, web page | Docker + Postgres | 0.1.0, no version tagged yet |
| [pulse-run](https://github.com/jackxuhong/pulse-run) | Treadmill app | Treadmill console, Android 7+ | 1.1.0, no version tagged yet |
| [pulse-ride](https://github.com/jackxuhong/pulse-ride) | Exercise bike app | Windows 8.1 tablet | Ported from Echelon Console 1.2.2 on 2026-12-23, with the hub link (people and rides, no live data yet); not yet tried on the tablet, no version tagged yet |
| [pulse-timer](https://github.com/jackxuhong/pulse-timer) | Gym timer | Windows 8.1 tablet | 1.0.0, released 2026-12-27. Ported from GymClock, with the hub link (people and workouts, no live data yet) |

## Documents

**Architecture**
- [overview.md](architecture/overview.md): the parts, how data moves, where it is stored, who can do what
- [device-integration.md](architecture/device-integration.md): what a device app must do to work with the hub; live data
- [api.md](architecture/api.md): every hub API call
- [workout-record.md](architecture/workout-record.md): the shared `pulse.workout/1` format
- [decisions.md](architecture/decisions.md): the choices that shape all the apps, and why

**Requirements**
- [shared.md](requirements/shared.md): what holds for every app, and how far each one is
- [apps.md](requirements/apps.md): what each app must do
- [open-items.md](requirements/open-items.md): gaps, mismatches between repos, and questions to settle

**Operations**
- [hub.md](operations/hub.md): install, configure, upgrade, back up and troubleshoot the hub; the MQTT broker
- [devices.md](operations/devices.md): install, set up, update and troubleshoot the device apps
- [releases.md](operations/releases.md): builds, versions and the order to release in

## What goes where

- **Here:** anything two or more repos depend on.
- **In the app's repo:** anything only that app needs, such as its build steps and Pulse Run's
  [safety rules](https://github.com/jackxuhong/pulse-run/blob/main/SAFETY.md). Link to it from here; don't copy it.
- **When a shared contract changes,** change it here first, then in the apps.
- **Never here:** real names, workout data, passwords, or home-network addresses. All Pulse repos are
  public.

## Licence

MIT. See [LICENSE](LICENSE).
