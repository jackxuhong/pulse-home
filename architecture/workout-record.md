# Workout record: `pulse.workout/1`

The one format every Pulse app uses to send a finished workout to `POST /api/v1/workouts`. This is the only
copy. The code behind it is the hub's `server/records.js`, and Pulse Run's `WorkoutRecord.kt` and `Session.kt`.

## Example

```json
{
  "format": "pulse.workout/1",
  "id": "run-treadmill-1765400000000",
  "app": "pulse-run",
  "app_version": "1.1.0",
  "device": "treadmill",
  "person": {"id": "7", "name": "Sam"},
  "activity": "treadmill",
  "simulated": false,
  "program": {"kind": "plan", "name": "Hills"},
  "started_at_ms": 1765400000000,
  "device_time_ms": 1765403600000,
  "duration_s": 1800,
  "moving_s": 1795,
  "ended": "complete",
  "distance_m": 4210,
  "calories_kcal": 312,
  "climb_m": 96.4,
  "hr": {"avg": 142, "max": 168, "zone_s": [0, 60, 420, 900, 400, 20], "max_hr": 185},
  "treadmill": {"avg_speed_kmh": 8.4, "max_speed_kmh": 9.5, "avg_incline_pct": 4.1, "max_incline_pct": 8.0},
  "samples": {
    "fields": ["t", "phase", "speed_kmh", "incline_pct", "hr", "distance_m"],
    "phases": ["warmup", "main", "cooldown", "finished"],
    "rows": [[0, 0, 3.0, 0.0, 98, 0], [1, 0, 3.1, 0.0, 99, 1]]
  }
}
```

## Shared core

| Field | Required | Meaning |
|---|---|---|
| `format` | yes | `"pulse.workout/1"` |
| `id` | yes | Unique and never changes. 1-200 of `A-Z a-z 0-9 . _ : @ -`. Pattern: `<app>-<device>-<start ms>` |
| `activity` | yes | `treadmill`, `bike`, `strength`, … (up to 60 characters) |
| `started_at_ms` | yes | When Start was pressed, by the device's clock, in ms since 1970 |
| `duration_s` | yes | Length of the main part in seconds, 0 to 7 days |
| `device_time_ms` | no, but always send it | The device's clock when sending; used for [clock correction](device-integration.md#clock-correction) |
| `kind` | no | `cardio`, `strength` or `other`. See below |
| `person` | no | `{"id", "name"}`. `id` is a hub profile id (digits). An unknown id is stored as unassigned; an id that isn't digits is refused |
| `app`, `app_version`, `device` | no | Who sent it |
| `units` | no | `metric` (default) or `imperial`: how to show it. The values are metric either way |
| `simulated` | no | `true` for test runs; left out of history |
| `program` | no | `{"kind", "name"}`. Pulse Run uses the kinds `free`, `plan` and `route` |
| `moving_s` | no | Seconds of the main part with the machine moving |
| `ended` | no | `complete`, or `early` when stopped before the program finished |
| `distance_m`, `calories_kcal`, `climb_m` | no | For the main part |
| `hr` | no | `{"avg", "max", "zone_s", "max_hr"}`, or `null` when there was no reading |
| `notes` | no | Free text, up to 2,000 characters |
| `<activity>` | no | Summary block named after the activity, e.g. `treadmill`; kept as the workout's details |

**Kind.** When left out, the hub works it out from `activity`: `treadmill`, `run`, `walk`, `bike`, `ride`, `cycling`,
`row`, `rowing`, `elliptical`, `cardio`, `hiit` and `jump rope` are cardio; `strength`, `weights`, `lifting` and
`circuit`, or any record with a `strength` block, are strength; the rest is `other`. Send `kind` for anything new.

**Heart-rate zones.** `zone_s` is seconds in zones 0 to 5: below 50 %, 50-60, 60-70, 70-80, 80-90, and 90 % and up of
`max_hr`.

## Cardio: `samples`

One row per data point, up to 200,000 rows. Pulse Run sends one a second.

- **Time** is `t` in seconds or `t_ms` in milliseconds, counted from the start. Two rows with the same time keep the
  last.
- **`phase`** is a position in `phases`.
- **Known columns:** `phase`, `hr` (0 = no reading), `speed_kmh`, `incline_pct`, `power_w`, `cadence_rpm`,
  `resistance`, `distance_m`, `elevation_m`. `hr`, `power_w`, `cadence_rpm` and `resistance` are stored as whole numbers.
  Any other column is kept as extra.

Two things to know when reading Pulse Run's data:

- **Samples cover all phases; the totals don't.** Warm-up and cool-down are in the samples, but `duration_s`,
  `distance_m` and the other stats are the main part only. The last sample's `distance_m` is therefore larger than the
  record's.
- **Time stops while the belt is stopped.** `t` counts active seconds, so after a pause a point's clock time on the hub
  is early by the length of the pause.

## Pulse Ride's records

`"app": "pulse-ride"`, `"activity": "bike"`, `"kind": "cardio"`, id `ride-<device>-<start ms>`.

- **`program`:** `{"kind": "free"}`, `{"kind": "plan", "name": "Hills", "length_min": 30}` or
  `{"kind": "route", "name": "…", "length_km": 4.6}`.
- **Totals** are the main part, as for Pulse Run: `duration_s` is its seconds of riding, `moving_s` those with the pedals
  turning. Calories come from power and weight; `climb_m` only for routes.
- **`bike` block:** `avg_power_w`, `max_power_w`, `avg_cadence_rpm`, `max_cadence_rpm`, `avg_speed_kmh`, `max_speed_kmh`,
  `avg_resistance`, `max_resistance`, and `total_s`, the whole ride with warm-up, cool-down and pauses.
- **Samples:** one a second of riding, warm-up and cool-down included: `t`, `phase`, `cadence_rpm`, `speed_kmh`,
  `power_w`, `resistance`, `hr`, `distance_m`, and `elevation_m` on routes. As with Pulse Run, `t` stops during pauses.

## Strength: `strength.sets`

```json
"strength": {
  "sets": [
    {"exercise_id": "13", "exercise": "Dumbbell curl", "reps": 12, "weight": 25, "unit": "lb"},
    {"exercise": "Back squat", "reps": 5, "weight": 80, "unit": "kg", "rest_s": 90},
    {"exercise": "Push-up", "reps": 20}
  ]
}
```

- Each set needs `exercise` or `exercise_id` (from `GET /api/v1/exercises`). Without an id, the name is matched to the
  library, ignoring case. A name that isn't there is kept as text.
- Weight is `weight` with its `unit` (`kg` or `lb`; `kg` when left out), or `weight_kg` alone. Leave it out for
  body-weight exercises.
- Optional: `duration_s`, `rest_s`, `hr_avg`. Other fields are kept as extra. Up to 2,000 sets.

A record can have both `samples` and `strength`.

## Pulse Timer's records

Pulse Timer sends a strength session as `"activity": "strength"` with `strength.sets`. Every other timer is
`"activity": "timer"`, `"kind": "other"`, with the timer as its `program` (`kind` is the mode, `name` its name) and a
summary block:

```json
"timer": {"mode": "tabata", "warmup_s": 10, "work_s": 20, "rest_s": 10, "rounds": 8, "rounds_done": 6}
```

- `mode` is `stopwatch`, `countdown`, `amrap`, `emom`, `tabata` or `custom`. Fields the mode doesn't use are left out.
- `rounds` is the plan; `rounds_done` is what was done.
- `custom` has `sets`, `set_rest_s` and `steps`: `[{"kind": "work", "s": 40, "name": "Row"}, …]`, one round of them.
- `laps_ms` is the time on the clock at the end of each lap, in ms from the end of the warm-up. A lap's own time is the
  difference from the one before.
- `duration_s` is the whole workout here, warm-up included, as the tablet shows it.
- `rest_s` on a set is the rest that was planned after it.
- A set has `exercise` and, from version 1.1.0, `exercise_id` when the exercise is linked to the hub's.

## Replies

`201` stored · `409` already stored, count it as sent · `422` problems, listed in `details` · `400` not JSON ·
`413` too large (over 25 MB by default).

## Changing the format

- New **optional** fields and sample columns can be added under `pulse.workout/1`. The hub keeps what it doesn't know in
  the original record.
- Renaming or removing a field, changing its meaning or unit, or making it required needs a new format name. The hub must
  accept both before any app sends the new one.
