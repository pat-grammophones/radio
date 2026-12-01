# Paddy SDR – Global Edition (Android)

A fork of [VibeSDR](https://github.com/Stuey3D/VibeSDR) by Stuart Carr, branded **Paddy Nijmegen SDR**.
Licensed under **GNU GPL v3** (see `LICENSE`); this fork stays GPL-3.0 and must keep the
original copyright notices. Not an official VibeSDR build.

## What this fork changes

| Change | Where |
|---|---|
| App name "Paddy SDR", Android id `nl.paddysdr.app` (installs next to VibeSDR) | `app.json`, `android/app/build.gradle`, `strings.xml` |
| Permanent favourite **Paddy Nijmegen SDR** (OpenWebRX+ 1.2, Raspberry Pi 3B, RTL-SDR, port 8073); cannot be removed, name/address editable | `src/services/favourites.ts` |
| First launch starts with the Paddy look: brushed-black chassis, cyan readouts, green controls (changeable in the faceplate settings) | `src/contexts/FaceplateContext.tsx` (branch `paddy-design`) |
| One-click APK build in GitHub Actions | `.github/workflows/paddy-sdr-apk.yml` |

Everything else (OpenWebRX/OpenWebRX+, KiwiSDR, UberSDR adapters, waterfall, decoders, receiver directory
incl. Receiverbook, favourites, bookmarks) is inherited from VibeSDR. Not yet done from the original brief:
the graphite/cyan theme, the eight-section navigation, logbook/DX-cluster/repeater tools, and a real-device
test pass.

## Install without Android Studio

1. Create a GitHub repository and push this folder to it.
2. Open **Actions → "Paddy SDR – build Android APK" → Run workflow**.
3. Download `PaddySDR-apk` from the finished run, unzip, copy `PaddySDR.apk` to the phone and install it
   (allow "install unknown apps" for your browser/file manager).
4. Optional, for updates that install over the previous version: add repository secrets
   `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.

## Set your own receiver address

The permanent favourite ships with the placeholder `https://sdr.example.com`.
In the app open the server list, edit **Paddy Nijmegen SDR** and enter your address:

- Cloudflare Tunnel (recommended): `https://sdr.yourdomain.nl` — the tunnel forwards to
  `http://<raspberry-pi>:8073`; no router port forwarding.
- Home network: `http://<pi-ip>:8073`.

Only the public client address is used. Never put admin credentials in the app, and do not publish
OpenWebRX+'s `/settings` page through the tunnel (restrict it with a Cloudflare Access policy).

## Not verified

This was prepared without network access to build or run it: the APK has not been compiled or tested on a
device. The first Actions run is the first real build; send me the log if it fails.
