# Pulse Hub API

Base path `/api/v1`. JSON in and out. Ids are strings in responses.

**Open** calls need nothing. **Admin** calls need `Authorization: Bearer <token>`, where the token comes from
`POST /admin/login` (or `/admin/setup`) and lasts `PULSE_ADMIN_SESSION_HOURS`. Changing the password ends every
token. Errors look like `{"error": "...", "details": [...]}`.

## For devices (open)

| Call | What it does |
|---|---|
| `GET /profiles` | `{"profiles": [...], "server_time_ms"}`. Each profile: `id, name, names, age, birth_year, sex, weight_kg, weight, weight_unit, height_cm, max_hr, units, settings, status`. Only approved people, oldest first (no birth year: last); email is never sent to devices. `settings` holds per-device presets, keyed by device kind (e.g. `{"treadmill": {...}}`). `names` holds the name per language (`en`, `zh`), e.g. `{"zh": "奶奶"}`: show `names[app language]`, or `name` if it isn't there. |
| `GET /profiles/:id` | One profile; a device can use it to see whether a promoted person has been approved (`status`). |
| `GET /exercises` | `{"body_parts": [...], "exercises": [{id, name, body_part, kind, default_unit, notes, status}]}`, grouped by body part. |
| `POST /workouts` | One `pulse.workout/1` record ([format](workout-record.md)). `201` stored, `409` already stored (treat as sent), `422` the record has problems (listed in `details`), `400` not JSON. |
| `POST /profiles/promote` | `{device, ref, name, names, age or birth_year, weight + weight_unit, sex, max_hr, units}`. Creates a person waiting for approval (`201`), or returns the one already sent with the same `device` + `ref` (`200`). Workouts can be uploaded for its `id` straight away. |
| `POST /exercises/promote` | `{device, ref, name, body_part, kind, default_unit}`. Same idea; an existing exercise with the same name is returned instead of a new one. |
| `GET /health` | `{"ok": true, "version", "server_time_ms"}` |

Workouts for an id the hub doesn't know are stored as **unassigned** (never refused), with the name the device sent;
an admin assigns them in the web page. Workouts for a person in the recycle bin go to the bin with them.

## Reading (open)

| Call | What it does |
|---|---|
| `GET /workouts` | Newest first. Query: `profile` (id or `none`), `kind`, `activity`, `from`, `to`, `before` (ISO date or ms), `simulated=include|only` (simulator runs are left out by default), `limit` (≤ 500). |
| `GET /profiles/:id/history` | `{workouts: [...]}`, oldest first, all of them unless `from` or `to` is given: `id, kind, activity, program, source, units, started_at, duration_s, moving_s, distance_m, calories_kcal, climb_m, hr_avg, hr_max, hr_zone_s, avg_speed_kmh, avg_power_w, avg_incline_pct, set_count`. No simulator runs. For the charts. |
| `GET /profiles/:id/sets` | `{sets: [...]}`, the same way: `workout_id, started_at, exercise_id, exercise, body_part, reps, weight_kg, weight_value, weight_unit, duration_s`. A set sent with only a name is matched to the library by name; `exercise_id` and `body_part` are `null` when it isn't there. |
| `GET /workouts/:id` | Core fields, `samples: {fields, rows}` (only columns with data; `t_ms` from the start), `sets: [...]`. |
| `GET /workouts/:id/raw` | The record exactly as the device sent it. |
| `GET /summary` | Per person: workouts and seconds in the last 7 and 30 days, all-time count, last workout; plus the unassigned count. |
| `GET /bin` | `{days, items: [{type, id, label, deleted_at, purge_at}]}` |
| `GET /admin/status` | `{configured, source: "env"|"hub"|null, unlocked}` |
| `GET /import/formats` | Importers the hub has. |

## Admin password

| Call | What it does |
|---|---|
| `POST /admin/setup` | `{password}`. Only while no password is set. Returns `{token, expires_at}`. |
| `POST /admin/login` | `{password}` → `{token, expires_at}`. Five wrong tries from one address in ten minutes locks it out for ten minutes (`429`). |
| `POST /admin/password` (admin) | `{current, password}`. Not available when the password comes from `PULSE_ADMIN_PASSWORD`. |

## Private links and email choices

A person's **private link** is `<hub address>/#/me/<token>`. Send the token as `Authorization: Bearer <token>`. It works
for that person's own calls below and nothing else, until an admin resets it. Devices don't use these calls.

| Call | What it does |
|---|---|
| `GET /me` (private link) | `{id}`: whose link it is. `401` if it was reset or the person was deleted. |
| `GET /profiles/:id/mail` (private link or admin) | `{configured, has_address, weekly, monthly}`. An admin also gets `link_path`, the private link without the hub's address. |
| `PATCH /profiles/:id/mail` (private link or admin) | `{weekly?, monthly?}`, true or false. An admin can only turn them off (`403`). |
| `POST /profiles/:id/mail/test` (admin) | Sends the last summary again, marked as a test. Only to someone who has turned emails on (`409`). |
| `POST /profiles/:id/link/reset` (admin) | Makes a new link; the old one stops working. |
| `GET /mail/status` (admin) | `{configured, log}`: the latest 20 emails, each `sent`, `failed` with its `error`, or `sending`. |

## Changes (admin)

| Call | What it does |
|---|---|
| `POST /profiles`, `PATCH /profiles/:id` | Fields as in `GET /profiles`, plus `email`. `names` replaces the whole map. Weight as `weight` + `weight_unit` (kg/lb), or `weight_kg`. |
| `POST /profiles/:id/approve` | Approves a promoted person. |
| `DELETE /profiles/:id` | Person and their workouts to the recycle bin. |
| `POST /exercises`, `PATCH /exercises/:id`, `POST /exercises/:id/approve`, `DELETE /exercises/:id` | Same for exercises. |
| `PATCH /workouts/:id` | Any of `profile_id, activity, kind, started_at, duration_s, distance_m, calories_kcal, hr_avg, hr_max, notes, simulated, units`, and `sets` (replaces all sets: `[{exercise_id?, exercise_name, reps, weight_value, weight_unit, duration_s}]`). |
| `DELETE /workouts/:id` | To the recycle bin. |
| `POST /bin/:type/:id/restore` | `type` is `profile`, `exercise` or `workout`. |
| `DELETE /bin/:type/:id` | Removes it for good now. Anything older than `PULSE_BIN_DAYS` is removed every hour anyway. |
| `POST /import` | `{content, filename, format?, profile_id?, dry_run?}` → `{importer, total, added, existing, failed}`. |
