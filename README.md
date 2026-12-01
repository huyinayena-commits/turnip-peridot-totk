# Turnip Custom Driver — POCO F6 (`peridot` / SM8635 / Adreno 735)

Custom Mesa Turnip Vulkan driver (`vulkan.ad07xx.so`) built via GitHub Actions for:
- **Device:** POCO F6 (`peridot`, Qualcomm SM8635, Adreno 735, Android 17 / SDK 37)
- **Target App:** [Peanuts Native](https://github.com/igawa6/peanuts-native) (`libadrenotools`)
- **Target Game:** The Legend of Zelda: Tears of the Kingdom (`0100F2C0115B6000`)

## Optimizations Included
- **Stable Mesa 26.3.1 base:** Avoids `27.0.0-devel` tile-striping regressions on Adreno 7xx (flagged by Peanuts Native's `KnownDrivers.java`) while keeping native `Adreno (TM) 735` + `enable_tp_ubwc_flag_hint = True` support.
- **SM8635 CPU tuning:** Compiled with Android NDK r27c (`API 34`) using `-march=armv8.2-a+dotprod+fp16 -mtune=cortex-a720 -O3` and ThinLTO (`-Db_lto=true`) to minimize on-device shader compilation stutter and draw-call overhead.
- **AdrenoTools packaging:** Properly stripped `vulkan.ad07xx.so` with `patchelf --set-soname vulkan.ad07xx.so` and `meta.json` ready to import in Peanuts Native.
