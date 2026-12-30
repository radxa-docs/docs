---
sidebar_position: 9
title: "Windows 11 on Arm (UEFI) on the ROCK 5 ITX"
description: "Windows 11 on Arm on the ROCK 5 ITX (RK3588) with the community UEFI firmware edk2-rk3588 and the woa-rockchip drivers: GPU driver, video decoder (VPU), NPU and USB 2.0, firmware download and steps. Not yet tested on a ROCK 5."
locale: en
board: rock5itx
task_type: install
last_verified: 2026-12-30

doc_kind: wrapper
source_of_truth: common
imports_resolve_to:
  - i18n/en/docusaurus-plugin-content-docs/current/common/other-system/_windows-uefi-rk3588.mdx
---

import WindowsUefi from '../../../common/other-system/\_windows-uefi-rk3588.mdx';

# Windows 11 on Arm (UEFI) on the ROCK 5 ITX

<WindowsUefi>

| Board      | Firmware image                                                                                      | Radxa pages for writing the old firmware back                                                                               |
| ---------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| ROCK 5 ITX | [`rock-5-itx_UEFI_Release_<version>.img`](https://github.com/gahingwoo/edk2-rk3588/releases/latest) | [Flashing over USB](../low-level-dev/maskrom/README.md), [erasing the eMMC or SPI flash](../low-level-dev/maskrom/erase.md) |

</WindowsUefi>
