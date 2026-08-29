# LineageOS manifest — Infinix GT 30 Pro (X6873)

Local manifest to build LineageOS **23.2** for the **Infinix GT 30 Pro
(X6873)**, MediaTek **MT6897** (Dimensity 8350 Ultimate).

## Repositories pulled

| Path | Repository | Branch |
|---|---|---|
| `device/infinix/X6873` | [kaminarich/android_device_infinix_X6873](https://github.com/kaminarich/android_device_infinix_X6873) | `lineage-23.2` |
| `vendor/infinix/X6873` | [kaminarich/android_vendor_infinix_X6873](https://github.com/kaminarich/android_vendor_infinix_X6873) | `lineage-23.2` |
| `kernel/infinix/X6873` | [kaminarich/android_kernel_infinix_X6873](https://github.com/kaminarich/android_kernel_infinix_X6873) | `lineage-23.2` |
| `device/mediatek/sepolicy_vndr` | LineageOS/android_device_mediatek_sepolicy_vndr | `lineage-23.2` |
| `hardware/mediatek` | LineageOS/android_hardware_mediatek | `lineage-23.2` |

The two MediaTek commons are not optional: `BoardConfig.mk` includes
`device/mediatek/sepolicy_vndr/SEPolicy.mk` and the MediaTek framework
compatibility matrix, and `device.mk` pulls the MediaTek health HAL and
`create_pl_dev` (the LineageOS equivalent of the stock `mtk_plpath_utils`).

## Usage

```bash
mkdir -p ~/lineage && cd ~/lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs

mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/X6873.xml \
  https://raw.githubusercontent.com/kaminarich/android_manifest_infinix_X6873/lineage-23.2/X6873.xml

repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

Then:

```bash
source build/envsetup.sh
lunch lineage_X6873-userdebug

mka vendorbootimage     # recovery + vendor ramdisk (good first target)
mka bootimage           # prebuilt GKI kernel wiring
mka bacon               # full ROM (needs the vendor blobs extracted first)
```

## Before a full ROM build

`vendor/infinix/X6873` ships the blob **list** but not the payload. Run the
extraction once on the build machine, against the public 150SP12 dump:

```bash
cd device/infinix/X6873
./extract-files.py /path/to/Infinix-X6873-dump
./setup-makefiles.py
```

Dump: <https://gitlab.com/rama-firmware-dumps/Infinix/Infinix-X6873>, ref
`X6873-16.2.0.150SP12(OP003PF001AZ)`.

## Why 23.2

Stock runs an Android 16 system (SDK 36) on an Android 14-generation TSSI vendor
(`ro.vndk.version=34`, `ro.board.first_api_level=34`, VINTF `target-level="8"`),
and the MediaTek commons this device needs are maintained on `lineage-23.2`.
Full reasoning:
[docs/lineage.md](https://github.com/kaminarich/android_device_infinix_X6873/blob/lineage-23.2/docs/lineage.md).

Fallback: every repository above also exists on `lineage-23.0`, and switching
requires no device tree change.

## Build environment

Do **not** build on a small workstation. See
[docs/build-requirements.md](https://github.com/kaminarich/android_device_infinix_X6873/blob/lineage-23.2/docs/build-requirements.md)
— roughly 16 threads, 32 GB RAM, 400 GB SSD, case-sensitive ext4.

## License

Apache-2.0 — see [LICENSE](LICENSE).
