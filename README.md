# A2dpForce

Route **Android Auto media audio to your chosen Bluetooth device** (earbuds, headphones, speaker) instead of the car speakers — while Android Auto keeps navigation prompts and calls on the head unit.

## Affected by this?

Connect your phone to Android Auto, open YouTube Music / YouTube / Spotify, press play — and the music comes out of the **car speakers**, with no setting anywhere to send it to your earbuds instead. That is Android Auto's audio-policy mix capturing media to `REMOTE_SUBMIX`. A2dpForce fixes exactly that.

| ![A2dpForce device picker listing paired Bluetooth devices, with the active A2DP output marked](https://raw.githubusercontent.com/ash-iir/a2dpforce/main/screenshots/device-picker.png) | ![A2dpForce with a Bluetooth headset selected as the output device while Android Auto is connected](https://raw.githubusercontent.com/ash-iir/a2dpforce/main/screenshots/device-selected.png) |
|---|---|

## How it works

- Retags media tracks from `USAGE_MEDIA` to `USAGE_ASSISTANCE_ACCESSIBILITY` (aliases to `STREAM_MUSIC`). That usage is **not** captured by either Android Auto mix (`MEDIA`/`GAME` → car, `ASSISTANT`/`NAV_GUIDANCE` → car), so the track escapes the car-speaker mix.
- Pins the track to your chosen Bluetooth A2DP sink via `setPreferredDevice()`, re-pinning the playing track every 10 seconds so the selected device can change live, without pause/resume.
- If Android Auto takes the A2DP active-device slot, the module (running in System UI scope) reactivates your chosen device automatically.

## Choose your output device

Open **A2dpForce** from the app drawer and tap the Bluetooth device music should play on (or leave it on *Automatic*, which uses the connected A2DP output). The choice is stored in the module's SettingsProvider, which hooked apps read live — changing device needs no reboot and no app restart.

## Install

1. Install this module from the LSPosed/Vector repository, or grab the APK from [Releases](https://github.com/ash-iir/a2dpforce/releases). Note the CI APK is signed with a CI-generated debug certificate — uninstall any other A2dpForce build first if Android complains about the signature.
2. Enable the module in LSPosed/Vector and scope it to your media apps (e.g. YouTube Music, YouTube, Spotify) plus **System UI** (System UI scope is needed for the automatic A2DP reactivation).
3. Open A2dpForce, pick your Bluetooth device, connect Android Auto, press play.

## Notes

- Package name: `io.github.ash_iir.a2dpforce` (the earlier experimental package `com.efran.a2dpforce` is a separate app — uninstall it if you switch).
- If audio ever lands back on the car after an Android Auto reconnect, wait a few seconds (the module re-pins every 10 s) or disconnect/reconnect your Bluetooth device once while Android Auto stays connected.
- Kill switch: `setprop persist.a2dpforce.disable 1` (restart the media app afterwards).
- Navigation guidance and calls keep their normal car paths; only media playback is redirected.

## Source & license

Source code, build instructions and screenshots: https://github.com/ash-iir/a2dpforce

MIT License. Based on the original A2dpForce concept/hook by Efran Nathanael / BadAccuracyID.
