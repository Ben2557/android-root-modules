# 📦 My built Android modules

Root modules I build or adapt for Samsung devices, starting with my Galaxy S23+ (One UI 5.1, Android 13).

| Module | What it does | Version |
|---|---|---|
| 🔋 [Battery Info Enhanced](https://github.com/Ben2557/samsung-battery-info-enhanced) | Shows extra battery information in Settings | 1.0 |
| 🎨 [ThemeCenter UPatch](https://github.com/Ben2557/samsung-ThemeCenter-UPatch) | Patches ThemeCenter to keep custom theme overlays applied | 3.0 |

## 🔋 Battery

- **Samsung Battery Info Enhanced**: charge cycles, battery health and first use date, in `Settings > About phone > Battery information`.
  Strictly for Android 13 / One UI 5.1, firmware `S916BXXS3AWIF`.
  👉 https://github.com/Ben2557/samsung-battery-info-enhanced

## 🎨 Themes

- **Samsung ThemeCenter UPatch**: patches `ThemeCenter.apk` on the device itself and filters the dummy overlays that crash Samsung's OverlayManager.
  Works with Magisk, KernelSU and APatch. Requires a deodexed `ThemeCenter.apk`.
  Original logic by BlassGO.
  👉 https://github.com/Ben2557/samsung-ThemeCenter-UPatch

## ⚠️ Before you install

- Root access is required. Check the compatibility section of each module first.
- These modules change system behaviour: back up your data and use them at your own risk.
