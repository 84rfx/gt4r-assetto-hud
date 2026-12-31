# GT4 R-Spec HUD

Build tidak resmi **GT4 R-Spec v1.2.0** dengan HUD balap baru, untuk Android dan Windows.
*Unofficial GT4 R-Spec v1.2.0 build with a new racing HUD for Android and Windows.*

## Fitur
- HUD gaya CMRT: leaderboard, delta, waktu sektor, status pit dan bendera
- Radar dan spotter (“Car left”, “Car right”)
- Race engineer bersuara (Android: suara Piper; Windows: suara bawaan sistem)
- HUD untuk mode B-spec dan replay, layar Results baru
- Lap formasi (bisa dinyalakan di Options)
- Semua setting grafis bisa dipilih di Android

## Cara build
1. Fork repo ini, lalu buka tab **Actions**.
2. Pilih **apk-hud** (Android) atau **win-hud** (Windows), lalu **Run workflow**.
3. Unduh hasilnya di bagian **Artifacts**.

Kamu butuh **disc image GT4 Spec II milikmu sendiri**. Repo ini tidak berisi game, ISO, atau asetnya.

Di game, set **Options → Race display → Original** untuk memakai HUD ini.

## Catatan
- Android: arm64 dengan Vulkan. Windows: GPU dengan Vulkan.
- APK ini terpasang sebagai **GT4 R-Spec Debug**, terpisah dari app resmi.
- Proyek penggemar, tidak berafiliasi dengan Sony, Polyphony Digital, maupun pembuat aslinya.

## Kredit
- [sxdot/GT4-SpecII-Revisited](https://github.com/sxdot/GT4-SpecII-Revisited) (lisensi MIT), dasar proyek ini
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) dan [Piper](https://github.com/rhasspy/piper) untuk suara engineer
