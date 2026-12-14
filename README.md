# ViceRemote

PS5 / PS4 Remote Play client for Windows PCs.

- AI frame generation: a 30 fps game shown at 60 fps (RIFE 4.25 on DirectML).
- AI upscaling for 1440p and 4K screens, with AMD FSR 1 as a fallback.
- Adjustable final sharpening (AMD CAS), colour settings, DualSense rumble and haptics.

The app is in French for now. Other languages will come later.

## Download

Get `ViceRemote.zip` from the [latest release](https://github.com/nRvoZ/ViceRemote/releases/latest),
unzip it anywhere and run `ViceRemote.exe`. Windows SmartScreen may warn because the app is not signed:
"More info", then "Run anyway".

Requirements: Windows 10 or 11 (64-bit), a DirectX 12 graphics card, Microsoft WebView2 (built into
Windows 11), a PS5 or PS4 with Remote Play enabled.

## Updates

ViceRemote checks this page when it starts (Application page, "Mise à jour"). When a new version is out,
it downloads it, checks its SHA-256 fingerprint, then closes, installs and restarts. Your settings and
PlayStation Network sign-in are kept: they live in `%APPDATA%\ViceRemote`, not in the app's folder.

## Licences

The Remote Play engine (`engine\ViceEngine.exe`) is based on nixani-engine and chiaki-ng, under the
AGPL-3.0; its sources ship in the `licences\engine-source` folder of each release. Other components and
their licences are listed in `LISEZMOI.txt` and the `licences` folder of the release.

Unofficial app, not affiliated with Sony Interactive Entertainment. PlayStation, PS4, PS5 and DualSense
are trademarks of Sony Interactive Entertainment.
