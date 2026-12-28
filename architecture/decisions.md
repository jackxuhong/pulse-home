# Decisions

The choices that shape all the apps, newest last. Taken from the repos' documents, code and history; where a reason
isn't written down there, it says so. Add a row when a choice affects more than one repo.

| # | Date | Decision | Why | What it costs |
|---|---|---|---|---|
| 1 | 2026-12-11 | One hub on the home network, no cloud service | Family data stays at home | No access from outside without a VPN |
| 2 | 2026-12-11 | Devices start every connection | No firewall opening from the server into the device network | The hub can't push; changes to people take up to about 10 minutes to arrive |
| 3 | 2026-12-11 | Offline first, with an outbox on each device | The hub can be down without losing a workout | Each app needs its own outbox and cache |
| 4 | 2026-12-11 | One workout format for all apps, keyed on `id` | One endpoint; sending again is harmless | A corrected record can't be re-sent; an admin edits it on the hub |
| 5 | 2026-12-11 | The hub corrects device clocks | Some consoles have no internet time and drift | Wrong if the clock is reset between workout and upload |
| 6 | 2026-12-11 | Native apps on the machines' existing screens; thin apps until the hardware is replaced | The hardware is already there | Old platforms: Android 7 and Windows 8.1 |
| 7 | 2026-12-11 | Outside apps can't control the treadmill | Safety | Zwift can follow a run but not set the incline |
| 8 | 2026-12-11 | MQTT with Home Assistant discovery for live data | Sensors appear by themselves | A broker to run beside the hub |
| 9 | 2026-12-14 | Postgres for storage, in place of the SQLite first planned | Not recorded. The hub's README says it uses "a Postgres database you already have" | The hub depends on a separate database server |
| 10 | 2026-12-14 | Viewing and uploading are open; changes need the admin password | Devices just pick a person; an upload can only add | Anyone on the network can read everything |
| 11 | 2026-12-14 | Deletes go to a recycle bin for 30 days | Nothing is lost by accident | Personal data stays for up to 30 days after a delete |
| 12 | 2026-12-14 | Store metric plus the unit as entered, and keep the original record | A 25 lb dumbbell shows as 25 lb; later exports need no database change | Each workout is stored twice |
| 13 | 2026-12-15 | Names per language (`en`, `zh`) beside the default `name` | Existing apps keep working | Each app has to choose which name to show |
| 14 | 2026-12-22 | Port GymClock into Pulse Timer instead of rewriting it, and do it before changing Pulse Run | It already works on the real tablet; what is missing is the hub link. Only one person uses it, while the whole household uses the treadmill | The code is C++, unlike the other apps; Pulse Run's fixes wait |
| 15 | 2026-12-23 | Port Echelon Console into Pulse Ride, as with Pulse Timer | It works on the real tablet; the hub link was what was missing | C++, like Pulse Timer |
| 16 | 2026-12-23 | Pulse Ride links a person on the tablet to the hub person with the same name | Earlier rides become the hub person's without a promote step; the tablet keeps one folder per person | Two different people with the same name would be merged; renaming one on the hub first avoids it |
| 17 | 2026-12-28 | People are added on the hub only; no app gets a button to send one there | Regulars are added on the hub once; guests use Guest | Someone new needs the hub's web page before their workouts count as theirs |
| 18 | 2026-12-28 | The hub may send summary emails through Resend. Off until the owner sets a key, and off for each person until they turn it on | People see how they are doing without opening the hub | Narrows decision 1: workout totals and names leave the home. Heart rate, weight and age stay out of the emails |
| 19 | 2026-12-28 | A private link per person changes their own email choices, without the admin password | Opting in should be the person's own choice, without a password to remember | Narrows decision 10: whoever gets the link, such as from a forwarded email, has that access until an admin resets it |
