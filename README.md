# OrangeFox Recovery R12.0 (`fox_14.1`) — Motorola Moto G34/G45 5G (`fogos`, Linux 6.1)

Unofficial **OrangeFox Recovery R12.0 (`fox_14.1`)** (`vendor_boot.img`, Boot Header v4) for **Motorola-Sedona61 (Linux 6.1)** ROMs.

- **Recovery Base**: Official `OrangeFox/bootable/Recovery` (`fox_14.1`) + `OrangeFox/vendor/recovery` (`main`)
- **Device Tree**: `moto-fogos/android_device_motorola_fogos-twrp` (`fox_14.1` branch)
- **DTB & Recovery Modules**: Synced with `Motorola-Sedona61/android_device_motorola_fogos-kernel` (`lineage-24.0`, `6.1/`)
- **Touch Fix**: Bundles `ILITEK_FW` and `chipone_firmware.bin` in `vendor_ramdisk/lib/firmware/` and `recovery/root/lib/firmware/`, mounted to tmpfs `/vendor/firmware` on `early-init`
- **Included**: `qseecom_dlkm.ko` (FBE decryption), `leds-qpnp-vibrator-ldo.ko` (haptics), `adbd`, `fastbootd`, KernelSU / KernelSU-Next / SukiSU support, USB OTG fixes
- **Partition Layout**: Boot Header v4 `vendor_boot.img` (`100663296` bytes max)

> **Important**: This `vendor_boot.img` is **only** for Linux **6.1** (`Motorola-Sedona61`) ROMs — do **not** flash it on Linux 5.4 ROMs. Always back up your current `vendor_boot` partition before flashing.

## Flashing
```bash
fastboot flash vendor_boot OrangeFox-R12.0-fogos-6.1-vendor_boot-*.img
fastboot reboot recovery
```

## Credits
- OrangeFox Recovery Project (`OrangeFox/bootable/Recovery`, `OrangeFox/vendor/recovery`)
- `moto-fogos` / `Venkat3620` / `lazycodebuilder` / `heybyben` / `AzzyC` — device tree & OrangeFox adaptation
- `Motorola-Sedona61` — Linux 6.1 kernel, DTB, and modules
