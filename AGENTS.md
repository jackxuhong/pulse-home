# Pulse Home: notes for AI agents

Shared documents for all the `pulse-*` repos. Documents only: no code here. [README.md](README.md) is the index.

## The repos

Each is its own git repo at `github.com/jackxuhong/<name>`, normally cloned side by side in one folder.

| Repo | What it is |
|---|---|
| `pulse-home` | Shared documents (this repo) |
| `pulse-hub` | Home server and web page: Node 22, Express, React, Postgres |
| `pulse-run` | Treadmill app: Kotlin, Android 7+ |
| `pulse-ride` | Exercise bike app for Windows 8.1: C++17, Win32, Direct2D, Bluetooth LE; hub link without live data |
| `pulse-timer` | Gym timer for Windows 8.1: C++17, Win32, Direct2D; hub link without live data |

## Where documents go

- **Anything two or more repos depend on lives here, once.** `architecture/` is how the parts fit and the contracts
  between them, `requirements/` is what the apps must do, `operations/` is how to install, run and release them.
- What only one app needs stays in that app's repo: its README, build steps, Pulse Run's `SAFETY.md`. Link to it.
- App repos link here and never keep a copy. If you find a shared document in an app repo, move it here.

## When you change something

- A contract (`architecture/api.md`, `workout-record.md`, `device-integration.md`) changes here first, then in the hub,
  then in the device apps. The hub must keep accepting the old form; see
  [releases.md](operations/releases.md#when-a-change-touches-more-than-one-repo).
- Check statements against the app's code, not only its README. Say when something is planned or untested.
- New document: add it to the index in `README.md`. New gap or mismatch: add it to
  [open-items.md](requirements/open-items.md), and remove it when settled.
- Moved or renamed a file or heading: search all five repos for links to it.
- Style: plain English, short sentences, lines up to about 120 characters, relative links inside this repo.
- **Every Pulse repo is public.** No real names, workout data, passwords or home-network addresses.
