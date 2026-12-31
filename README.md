# GT4 R-Spec Assetto-style HUD

An unofficial build of **GT4 R-Spec v1.2.0** with a new racing HUD inspired by Assetto Corsa (CMRT), for Android and Windows.

## About this update
This project is an update of a project by **Yusril Ikhsan Imani** (shared on Facebook). The original had not been updated yet, so I updated it myself for GT4 R-Spec 1.2.0. This update is maintained by me, not by him, so please report problems here.

## Features
- CMRT-style HUD: leaderboard, delta, sector times, pit status and flags
- Radar and spotter (“Car left”, “Car right”)
- Voiced race engineer (Android: Piper voice; Windows: system voice)
- HUD for B-spec mode and replays, plus a new Results screen
- Formation lap (enable it in Options)
- All graphics settings are selectable on Android

## Android: install and move your mods
This HUD build installs as a **separate app** (**GT4 R-Spec Debug**). Your mods and saves are **not** moved automatically. If you have never used the official app, just install the APK and skip this section.

1. Download the APK from [Releases](../../releases) and install it. Allow “Install unknown apps” if asked.
2. **Do not uninstall the official GT4 R-Spec app yet.** Uninstalling it deletes its data.
3. Install [Files: Shortcut](https://play.google.com/store/apps/details?id=com.files.shortcut), which opens Android’s built-in file manager (hidden on many phones).
4. Open **GT4 R-Spec Debug** once, then close both game apps.
5. Open Files: Shortcut and tap **☰** (top left).
6. Select **GT4 R-Spec** (the official app).
7. Select the **mods** folder and everything else there (long-press one item, then **⋮ → Select all**).
8. Tap **⋮ → Copy to**, open **☰**, choose **GT4 R-Spec Debug**, then tap **Copy**. Replace files if asked.
9. Open **GT4 R-Spec Debug** and check that your mod cars and save are there.
10. Only then, uninstall the official app if you want to.

Button names can differ slightly between phones.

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
- **Yusril Ikhsan Imani**, author of the original project this update is based on
- [sxdot/GT4-SpecII-Revisited](https://github.com/sxdot/GT4-SpecII-Revisited) (MIT License), the base of this project
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and [Piper](https://github.com/rhasspy/piper) for the engineer voice
