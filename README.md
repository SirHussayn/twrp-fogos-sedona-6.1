# TWRP 16.0 Builder — Motorola Moto G34 5G (`fogos`, Linux 6.1)

Automated GitHub Actions build for **TWRP 16.0** (`vendor_boot.img`, Boot Header v4) targeting **Motorola-Sedona61 (Linux 6.1)** ROMs.

- **Device Tree**: `moto-fogos/android_device_motorola_fogos-twrp` (`twrp-16.0`)
- **Manifest**: `TWRP-Test/platform_manifest_twrp_aosp` (`twrp-16.0`)
- **DTB & Recovery Modules**: Synced against latest `Motorola-Sedona61/android_device_motorola_fogos-kernel` (`lineage-24.0`, `6.1/`)
- **Touch Fix**: Bundles `ILITEK_FW` and `chipone_firmware.bin` and copies them to tmpfs `/vendor/firmware` on `early-init` (`force_sysfs_fallback=1`)

> **Important**: This `vendor_boot.img` is **only** for Linux **6.1** (`Motorola-Sedona61`) ROMs — do **not** flash it on Linux 5.4 ROMs.

## Flashing
```bash
fastboot flash vendor_boot twrp-16.0-fogos-6.1-vendor_boot-*.img
fastboot reboot recovery
```
