---
sidebar_position: 150
---

# 资源汇总下载

## 系统镜像

:::info 最新系统镜像发布页面

- [Dragon Q6A（Ubuntu 24.04）](https://github.com/radxa-build/radxa-dragon-q6a/releases)，需搭配 260120 版本的 [BIOS 固件](#启动固件)。
- [Dragon Q6A（Ubuntu 26.04）](https://github.com/radxa-build/radxa-dragon-midstream/releases)，需搭配 260916 版本的 [BIOS 固件](#启动固件)。

镜像发布页提供正式版和测试版，测试版本以 `t` 开头，正式版本以 `r` 开头。

:::

### Radxa OS

#### Ubuntu 24.04

请搭配 260120 版 [BIOS 固件](#启动固件)使用。

- [radxa-dragon-q6a_noble_gnome_r2.output_512.img.xz](https://github.com/radxa-build/radxa-dragon-q6a/releases/download/rsdk-r2/radxa-dragon-q6a_noble_gnome_r2.output_512.img.xz)：适用于 microSD 卡 / U 盘 / eMMC / NVMe 启动系统
- [radxa-dragon-q6a_noble_gnome_r2.output_4096.img.xz](https://github.com/radxa-build/radxa-dragon-q6a/releases/download/rsdk-r2/radxa-dragon-q6a_noble_gnome_r2.output_4096.img.xz)：适用于 UFS 启动系统

#### Ubuntu 26.04（r8）

请搭配 260916 版 [BIOS 固件](#启动固件)使用。

- [radxa-dragon-midstream_resolute_gnome_r8.output_512.img.xz](https://github.com/radxa-build/radxa-dragon-midstream/releases/download/rsdk-r8/radxa-dragon-midstream_resolute_gnome_r8.output_512.img.xz)：适用于 microSD 卡 / U 盘 / eMMC / NVMe 启动系统
- [radxa-dragon-midstream_resolute_gnome_r8.output_4096.img.xz](https://github.com/radxa-build/radxa-dragon-midstream/releases/download/rsdk-r8/radxa-dragon-midstream_resolute_gnome_r8.output_4096.img.xz)：适用于 UFS 启动系统

有关版本变更，请参阅 [Radxa OS 发布说明](https://dl.radxa.com/dragon/q6a/images/radxa-q6a-radxaos-release-notes.md)。

:::note 使用提示

上述文件为 `.img.xz` 压缩镜像。如果所使用的烧录工具不支持直接写入 `.xz` 压缩包，请先解压得到 `.img` 文件，再进行烧录。

如需完整步骤，可参考 [快速上手](./getting-started/quickly-start) 或 [安装系统](./getting-started/install-system/) 页面。

:::

:::tip 固件信息

可以根据以下方式判断系统 BIOS 固件版本信息：

1. 命令查询

若系统可以正常启动，可以使用以下命令查询 BIOS 固件版本信息：

<NewCodeBlock tip="radxa@dragon-q6a$" type="device">

```bash
sudo dmidecode -s bios-version
```

</NewCodeBlock>

终端会输出类似信息：其中 260120 表示 BIOS 固件的版本日期。

```text

6.0.260120.BOOT.MXF.1.0.1-00549-KODIAKWP-1

```

2. 系统启动异常

若系统无法正常启动，可以尝试重新烧录与当前系统镜像匹配的 BIOS 固件。

:::

### 百度网盘下载

:::tip
百度网盘分享链接会定期更新镜像文件，推荐通过百度网盘下载获取最新镜像。

**版本说明：**

- **R 版本**：经过测试的稳定版本，推荐使用
- **T 版本**：测试版本（仅用于评估）
  :::

- [百度网盘下载（radxa-dragon-q6a）](https://pan.baidu.com/s/56vG8RCxe-5T_27AWQcREGA#list/path=%2Fsharelink3108273493-988411983016443%2Fimage-release%2Fradxa-dragon-q6a&parentPath=%2Fsharelink3108273493-988411983016443)

## Android 15

Android 15 目前仅支持 BIOS 固件搭配 eMMC 模块或 UFS 模块启动。

说明：BIOS 固件和系统镜像在同一个压缩包中，下载后解压可以得到系统镜像文件和 BIOS 固件文件。

### eMMC 系统镜像

- [Q6A-Android15-spi-emmc-boot-20261008-RC.7z](https://dl.radxa.com/dragon/q6a/images/android/Q6A-Android15-spi-emmc-boot-20261008-RC.7z)

### UFS 系统镜像

烧录 UFS 系统镜像相比于 eMMC 系统镜像，需要额外烧录 UFS 配置文件。

- [provision_ufs31.xml](https://dl.radxa.com/q6a/images/android/provision_ufs31.xml)
- [Q6A-Android15-spi-ufs-boot-20261008-RC.7z](https://dl.radxa.com/dragon/q6a/images/android/Q6A-Android15-spi-ufs-boot-20261008-RC.7z)

### 20261008 RC 更新内容

- 新增 NTFS 格式外部存储支持
- 新增 USB 摄像头支持
- 新增板载蓝牙音频支持
- 新增无麦克风视频录制功能
- M.2 M-KEY 限制为 PCIe 2.0，提高兼容性
- 优化部分 UI 显示逻辑、启动时长及系统卡顿问题

## 启动固件

Dragon Q6A 出厂默认烧录 BIOS 固件，正常情况下无需烧录启动固件，若系统启动异常，可以尝试重新烧录 BIOS 固件。

烧录 BIOS 固件的详细步骤参考 [烧录 BIOS 固件](../q6a/low-level-dev/spi-fw/) 教程。

- 高通设备驱动

  - [高通设备驱动](https://dl.radxa.com/dragon/q6a/images/QUD_CustomInst_1.00.91.7.zip)

- EDL 工具

  :::info 最新 EDL 工具发布页面

  - [EDL-NG](https://github.com/strongtz/edl-ng/releases)

  该页面会发布最新版本的 EDL-NG 工具。

  :::

  - [EDL-NG v1.6.0（GitHub）](https://github.com/strongtz/edl-ng/releases/tag/v1.6.0)
  - [EDL-NG v1.6.0（dl.radxa.com）](https://dl.radxa.com/q6a/images/edl-ng-dist-v1.6.0.zip)

- BIOS 固件

  :::info 最新 BIOS 固件发布页面

  - [BIOS 固件](https://dl.radxa.com/dragon/q6a/images/)

  该页面会发布最新版本的 BIOS 固件，更新日志请查看 [BIOS 固件更新日志](https://dl.radxa.com/dragon/q6a/images/dragon-q6a-bios-changelog.md)。

  :::

  - [BIOS 固件 - 260120](https://dl.radxa.com/dragon/q6a/images/dragon-q6a_flat_build_wp_260120.zip)（适用于 Radxa OS Ubuntu 24.04）
  - [BIOS 固件 - 260916](https://dl.radxa.com/dragon/q6a/images/dragon-q6a_flat_build_wp_260916.zip)（适用于 Radxa OS Ubuntu 26.04，如 r8）

  :::warning 版本兼容性

  260916 版 BIOS **不兼容 Radxa OS Ubuntu 24.04**。刷入前请核对系统镜像和 BIOS 固件版本。

  :::

## 硬件设计

- [位号图 V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_components_placement_map_v1.21.pdf)

- [原理图 V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_schematic_v1.21.pdf)

- [尺寸标注图 V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_2d_dimensions_v1.21.pdf)

- [2D DXF 文件 V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_2d_dxf_v1.21.zip)

- [3D STEP 文件 V1.21](https://dl.radxa.com/dragon/q6a/hw/radxa_dragon_q6a_3d_stp_v1.21.zip)
