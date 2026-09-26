> [!IMPORTANT]
> **Deprecated / reference only.** This repository is not part of the active KLYX product architecture. The current KLYX mobile product and marketing surface are maintained separately. Do not add new product work here or treat this repository as a source of current product requirements.

# KLYX Desktop Releases

This repository hosts the public release artifacts for **KLYX Desktop** — the Windows and macOS installers and auto-update manifests (`latest.yml` / `latest-mac.yml`).

**Source code** is maintained in a private repository. This repo contains only distributable artifacts.

## Downloads

The latest release assets are attached to the [Releases](https://github.com/jkwr/klyx-desktop-releases/releases) page.

| Platform | File | Auto-update |
|----------|------|-------------|
| Windows | `KLYX-Desktop-Setup-x.y.z.exe` | `latest.yml` (NSIS) |
| macOS | `KLYX-Desktop-x.y.z.dmg` | `latest-mac.yml` (DMG) |

## Auto-Updates

KLYX Desktop uses `electron-updater` to check this repo for new releases.  
Users are prompted in-app when an update is available; download happens in the background.
