# Open items

Gaps and mismatches found while collecting these documents from the four repos on 2026-12-22. None has been changed in
the app repos. Remove an item once it is settled, and record the outcome where it belongs.

## Fix before relying on it

| # | Repo | Item | Suggested fix |
|---|---|---|---|
| 1 | run | **A new build can't be installed over an old one.** CI makes a new debug signing key for each build; the 1.0.0 and 1.1.0 builds have different certificates. Android refuses such an update, and uninstalling first deletes the history, settings and unsent runs on the console. | Make one release key, keep it as a GitHub secret, sign every build with it. The first build with it still needs one uninstall. |
| 2 | hub | **Notes after values in `.env.example` break them.** Docker's `--env-file` keeps `# …` after a value as part of it. Removing only the first `#` from those lines turns off TLS (`PGSSL`), stops recycle-bin clean-up (`PULSE_BIN_DAYS`) and turns off clock correction (`PULSE_CLOCK_TOLERANCE_S`). | Put the notes on lines of their own, and have the hub refuse to start on a setting that isn't a number. |
| 3 | hub, run | **No broker comes with the hub,** but Pulse Run has live data on by default and expects a broker on the hub's host. | Decide whether the hub's setup includes one. Until then, follow [operations/hub.md](../operations/hub.md#mqtt-broker). |

## Settle before writing Pulse Ride or Pulse Timer

| # | Repo | Item | Suggested answer |
|---|---|---|---|
| 4 | timer | The scope puts lifts in a `timer` block, but the hub reads sets only from `strength.sets`. As scoped, lifts would be stored but never show as sets. | Send lifts in `strength.sets`; keep plan, rounds and laps in `timer`. |
| 5 | timer | `"activity": "timer"` is filed as `other` unless there are sets or a `kind`. | Send `kind` every time. |
| 6 | ride, timer | Both scopes link to Pulse Run's copy of the record, which has no strength sets, units or `kind`. | Link to [workout-record.md](../architecture/workout-record.md) here. |
| 7 | ride, timer | Live-data topics and payloads aren't defined. | `pulse/ride/<device>/…` and `pulse/timer/<device>/…`, with the same rules as Run. |
| 8 | ride, timer | Language and toolkit for Windows 8.1 aren't chosen. Microsoft ended support for it in January 2023, so current toolkits may not run on it. | Choose once for both apps, and try it on the real tablet first. |

## Smaller gaps

| # | Repo | Item |
|---|---|---|
| 9 | run | No way to promote a device-only person, though the hub has the call and the outbox has the code to queue their earlier runs. |
| 10 | run | Ignores `names`, so a person's Chinese name doesn't show. |
| 11 | run | Ignores the person's `units` and `settings` from the hub, and doesn't send `units` with a workout. |
| 12 | run | Home Assistant discovery sends `object_id`. Users report a warning that it stops working in 2026.4 in favour of `default_entity_id`; whether that happened isn't confirmed. Check the entities on your version. |
| 13 | run | After a pause, sample times on the hub are early by the length of the pause. See [workout-record.md](../architecture/workout-record.md#cardio-samples). |
| 14 | hub | Importers for the older apps' CSV files need a sample export from each device. |
| 15 | hub | `HOST`, `PGSSL_VERIFY`, `PULSE_MAX_UPLOAD`, `PULSE_LOG_REQUESTS` and `PULSE_WEB_DIR` work but aren't in its README. They are in [operations/hub.md](../operations/hub.md#settings). |
| 16 | hub, run | Both keep a copy of the workout record, and the two differ. Once this repo is on GitHub, replace them with a link here. |

## Questions

1. Should the hub serve time (NTP) to devices without internet time? The first scope said it could; nothing since
   mentions it.
2. Is it fine for anyone on the home network, guests included, to see everyone's weight, birth year and heart rate? That
   is how the hub works today.
3. How long should workouts be kept? Today: until someone deletes them.
