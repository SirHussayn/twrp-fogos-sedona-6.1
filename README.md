# TWRP 3.7.1_14 — Motorola Moto G34 5G (`fogos`, Linux 6.1)

Unofficial **TeamWin TWRP `3.7.1_14`** (`vendor_boot.img`, Boot Header v4) for **Motorola-Sedona61 (Linux 6.1)** ROMs.

- **Recovery Base**: Official `TeamWin/android_bootable_recovery` (`android-14.1`, classic TWRP GUI — not YARP)
- **Manifest**: `minimal-manifest-twrp/platform_manifest_twrp_aosp` (`twrp-14.1`)
- **Device Tree**: `moto-fogos/android_device_motorola_fogos-twrp`
- **DTB & Recovery Modules**: Synced with `Motorola-Sedona61/android_device_motorola_fogos-kernel` (`lineage-24.0`, `6.1/`)
- **Touch Fix**: Bundles `ILITEK_FW` and `chipone_firmware.bin` and copies them to tmpfs `/vendor/firmware` on `early-init` (`force_sysfs_fallback=1`)
- **Included**: `qseecom_dlkm.ko` (FBE decryption), `leds-qpnp-vibrator-ldo.ko` (haptics), `adbd`, `fastbootd`, USB OTG fixes

> **Important**: This `vendor_boot.img` is **only** for Linux **6.1** (`Motorola-Sedona61`) ROMs — do **not** flash it on Linux 5.4 ROMs. Always back up your current `vendor_boot` partition before flashing.

## Flashing
```bash
fastboot flash vendor_boot twrp-3.7.1_14-fogos-6.1-vendor_boot-*.img
fastboot reboot recovery
```

## Credits
- TeamWin — TWRP (`android_bootable_recovery`)
- `moto-fogos` / `Venkat3620` / `lazycodebuilder` — TWRP device tree
- `Motorola-Sedona61` — Linux 6.1 kernel, DTB, and modules
