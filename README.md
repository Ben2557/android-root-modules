# 📦 My built Android modules

Root modules I build or adapt for Samsung devices, starting with my Galaxy S23+ (One UI 5.1, Android 13).

| Module | What it does | Version |
|---|---|---|
| 🔋 [Battery Info Enhanced](https://github.com/Ben2557/samsung-battery-info-enhanced) | Shows extra battery information in Settings | 1.0 |
| 🎨 [ThemeCenter UPatch](https://github.com/Ben2557/samsung-ThemeCenter-UPatch) | Patches ThemeCenter to keep custom theme overlays applied | 3.0 |
| 🎬 [Samsung Boot Legacy](https://github.com/Ben2557/Samsung-Boot-Legacy) | Brings back Samsung boot and shutdown animations and sounds, picked with the volume keys | 1.0 |

## 🔋 Battery

- **Samsung Battery Info Enhanced**: charge cycles, battery health and first use date, in `Settings > About phone > Battery information`.
  Strictly for Android 13 / One UI 5.1, firmware `S916BXXS3AWIF`.
  👉 https://github.com/Ben2557/samsung-battery-info-enhanced

## 🎨 Themes

- **Samsung ThemeCenter UPatch**: patches `ThemeCenter.apk` on the device itself and filters the dummy overlays that crash Samsung's OverlayManager.
  Works with Magisk, KernelSU and APatch. Requires a deodexed `ThemeCenter.apk`.
  Original logic by BlassGO.
  👉 https://github.com/Ben2557/samsung-ThemeCenter-UPatch

## 🎬 Boot animations

- **Samsung Boot Legacy**: boot, loop and shutdown animations with their optional sounds, chosen with the volume keys while flashing.
  First pack: Samsung Experience 9.0 (Galaxy S9 / S9+). Works with Magisk 20.4+, KernelSU and APatch, on Samsung devices running Android 8 or later.
  Animations and sounds are the property of Samsung Electronics.  
  👉 https://github.com/Ben2557/Samsung-Boot-Legacy

## ⚠️ Before you install

- Root access is required. Check the compatibility section of each module first.
- These modules change system behaviour: back up your data and use them at your own risk.

## 🧩 Related projects

- [Custom kernel for the Galaxy S23+](https://github.com/Ben2557/android_kernel_samsung_sm8550_dm2q): Linux 5.15 sources and build scripts.
- [SM8550 toolchain](https://github.com/Ben2557/samsung_sm8550_toolchain): the Clang 14 toolchain needed to build that kernel. Fork of [GoRhanHee's repository](https://github.com/GoRhanHee/samsung_sm8550_toolchain).
