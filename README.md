# Ventoy Layout Repair

Recovers a Ventoy multiboot USB stick whose partition layout has been damaged —
for example after a failed update, a bad `dd`, or a partition tool rewriting the MBR.

[![Shell](https://img.shields.io/badge/shell-bash-4EAA25?logo=gnubash&logoColor=white)](ventoy-setup.sh)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](repair-ventoy-layout.py)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

## What is in here

| File | What it does |
|---|---|
| `repair-ventoy-layout.py` | Rebuilds the Ventoy partition table: the exFAT data partition plus the 32 MB EFI partition at the end of the disk |
| `ventoy-setup.sh` | Fresh install / reinstall of Ventoy onto a target device |
| `ventoy-layout-backup/` | Byte-level backups taken before the repair: `mbr-before.bin`, `exfat-boot.bin`, `efi-boot.bin` |

## Use

> **Warning** — these scripts write directly to a block device. Pass the *disk*
> (`/dev/sdb`), never a partition (`/dev/sdb1`), and double-check with `lsblk`
> first. The wrong device name destroys the wrong disk.

```bash
lsblk -o NAME,SIZE,MODEL,MOUNTPOINT      # identify the stick
sudo python3 repair-ventoy-layout.py /dev/sdX
```

The backups in `ventoy-layout-backup/` are what was read off the stick before the
repair, so a bad run can be rolled back with `dd` from those images.

## License

Apache-2.0 — see [LICENSE](LICENSE).
