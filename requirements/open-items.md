# Open items

Gaps and mismatches found while collecting these documents from the four repos on 2026-12-22. Remove an
item once it is settled, and record the outcome where it belongs. Numbers are not reused.

## Fix before relying on it

| # | Repo | Item | Suggested fix |
|---|---|---|---|
| 1 | run | **A new build can't be installed over an old one.** CI makes a new debug signing key for each build; the 1.0.0 and 1.1.0 builds have different certificates. Android refuses such an update, and uninstalling first deletes the history, settings and unsent runs on the console. | Make one release key, keep it as a GitHub secret, sign every build with it. The first build with it still needs one uninstall. **Parked on 2026-12-22:** Pulse Run is in daily use, so it isn't changed for now. |
| 2 | hub | **Notes after values in `.env.example` break them.** Docker's `--env-file` keeps `# …` after a value as part of it. Removing only the first `#` from those lines turns off TLS (`PGSSL`), stops recycle-bin clean-up (`PULSE_BIN_DAYS`) and turns off clock correction (`PULSE_CLOCK_TOLERANCE_S`). | Put the notes on lines of their own, and have the hub refuse to start on a setting that isn't a number. |
| 3 | hub, run | **No broker comes with the hub,** but Pulse Run has live data on by default and expects a broker on the hub's host. | Decide whether the hub's setup includes one. Until then, follow [operations/hub.md](../operations/hub.md#mqtt-broker). |

## Settle before writing Pulse Ride or Pulse Timer

| # | Repo | Item | Suggested answer |
|---|---|---|---|
| 4 | timer | The scope puts lifts in a `timer` block, but the hub reads sets only from `strength.sets`. As scoped, lifts would be stored but never show as sets. | Send lifts in `strength.sets`; keep plan, rounds and laps in `timer`. |
| 5 | timer | `"activity": "timer"` is filed as `other` unless there are sets or a `kind`. | Send `kind` every time. |
| 7 | ride, timer | Live-data topics and payloads aren't defined. | `pulse/ride/<device>/…` and `pulse/timer/<device>/…`, with the same rules as Run. |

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
| 16 | ride | Programs differ from the first scope: the bike app has Hills, Intervals, Pyramid, Fat burn and Cardio, not Pulse Run's Long climb. Its Hills and Pyramid are fixed resistance steps, not Run's lengths and levels 1-5. Keep the bike's set, or line them up with Run? |
| 17 | ride | Warm-up and cool-down count in the totals on the summary screen and in the saved CSV. The records sent to the hub count the main part only, so the two can differ. |
| 19 | ride | No way to promote a person kept on the tablet. A person already there is linked by name when the hub lists someone with the same name. |
| 20 | ride, run | Pulse Ride has `http://pulse-hub:8080` built in as the hub address; Pulse Run has none. Give the hub that DNS name, or set the address on each device. |

## Questions

1. Should the hub serve time (NTP) to devices without internet time? The first scope said it could; nothing since
   mentions it.
2. Is it fine for anyone on the home network, guests included, to see everyone's weight, birth year and heart rate? That
   is how the hub works today.
3. How long should workouts be kept? Today: until someone deletes them.
