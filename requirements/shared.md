# Shared requirements

What holds for every Pulse app, and how far each one is. Collected from the four repos' scopes and code on 2026-12-22.

**Done** = in the code · **Part** = some of it is · **Planned** = in the app's scope, no code yet · **No** = not there,
and see [open items](open-items.md) · **–** = doesn't apply

| ID | Requirement | Hub | Run | Ride | Timer |
|---|---|---|---|---|---|
| **People** | | | | | |
| S-1 | People are managed on the hub; devices download and cache them | Done | Done | Done | Done |
| S-2 | A device has a Guest, whose workouts never leave it | – | Done | Done | Done |
| S-3 | A device can keep people of its own; they stay on it. Regulars are added on the hub ([decision 17](../architecture/decisions.md)) | – | Done | Done | Done |
| S-4 | A promoted person or exercise waits for an admin's approval | Done | – | – | – |
| S-5 | A person's email address and email choices never reach a device | Done | Done | Done | Done |
| S-6 | Names show in the app's language when the hub has one | Done | No | Done | Done |
| **Workouts** | | | | | |
| S-7 | Finished workouts are sent as [`pulse.workout/1`](../architecture/workout-record.md) | Done | Done | Done | Done |
| S-8 | A device works fully with the hub down, and sends waiting workouts later | – | Done | Done | Done |
| S-9 | Sending a workout twice never duplicates or changes it | Done | Done | Done | Done |
| S-10 | Warm-up and cool-down are left out of the stats | – | Done | Part | – |
| S-11 | Test and simulator workouts stay out of real history | Done | Done | Done | – |
| S-12 | Start times are right even when a device clock is off | Done | Done | Done | Done |
| S-13 | Older history can be brought in once, without duplicates | Part | – | Done | Done |
| **Units and look** | | | | | |
| S-14 | Stored in metric; shown in metric or imperial | Done | Done | Part | Done |
| S-15 | Weights show in the unit they were lifted in | Done | – | – | Part |
| S-16 | Layouts come from the real screen size; nothing is stretched | – | Done | Part | Planned |
| S-17 | The Pulse look: amber on dark slate, one palette (below) | Done | Done | Done | Done |
| **Live data** | | | | | |
| S-18 | Live state over MQTT, found by Home Assistant on its own | – | Done | Planned | Planned |
| **Heart rate** | | | | | |
| S-23 | A heart-rate strap is connected only from the start of a workout to its end, so other apps can use it. A workout left paused for 2 minutes lets it go until it goes on | – | Done | Done | – |
| **Safety, privacy and access** | | | | | |
| S-19 | Nothing outside the app can control a machine | Done | Done | Done | – |
| S-20 | Changing or deleting shared data needs the admin password | Done | – | – | – |
| S-21 | Deletes can be undone for 30 days | Done | – | – | – |
| S-22 | No personal data, passwords or network details in any repo | Done | Done | Done | Done |

Notes:

- **Ride (2026-12-23):** S-2, Guest rides aren't kept at all. S-3, a hub person with the same name as
  one on the tablet takes them over. S-6, the app is in English, so it shows
  `names.en`, or else `name`. S-10, the records count the main part only, but the summary screen and the saved CSV
  include warm-up and cool-down ([open item 17](open-items.md)). S-11, `--sim` rides are marked and never sent.
  S-14, metric only. S-16, one 1366x768 layout scaled evenly to the screen, with bars at the sides if the shape differs:
  nothing is stretched, but nothing reflows either. The hub link has been tried only against a stand-in hub in CI.
- **S-23 (2026-12-29):** in the code of both apps, not yet tried with a real strap going from one to the other.
- **S-13, Hub:** the importer reads Pulse JSON only. The older apps' CSV files need a sample export from each device.
- **Timer (2026-12-27):** S-15, weights are
  sent in the unit chosen in Settings at the time of sending, not at the time of the lift. The hub link has been tried on
  the tablet and against the real hub's code in CI.

## Palette

The same values are in the hub's `web/src/styles.css` and Pulse Run's `Kit.kt`.

| Use | Colour | Use | Colour |
|---|---|---|---|
| Background | `#0E1417` | Accent (amber) | `#FFB547` |
| Panel | `#172127` | Text on accent | `#241703` |
| Panel, raised | `#1E2A31` | Good | `#5FD38D` |
| Line | `#26333A` | Bad | `#FF6159` |
| Text | `#EEF3F4` | Blue | `#4FA3FF` |
| Muted text | `#8798A0` | Zone 1 | `#8AA7B6` |

Heart-rate zones 0 to 5 use line, zone 1, blue, good, accent, bad.

## Not in scope for now

Any cloud service, riding against other people, and coaching. Coaching is listed as "later" for the hub.
