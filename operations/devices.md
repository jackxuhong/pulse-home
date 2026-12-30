# Running the device apps

All three device apps have a first version.

## Pulse Ride: install

Pulse Ride's own [RELEASING.md](https://github.com/jackxuhong/pulse-ride/blob/main/docs/RELEASING.md) has the full
steps. In short:

1. Pair the bike, and the heart-rate strap if you use one, in Windows' Bluetooth settings.
2. Download `PulseRide-<version>.zip` from the repo's Releases, or from the newest run on **Actions → build**
   (**pulse-ride**), unzip it on the tablet and run `install.cmd`.
3. The first install copies Echelon Console's profiles, rides and routes, and leaves Echelon Console as it was. Close
   Echelon Console first: only one app can use the bike at a time.

## Pulse Ride: set up

On the home screen, tap **Settings**:

1. **Pulse Hub address:** `http://pulse-hub:8080` is built in. If the hub's server isn't known by that name on the home
   network, type its address, like `http://<server>:8080`, and tap **Save**. It should say **Reached** within a minute.
   Empty keeps every ride on the tablet.
2. **This bike's name:** `bike`. Change it only before the first ride is sent, because it goes into each ride's id.
3. People from the hub appear on the home screen. Someone already on the tablet with the same name as a hub person
   becomes that person, with their rides. Someone with another name: **Link people**, before the next step.
4. **Send earlier rides** puts the rides already on the tablet of the people from the hub in the outbox. **Sync now**
   sends them at once instead of within a minute.

**Updates:** when a newer release is out, the app offers it at start, or, from 0.12.0, when you tap **Check for updates**
in Settings.

## Pulse Ride: when something is wrong

| What you see | Likely cause | Do |
|---|---|---|
| Settings says *Can't reach it: no such name on the network* | The tablet doesn't know `pulse-hub` | Add that name to the home network's DNS, or type the server's address |
| *Can't reach it: nothing answers at that address* | Hub down, wrong port, or the network blocks it | Open `http://<server>:8080/api/v1/health` from another machine. Rides wait safely meanwhile |
| A person isn't there | Lists refresh about every 10 minutes, and show approved people only | Approve them on the hub, then **Sync now** on the home screen's Settings |
| A ride isn't on the hub | Guest, a person kept on the tablet, a simulated ride, or under a minute of the main part | The summary screen's note says whether it went |
| Someone is there twice, once without rides | Their name on the tablet isn't the one on the hub | Settings → **Link people** |
| *N refused by the hub* | The hub couldn't take those records | They're kept in `Data\Outbox` as `.refused`; look in the [hub's log](hub.md#when-something-is-wrong) |

## Pulse Timer: install and set up

Pulse Timer's own [RELEASING.md](https://github.com/jackxuhong/pulse-timer/blob/main/docs/RELEASING.md) has the full steps.
In short:

1. Download `PulseTimer-<version>.zip` from the repo's Releases, or from the newest run on **Actions → build**
   (**pulse-timer**), unzip it on the tablet and run `install.cmd`. Close Pulse Timer and GymClock first. The first install
   copies GymClock's data and leaves GymClock as it was.
2. Settings → **Pulse Hub**: type the hub's address, like `http://<server>:8080`, and tap **Connect**.
3. Tap **Link** next to each person who trains here, and say who they are on this tablet.
4. End a workout of at least 30 seconds and look for it on the hub's web page. Then **Send older workouts** if you want the
   earlier ones there too. The hub never changes a workout it already has, so check the first one before.

**Updates:** when a newer release is out, the app offers it at start, or when you tap **Check for updates** in Settings. It
keeps all data. Nothing needs copying to the tablet after the first install.

## Pulse Timer: when something is wrong

| What you see | Likely cause | Do |
|---|---|---|
| *Can't reach the hub* | Wrong address, or the hub is down | Open `http://<server>:8080/api/v1/health` in the tablet's browser. Workouts wait safely meanwhile |
| A person isn't listed | The list refreshes every 10 minutes, and shows approved people only | Approve them on the hub, then tap **Connect** again |
| A workout isn't on the hub | Guest, or someone not linked; or it was ended in its first 30 seconds, which isn't saved at all | Look at it in History: it says on the hub, waiting, or not accepted |
| *N not accepted* | The hub couldn't take those records | They stay in History. **Send older workouts** tries them again; the [hub's log](hub.md#when-something-is-wrong) may say why |

## Pulse Run: install

You need the treadmill console (Android 7 or newer) with USB debugging on, and a computer with `adb`.

1. Download `pulse-run-v<version>.apk` from the repo's [Releases](https://github.com/jackxuhong/pulse-run/releases).
2. Install it:
   ```sh
   adb install pulse-run-v*.apk
   ```
3. Plug in the motor board's USB cable. When Android asks, tick *Always open Pulse Run*.

To try it without a treadmill, see
[the emulator steps](https://github.com/jackxuhong/pulse-run#try-it-without-a-treadmill-android-emulator-on-a-mac).

## Pulse Run: set up

In **Settings** (the gear on the home screen):

1. **Pulse Hub address:** `http://<server>:8080`. It should say *reached*.
2. **This treadmill's name:** change it only if you have more than one. Do it before the first run, because it goes into
   every record and the Home Assistant sensors.
3. **Live data to the hub:** needs the [MQTT broker](hub.md#mqtt-broker). Turn it off if you don't have one.
4. **Heart-rate strap:** wear it, then pick it. It connects when a workout starts, not before.
5. **Treadmill:** *Motor board only* is the clearest choice on a real console. *Automatic* uses the simulator if no board
   is found within about 6 seconds of starting.
6. Warm-up, cool-down, easy pace, units, and starting with the console.

**On a separate network,** such as one for smart devices: let the console reach the hub's server on TCP port 8080 (and
1883 for live data). Nothing needs to connect back to it, and it needs no internet. If the hub's name doesn't resolve
there, use the server's address.

## Pulse Run: check before anyone uses it

After each install or update, with nobody on the belt and the safety key in reach:

1. There is no blue **SIMULATOR** badge, and **Settings → Treadmill** says the motor board is connected.
2. Start a free run. The belt starts slowly and speeds up gently.
3. The console's STOP key stops the belt.
4. Start again and pull the safety key. The belt stops, and Resume stays off until the key has been back for 3 seconds.
5. End the run. The belt stops and the incline goes back to 0.

If any of these fails, don't use the treadmill with the app. The full rules are in
[SAFETY.md](https://github.com/jackxuhong/pulse-run/blob/main/SAFETY.md).

## Pulse Run: update

With nobody on the treadmill, install the new build over the old one, then do the check above. Everything on the console
is kept.

```sh
adb install -r pulse-run-v*.apk
```

If it fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, don't uninstall: that deletes everything the app keeps on the
console. The build has the wrong key; get one from Releases. Only builds before 1.1.1 each had their own key.

## Pulse Run: switch from STRIDE, and back

[STRIDE](https://github.com/keranm/strideApp) (`dev.stride.hud`) can stay installed, switched off, with its data. **Never
leave both switched on:** each takes the motor board from the other. Do this with nobody on the treadmill, then do the
[check](#pulse-run-check-before-anyone-uses-it).

To Pulse Run:

```sh
adb shell pm disable-user --user 0 dev.stride.hud
adb install -r pulse-run-v*.apk
adb shell pm enable app.pulse.run
adb shell am start -n app.pulse.run/.MainActivity
```

Back to STRIDE:

```sh
adb shell pm disable-user --user 0 app.pulse.run
adb shell pm enable dev.stride.hud
adb shell am start -n dev.stride.hud/.MainActivity
```

Open the app once after switching, as above, or it won't start with the console. Runs done in STRIDE don't reach the hub
by themselves.

## Pulse Run: when something is wrong

| What you see | Likely cause | Do |
|---|---|---|
| Hub address says *can't reach it* | Hub down, wrong address, or the network blocks it | From another machine on the same network, open `http://<server>:8080/api/v1/health`. Runs wait safely meanwhile |
| *N waiting to send* doesn't go down | As above, or the hub answers with an error | Look in the [hub's log](hub.md#when-something-is-wrong) |
| A new person isn't there | Lists refresh about every 10 minutes, and show approved people only | Approve them on the hub, then **Sync with the hub now** |
| A run isn't on the hub | Guest, device-only person, simulator run, or too short to save (under a minute and under 200 m) | The note on the summary screen says which |
| SIMULATOR badge on a real treadmill | No board was found at start | Check the USB cable. Choose *Motor board only* |
| "Motor board not found" or "Waiting for USB permission" | Cable, or permission not given | Plug it in again and accept Android's question |
| Safety key message won't clear | The key isn't seated | Seat it and wait 3 seconds |
| **Runaway belt alarm** | The belt moved with no workout running | Pull the safety key and turn the treadmill off at the switch. Find the cause before using it again |
| No sensors in Home Assistant | Broker missing, or it refuses anonymous clients | See [MQTT broker](hub.md#mqtt-broker) |

To read the app's log: `adb logcat -s PulseHub PulseMqtt PulseBoard PulseFtms`
