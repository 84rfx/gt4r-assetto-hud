# GT4 R-Spec Assetto-style HUD

An unofficial build of **GT4 R-Spec v1.2.0** with a new racing HUD inspired by Assetto Corsa (CMRT), for Android and Windows.

## Features
- CMRT-style HUD: leaderboard, delta, sector times, pit status and flags
- Radar and spotter (“Car left”, “Car right”)
- Voiced race engineer (Android: Piper voice; Windows: system voice)
- HUD for B-spec mode and replays, plus a new Results screen
- Formation lap (enable it in Options)
- All graphics settings are selectable on Android

## How to build
1. Fork this repository and open the **Actions** tab.
2. Choose **apk-hud** (Android) or **win-hud** (Windows), then click **Run workflow**.
3. Download the result from **Artifacts**.

You need **your own GT4 Spec II disc image**. This repository contains no game, ISO or game assets.

In game, set **Options → Race display → Original** to use this HUD.

## Notes
- Android: arm64 device with Vulkan. Windows: GPU with Vulkan.
- The APK installs as **GT4 R-Spec Debug**, separate from the official app.
- This is a fan project, not affiliated with Sony, Polyphony Digital, Kunos Simulazioni, CMRT or the original developers.

## Credits
- [sxdot/GT4-SpecII-Revisited](https://github.com/sxdot/GT4-SpecII-Revisited) (MIT License), the base of this project
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and [Piper](https://github.com/rhasspy/piper) for the engineer voice
