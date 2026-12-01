---
sidebar_position: 150
---

# Resource Downloads

## System Image

:::info Latest system image releases

- [Dragon Q6A (Ubuntu 24.04)](https://github.com/radxa-build/radxa-dragon-q6a/releases) requires [BIOS firmware](#boot-firmware) version 260120.
- [Dragon Q6A (Ubuntu 26.04)](https://github.com/radxa-build/radxa-dragon-midstream/releases) requires [BIOS firmware](#boot-firmware) version 260916.

These pages host official and test system images. Test releases begin with `t`, and official releases begin with `r`.

:::

### Radxa OS

#### Ubuntu 24.04

Use [BIOS firmware](#boot-firmware) version 260120 with these images.

- [radxa-dragon-q6a_noble_gnome_r2.output_512.img.xz](https://github.com/radxa-build/radxa-dragon-q6a/releases/download/rsdk-r2/radxa-dragon-q6a_noble_gnome_r2.output_512.img.xz): For booting from microSD card / USB drive / eMMC / NVMe
- [radxa-dragon-q6a_noble_gnome_r2.output_4096.img.xz](https://github.com/radxa-build/radxa-dragon-q6a/releases/download/rsdk-r2/radxa-dragon-q6a_noble_gnome_r2.output_4096.img.xz): For booting from UFS

#### Ubuntu 26.04 (r8)

Use [BIOS firmware](#boot-firmware) version 260916 with these images.

- [radxa-dragon-midstream_resolute_gnome_r8.output_512.img.xz](https://github.com/radxa-build/radxa-dragon-midstream/releases/download/rsdk-r8/radxa-dragon-midstream_resolute_gnome_r8.output_512.img.xz): For booting from microSD card / USB drive / eMMC / NVMe
- [radxa-dragon-midstream_resolute_gnome_r8.output_4096.img.xz](https://github.com/radxa-build/radxa-dragon-midstream/releases/download/rsdk-r8/radxa-dragon-midstream_resolute_gnome_r8.output_4096.img.xz): For booting from UFS

See the [Radxa OS release notes](https://dl.radxa.com/dragon/q6a/images/radxa-q6a-radxaos-release-notes.md) for changes in this release.

:::note Usage note

The files above are compressed `.img.xz` system images. If your flashing tool cannot write `.xz` archives directly, extract the archive first to get the `.img` file, then flash that `.img` file.

For the complete procedure, see [Quick Start](./getting-started/quickly-start) or [Install System](./getting-started/install-system/).

:::

:::tip Firmware Information

You can determine the system BIOS firmware version using the following methods:

1. Command Query

If the system can boot normally, you can use the following command to check the BIOS firmware version:

<NewCodeBlock tip="radxa@dragon-q6a$" type="device">

```bash
sudo dmidecode -s bios-version
```

</NewCodeBlock>

The terminal will output something like the following. The `260120` portion indicates the BIOS firmware date/version.

```text

6.0.260120.BOOT.MXF.1.0.1-00549-KODIAKWP-1

```

2. System Boot Issues

If the system fails to boot properly, try re-flashing the BIOS firmware that matches your system image.

:::

### Baidu Netdisk Download

:::tip
The Baidu Netdisk share link is regularly updated with the latest image files. It is recommended to download the latest images from Baidu Netdisk.

**Version Notes:**

- **R Version**: Tested stable version, recommended
- **T Version**: Test version (for evaluation only)
  :::

- [Baidu Netdisk Download (radxa-dragon-q6a)](https://pan.baidu.com/s/56vG8RCxe-5T_27AWQcREGA#list/path=%2Fsharelink3108273493-988411983016443%2Fimage-release%2Fradxa-dragon-q6a&parentPath=%2Fsharelink3108273493-988411983016443)

## Android 15

Android 15 currently only supports booting with BIOS firmware combined with eMMC module or UFS module.

Note: The BIOS firmware and system image are in the same compressed package. After downloading and extracting, you will get the system image file and BIOS firmware file.

### eMMC System Image

- [Q6A-Android15-spi-emmc-boot-20261008-RC.7z](https://dl.radxa.com/dragon/q6a/images/android/Q6A-Android15-spi-emmc-boot-20261008-RC.7z)

### UFS System Image

Compared with the eMMC system image, flashing the UFS system image requires additionally flashing the UFS configuration file.

- [provision_ufs31.xml](https://dl.radxa.com/q6a/images/android/provision_ufs31.xml)
- [Q6A-Android15-spi-ufs-boot-20261008-RC.7z](https://dl.radxa.com/dragon/q6a/images/android/Q6A-Android15-spi-ufs-boot-20261008-RC.7z)

### 20261008 RC Changes

- Added support for NTFS-formatted external storage
- Added support for USB cameras
- Added support for onboard Bluetooth audio
- Added video recording without a microphone
- Limited the M.2 M-Key slot to PCIe 2.0 to improve compatibility
- Improved some UI display behavior, boot time, and system responsiveness

## Boot Firmware

The Dragon Q6A comes with the BIOS firmware pre-flashed by default. Under normal circumstances, it is not necessary to re-flash the boot firmware. If the system fails to boot properly, you can try re-flashing the BIOS firmware.

For detailed steps on flashing the BIOS firmware, please refer to the [Flashing BIOS Firmware](../q6a/low-level-dev/spi-fw/) tutorial.

- Qualcomm device driver

  - [Qualcomm device driver](https://dl.radxa.com/dragon/q6a/images/QUD_CustomInst_1.00.91.7.zip)

- EDL Tools

  :::info Latest EDL Tool Release Page

  - [EDL-NG](https://github.com/strongtz/edl-ng/releases)

  This page releases the latest versions of the EDL-NG tool.

  :::

  - [EDL-NG v1.6.0 (GitHub)](https://github.com/strongtz/edl-ng/releases/tag/v1.6.0)
  - [EDL-NG v1.6.0 (dl.radxa.com)](https://dl.radxa.com/q6a/images/edl-ng-dist-v1.6.0.zip)

- BIOS Firmware

  :::info Latest BIOS firmware release page

  - [BIOS Firmware](https://dl.radxa.com/dragon/q6a/images/)

  This page publishes the latest BIOS firmware versions. For the changelog, see the [BIOS Firmware Changelog](https://dl.radxa.com/dragon/q6a/images/dragon-q6a-bios-changelog.md).

  :::

  - [BIOS Firmware - 260120](https://dl.radxa.com/dragon/q6a/images/dragon-q6a_flat_build_wp_260120.zip) (for Radxa OS Ubuntu 24.04)
  - [BIOS Firmware - 260916](https://dl.radxa.com/dragon/q6a/images/dragon-q6a_flat_build_wp_260916.zip) (for Radxa OS Ubuntu 26.04, such as r8)

  :::warning Version compatibility

  BIOS firmware version 260916 **is incompatible with Radxa OS Ubuntu 24.04**. Check that the BIOS firmware version matches your system image before flashing.

  :::

## Hardware Design

- [Component Placement Diagram V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_components_placement_map_v1.21.pdf)

- [Schematic V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_schematic_v1.21.pdf)

- [2D Dimensions Diagram V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_2d_dimensions_v1.21.pdf)

- [2D DXF File V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_2d_dxf_v1.21.zip)

- [3D STEP File V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_3d_stp_v1.21.zip)
