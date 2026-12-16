<p align="center">
  <img src="docs/banner.png" alt="ViceRemote" width="100%">
</p>

<p align="center">
  <a href="https://github.com/nRvoZ/ViceRemote/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/nRvoZ/ViceRemote?style=for-the-badge&color=ff3ea5&label=version"></a>
  <a href="https://github.com/nRvoZ/ViceRemote/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/nRvoZ/ViceRemote/total?style=for-the-badge&color=ff9a4d"></a>
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-40f0e0?style=for-the-badge&logo=windows&logoColor=white">
</p>

<p align="center">
  <b>Play your PS5 or PS4 on your PC, smoother and sharper than the stream your console sends.</b><br>
  A 30 fps game shown at 60 fps by AI, upscaled for 1440p and 4K screens, with full DualSense support.
</p>

<p align="center">
  <a href="https://github.com/nRvoZ/ViceRemote/releases/latest/download/ViceRemote.zip">
    <img alt="Download ViceRemote" src="https://img.shields.io/badge/%E2%AC%87%20Download-ViceRemote.zip-ff3ea5?style=for-the-badge">
  </a>
</p>

<p align="center">
  <img src="docs/play.png" alt="Play page: pick your console and start" width="90%">
</p>

---

## ✨ Features

| | |
|---|---|
| 🎞️ **AI frame generation** | A neural network (RIFE 4.25 on DirectML) draws the pictures between the console's own: 30 fps becomes 60, or more on 120/144 Hz screens. |
| 🔍 **AI upscaling** | ViceRemote's own upscaler for 1440p and 4K screens, with AMD FSR 1 as a fallback when the graphics card is busy. |
| ⚡ **Three modes** | *Réactif* for the lowest latency, *Équilibré* for every day, *Fluide* for 30 fps games. One click. |
| 🎨 **Effects** | Vibrance, temperature, bloom, tonemap, curves, vignette, grain... in the order you like, with ready-made looks. Computed on the GPU, no added latency. |
| 🎯 **Crosshair and stats** | A crosshair drawn over the game (F3) and a small fps / bitrate / ping panel (F2). |
| 🖱️ **Mouse and keyboard** | Play with a mouse and keyboard, with key layouts per game and a sensitivity measured in the game itself. |
| 🎮 **DualSense** | Rumble, adaptive triggers and native haptics (USB or Bluetooth), button mapping for PlayStation, Xbox and Switch controllers. |
| 🗺️ **Map of Leonida** | An offline interactive map with more than 14,000 places, right inside the app. |
| 💾 **Presets per game** | Save your settings and give them to a game: they come back by themselves when you play it. |
| 🔄 **Automatic updates** | The app checks for a new version, downloads it, checks it and installs it for you. |

## 🖼️ Screenshots

<table>
  <tr>
    <td><img src="docs/picture.png" alt="Picture settings: modes, AI frame generation, upscaling, colours"></td>
    <td><img src="docs/effects.png" alt="Effects chain"></td>
  </tr>
  <tr>
    <td align="center"><b>Picture</b>: modes, AI frame generation, upscaling, colours</td>
    <td align="center"><b>Effects</b>: your own filter chain</td>
  </tr>
  <tr>
    <td><img src="docs/crosshair.png" alt="Crosshair and in-game stats"></td>
    <td><img src="docs/mk.png" alt="Mouse and keyboard"></td>
  </tr>
  <tr>
    <td align="center"><b>Crosshair and stats</b> over the game</td>
    <td align="center"><b>Mouse + keyboard</b>, tuned for each game</td>
  </tr>
  <tr>
    <td><img src="docs/controller.png" alt="Controller: rumble, haptics, button mapping"></td>
    <td><img src="docs/map.png" alt="Offline map of Leonida"></td>
  </tr>
  <tr>
    <td align="center"><b>Controller</b>: rumble, haptics, mapping</td>
    <td align="center"><b>Map of Leonida</b>, offline</td>
  </tr>
</table>

<sub>Screenshots taken in preview mode, with sample consoles and a sample account.</sub>

## 📥 Install

1. Download **[ViceRemote.zip](https://github.com/nRvoZ/ViceRemote/releases/latest/download/ViceRemote.zip)** from the [latest release](https://github.com/nRvoZ/ViceRemote/releases/latest).
2. Unzip it anywhere and run `ViceRemote.exe`.
3. Windows SmartScreen may warn because the app is not signed: **More info**, then **Run anyway**.
4. Sign in to PlayStation Network, pick your console, and play.

**Requirements**

- Windows 10 or 11 (64-bit)
- A DirectX 12 graphics card (the AI features like a recent NVIDIA, AMD or Intel card)
- Microsoft WebView2 (built into Windows 11)
- A PS5 or PS4 with Remote Play enabled, on the same network (play over the internet is coming)

> The app is in French for now. Other languages will come later.

## 🔄 Updates

ViceRemote checks this page when it starts (*Application* page, *Mise à jour*). When a new version is out,
it downloads it, checks its SHA-256 fingerprint, then closes, installs and restarts. Your settings and
PlayStation Network sign-in are kept: they live in `%APPDATA%\ViceRemote`, not in the app's folder.

Versions older than 0.2.0 have no updater: install 0.2.0 by hand once.

## 💡 Tips

- **Lowest latency** (shooters, sport, mouse and keyboard): *Réactif* mode on the *Image* page.
- **30 fps games**: *Fluide* mode. It adds about one picture of latency, the price of the pictures the AI adds.
- **120 / 144 Hz screens**: set the frame limit to your screen's rate for the smoothest picture.
- **Wi-Fi**: a cable on the console helps a lot; on the PC too if you can.

## 📜 Licences and credits

The Remote Play engine (`engine\ViceEngine.exe`) is based on nixani-engine and chiaki-ng, under the
AGPL-3.0; its sources ship in the `licences\engine-source` folder of each release. Other components and
their licences are listed in `LISEZMOI.txt` and the `licences` folder of the release.

Map: base map and places from [Open GTA 6 Map](https://github.com/fbritoferreira/gta6) (CC BY 4.0, adapted),
buildings and districts from [gtadb.org](https://gtadb.org), map tiles from
[GTA VI Map Tiles](https://map.gtadb.org) (CC BY 4.0). Map artwork © Rockstar Games.

Unofficial app, not affiliated with Sony Interactive Entertainment or Rockstar Games. PlayStation, PS4, PS5
and DualSense are trademarks of Sony Interactive Entertainment. Grand Theft Auto and Leonida are trademarks
of Take-Two Interactive Software.
