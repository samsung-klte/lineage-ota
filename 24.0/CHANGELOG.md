### 20270101
- use HAL3on1 to replace Camera2 with Aperture. This is not fully fleshed out yet, video recording will crash the app permanently until one clears the app data, DO NOT select it yet!
- Fix the brightness slider, IR blaster, and touch key lights
- Add the capability to take OTA updates from my GitHub releases
- Replace the default kernel with @fbs's TUNED kernel, this greatly helps performance
- Something that also improves performance but to a lesser degree is the updated GPU blobs from https://github.com/multiwirth/adreno-3xx-developer-driver/releases
- Fix a lot of the original build's local hacks so the build is fully reproducible (as far as I know, aside from one quirk with the manifest that is not easily fixed)

### 20270101
- Possibly fix fingerprint reader?
- Add microG after missing it on the first build
- Fix video recording on Aperture using HAL3on1