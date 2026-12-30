---
sidebar_position: 11
title: "ROCK 5B/5B+ 运行 Windows 11 on Arm（UEFI）"
description: "在 ROCK 5B/5B+（RK3588）上使用社区 UEFI 固件 edk2-rk3588 和 woa-rockchip 驱动包运行 Windows 11 on Arm：GPU、视频解码（VPU）、NPU 和 USB 2.0 驱动，固件下载和安装步骤。尚未在 ROCK 5 上测试。"
locale: zh
board: rock5b
task_type: install
last_verified: 2026-12-30

doc_kind: wrapper
source_of_truth: common
imports_resolve_to:
  - docs/common/other-system/_windows-uefi-rk3588.mdx
---

import WindowsUefi from '../../../common/other-system/\_windows-uefi-rk3588.mdx';

# ROCK 5B/5B+ 运行 Windows 11 on Arm（UEFI）

<WindowsUefi>

| 开发板   | 固件镜像                                                                                             | 写回原固件时参考的 Radxa 文档                                          |
| -------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ROCK 5B  | [`rock-5b_UEFI_Release_<version>.img`](https://github.com/gahingwoo/edk2-rk3588/releases/latest)     | [擦除/烧录 SPI 启动固件](../low-level-dev/install-os/rkdevtool_spi.md) |
| ROCK 5B+ | [`rock-5bplus_UEFI_Release_<version>.img`](https://github.com/gahingwoo/edk2-rk3588/releases/latest) | [擦除/烧录 SPI 启动固件](../low-level-dev/install-os/rkdevtool_spi.md) |

</WindowsUefi>
