# Builds and releases

## What CI does

| Repo | On every pull request and push to `main` | On a `v*` tag |
|---|---|---|
| pulse-hub | Tests against Postgres 16, builds the web page and the image | Also publishes `ghcr.io/jackxuhong/pulse-hub:<tag>` and `:latest` |
| pulse-run | Unit tests, builds the APK and keeps it with the run | Also makes a GitHub release with the APK |
| pulse-ride | Builds, runs the self-checks, draws every screen, tries the installer, syncs with a stand-in hub and checks each record with the hub's own code, keeps the zip and the pictures with the run | Also makes a GitHub release with the zip, which installed tablets offer as an update |
| pulse-timer | Builds, runs the self-checks, draws every screen, tries the installer, sends workouts to a real Pulse Hub, keeps the zip and the pictures with the run | Also makes a GitHub release with the zip, which installed tablets offer as an update |

Pulse Timer, Pulse Ride and Pulse Run publish releases on their GitHub pages. Pulse Hub has no version tag yet, so it has no
published image.

## Make a release

**Pulse Timer** does it by itself: on its **Actions** tab pick **release**, then **Run workflow**, and choose patch, minor or
major. Tablets offer the new version the next time the app starts. For the others:

1. Set the version:
   - **hub:** `version` in `package.json` and `VERSION` in `server/app.js`; they must match.
   - **run:** `versionName` in `app/build.gradle.kts`, and raise `versionCode` by one.
2. Merge to `main` and wait for a green build.
3. Tag it and push the tag:
   ```sh
   git tag v0.1.0 && git push origin v0.1.0
   ```
4. The first time for the hub, check on GitHub whether the package is public or private. A private one needs
   `docker login ghcr.io` on the server.
5. Upgrade the [hub](hub.md#upgrade) or the [console](devices.md#pulse-run-update). With a published image, use
   `docker pull` instead of building, and name the version rather than `latest`.

### Pulse Run's signing key

Every Pulse Run build on GitHub is signed with one release key, so updates install over each other. It is kept in two
secrets of the `pulse-run` repo; see
[Signing](https://github.com/jackxuhong/pulse-run/blob/main/README.md#signing). Keep a backup of the keystore and its
password outside GitHub: a lost key means every console has to uninstall again.

## When a change touches more than one repo

1. Change the contract here first.
2. Release the **hub** first. It must accept both the old and the new form, since devices are updated by hand and may
   stay on an old version for long.
3. Then release the device apps.
4. Drop the old form only when no device sends it. `app` and `app_version` on the stored workouts show what is in use.
