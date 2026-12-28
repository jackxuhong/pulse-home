# Running Pulse Hub

One container plus a Postgres database. Commands assume the container is called `pulse-hub` and its settings are in
`/srv/pulse-hub.env`. Replace `<server>` and `<db-host>` with your own.

## Install

You need Docker, and Postgres 13 or newer that the server can reach.

1. **Get the code.** No image has been published yet, so build it:
   ```sh
   git clone https://github.com/jackxuhong/pulse-hub.git && cd pulse-hub
   docker build -t pulse-hub .
   ```
2. **Make the database.** Change the password in `db/setup.sql`, then:
   ```sh
   psql -h <db-host> -U postgres -f db/setup.sql
   ```
   Don't commit the changed file.
3. **Write the settings.**
   ```sh
   sudo install -m 600 -o "$USER" .env.example /srv/pulse-hub.env
   ```
   Edit it: at least `PGHOST` and `PGPASSWORD`. **Put nothing after a value**, not even a `# note`: Docker would make it
   part of the value. The hub won't start if a number setting isn't a number, or `PGSSL` isn't `true` or `false`;
   `docker logs pulse-hub` names the setting.
4. **Start it.**
   ```sh
   docker run -d --name pulse-hub --restart unless-stopped -p 8080:8080 --env-file /srv/pulse-hub.env pulse-hub
   ```
5. **Check it.** This should show `"ok":true`:
   ```sh
   curl http://<server>:8080/api/v1/health
   ```
6. **Set the admin password straight away** at `http://<server>:8080`, unless it is in the settings file. Until one is
   set, anyone who opens the page can set it.
7. Add people in the web page, then [set up the devices](devices.md).

Keep port 8080 inside the home network.

## Settings

Restarting doesn't reload the file. After a change, remove the container and start it again (step 4).

| Variable | Default | What it does |
|---|---|---|
| `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` | `localhost`, `5432`, `pulse`, `pulse`, none | The database |
| `DATABASE_URL` | none | Used instead of the five above |
| `PGSSL` | `false` | `true` if Postgres requires TLS |
| `PGSSL_VERIFY` | on | `false` accepts any certificate, e.g. a self-signed one |
| `PULSE_ADMIN_PASSWORD` | none | Admin password, at least 8 characters. When set, the web page can't change it |
| `PULSE_ADMIN_SESSION_HOURS` | `12` | How long an admin unlock lasts |
| `PULSE_BIN_DAYS` | `30` | Days in the recycle bin |
| `PULSE_CLOCK_TOLERANCE_S` | `120` | Device clocks further off than this are corrected |
| `PULSE_MAX_UPLOAD` | `25mb` | Largest upload, imports included |
| `PULSE_LOG_REQUESTS` | on | `false` stops logging API calls |
| `PULSE_RESEND_KEY` | none | [Resend](https://resend.com) API key. Without it the hub sends no email |
| `PULSE_MAIL_FROM` | none | Sender, e.g. `Pulse Hub <pulse@example.com>`. Needed with a key |
| `PULSE_PUBLIC_URL` | none | The hub's address, for links in emails. Needed with a key |
| `PULSE_TIMEZONE` | none | Such as `Europe/London`: when a day, week and month start. Needed with a key |
| `PORT`, `HOST` | `8080`, `0.0.0.0` | Where it listens inside the container |
| `PULSE_WEB_DIR` | built in | Where the web page's files are; not needed normally |

## Summary emails

Optional. The hub sends them through Resend, on Mondays and on the 1st at 08:00, or up to two days late if it was off.

1. Make an API key at Resend that can only send, and put the four settings above in the settings file. Never put the key
   in a repo or an issue.
2. Start the container again, as after any change to the settings.
3. On the person's page, as admin: add their email address, then give them their **private link**. Only they can turn
   the emails on.
4. **Send a test** on the same page sends the last summary once more.

- **Sender.** To write to anyone, verify your own domain at Resend. Without one, send from `onboarding@resend.dev`,
  which delivers only to the address of your Resend account.
- **Links** in the emails work only on the home network, or through a VPN into it. Don't open the hub to the internet.
- **A forwarded email** passes on the private link. **Reset link** on the person's page makes a new one.
- **Failures** are on the **Admin** page. The hub tries again every hour while the email is due, up to 12 times.

## Back up

Everything is in the `pulse` database, so your usual Postgres backups cover it. By hand:

```sh
pg_dump -h <db-host> -U pulse -Fc pulse > pulse-$(date +%F).dump
```

- Back up daily from a scheduled job, and before every upgrade. Check that each dump can be read
  (`pg_restore -f /dev/null <file>`) before deleting old ones, and keep about 30.
- Keep a copy on another machine, readable only by you. It holds the family's personal data.
- Keep `/srv/pulse-hub.env` somewhere safe too, such as a password manager.

## Restore

Restore into a new database and check it before switching, so the current one stays intact.

```sh
createdb -h <db-host> -U postgres -O pulse pulse_restored
pg_restore -h <db-host> -U pulse --no-owner -d pulse_restored pulse-2026-12-22.dump
psql -h <db-host> -U pulse -d pulse_restored -c 'SELECT count(*), max(started_at) FROM workouts'
```

If the numbers look right, set `PGDATABASE=pulse_restored` in the settings file (or change `DATABASE_URL`), and remove
and start the container again. Drop the old database only once you're sure.

Workouts uploaded after the backup are gone from the hub, and Pulse Run doesn't send them again: it clears its outbox
once the hub has accepted a run. The run stays in the console's own history.

Try a restore once before you need one. On 2026-12-28 a dump of a live hub was restored into an empty Postgres 16, and
every table matched. Switching the hub over to a restored database has not been tried.

## Upgrade

1. Read what changed, and [back up](#back-up).
2. Keep the old image, then build the new one:
   ```sh
   docker tag pulse-hub pulse-hub:previous
   git pull && docker build -t pulse-hub .
   ```
3. Replace the container:
   ```sh
   docker rm -f pulse-hub
   docker run -d --name pulse-hub --restart unless-stopped -p 8080:8080 --env-file /srv/pulse-hub.env pulse-hub
   docker logs -f pulse-hub
   ```
   It updates its own tables, then says `Pulse Hub listening`.
4. Check the health address and open the web page.

**Going back:** start `pulse-hub:previous`. Table changes can't be undone, so if the new version applied a migration
(`migration … applied` in the log), restore the backup as well.

Devices can stay on during an upgrade; they send waiting workouts afterwards.

## Everyday tasks

| Task | How |
|---|---|
| Approve a person or exercise from a device | Unlock admin; they are marked on **People** and **Exercises** |
| Assign a workout without a person | Unlock admin, open the workout and choose the person |
| Undo a delete | **Recycle bin**, within 30 days. A workout deleted along with its person comes back with the person |
| Import older workouts | **Admin → Import old workouts**; use **Check the file** first |
| Change the admin password | **Admin**, or in the settings file if it is set there. This ends every admin session |

**Forgotten admin password.** Either set `PULSE_ADMIN_PASSWORD` in the settings file and start the container again, or
clear the stored one and set a new one in the web page at once:

```sh
psql -h <db-host> -U pulse -d pulse -c "DELETE FROM settings WHERE key = 'admin_password_hash'"
```

## MQTT broker

Only needed for live data in Home Assistant. It isn't part of the hub. Pulse Run looks for it on the **same host name as
the hub**, port 1883, and sends no login. Mosquitto 2 refuses both by default: without a listener it only accepts local
connections, and with one it requires a login. So it needs this `mosquitto.conf`:

```
listener 1883
allow_anonymous true
```

```sh
docker run -d --name mosquitto --restart unless-stopped -p 1883:1883 \
  -v /srv/mosquitto.conf:/mosquitto/config/mosquitto.conf:ro eclipse-mosquitto:2
```

Anyone on the network can then read and publish live data, including names and heart rate. Limit port 1883 to the gym
devices and Home Assistant in your firewall.

In Home Assistant, add the MQTT integration with this broker. To see what arrives:

```sh
mosquitto_sub -h <server> -t 'pulse/#' -v
```

## When something is wrong

Start with `docker ps` (look for `healthy`) and `docker logs --tail 100 pulse-hub`.

| What you see | Likely cause | Do |
|---|---|---|
| `waiting for the database (…)` | The reason is in the brackets: database down, wrong address or password, or a migration that failed | Fix that. The hub tries 30 times, 2 seconds apart, then exits and Docker restarts it |
| `PULSE_ADMIN_PASSWORD must be at least 8 characters` | Password too short | Use a longer one |
| `recycle bin purge failed` | Often a note after `PULSE_BIN_DAYS` in the settings file | Leave only the number |
| "Too many wrong passwords" | Five wrong tries from one address | Wait ten minutes |
| A workout is missing | Still on the device, unassigned, simulated, or in the recycle bin | Check the device's waiting count, then **Unassigned** and **Recycle bin** |
| A workout has the wrong time | The device clock was reset between workout and upload | Edit the workout's start |
| `422` in the log | The hub refused a record | Repeat the upload by hand, if you have the record, to see `details` |
