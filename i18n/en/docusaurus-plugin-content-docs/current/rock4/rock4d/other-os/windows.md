---
sidebar_position: 11
doc_kind: page
source_of_truth: local
title: "Windows on Arm (UEFI)"
description: "Run Windows 11 23H2 from NVMe on the ROCK 4D with the community edk2-rk3576 UEFI firmware and the woa-rockchip drivers."
locale: en
board: rock4d
task_type: install
last_verified: 2026-12-23
---

# Windows on Arm (UEFI)

The ROCK 4D can run Windows 11 23H2 (22631) from NVMe with two community projects: [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576) (UEFI firmware) and [woa-rockchip](https://github.com/gahingwoo/woa-rockchip) (Windows drivers).

:::note
These are third-party community projects, not a system supported by Radxa. Report problems to the repositories above.
:::

- The UEFI firmware goes on the 16 MB SPI NOR, Windows on the NVMe drive.
- Windows 11 23H2 is recommended. Windows 11 21H2 and 22H2 and Windows 10 2004 to 22H2 can be installed too. Windows 11 24H2 and later need ARMv8.1; the RK3576 is ARMv8.0 and cannot run them.
- The drivers are test-signed, so the Windows desktop shows "Test Mode".

## What works under Windows

From the status table in the woa-rockchip README and the edk2-rk3576 ROCK 4D notes, each result from one ROCK 4D with Windows 11 23H2. Firmware 0.5.0 is the oldest that works; use the [latest release](https://github.com/gahingwoo/edk2-rk3576/releases/latest).

| Feature                                              | Status                                                                    |
| ---------------------------------------------------- | ------------------------------------------------------------------------- |
| NVMe (boot disk)                                     | works                                                                     |
| Ethernet                                             | works, 1 Gbps                                                             |
| HDMI display                                         | works, GPU driver [wddm-mali](https://github.com/gahingwoo/wddm-mali)     |
| Headphones, headset microphone, HDMI audio           | work                                                                      |
| Video decoding: H.264, HEVC, VP9, AV1                | works in Edge, Chrome and mpv                                             |
| NPU                                                  | works ([woa-rockchip-npu](https://github.com/gahingwoo/woa-rockchip-npu)) |
| 40-pin header for applications                       | works, off by default in the firmware setup                               |
| Power button, MaskROM key, LEDs, EEPROM, watchdog    | work                                                                      |
| USB-A, USB-C, microSD card, headphone jack detection | not tried                                                                 |
| Wi-Fi, Bluetooth (AIC8800D80)                        | not available, no driver                                                  |
| UFS                                                  | not available, no driver                                                  |

:::caution
Use [driver package 0.8.1](https://github.com/gahingwoo/woa-rockchip/releases/tag/0.8.1) or later. It fixes a security problem in the GPU driver of 0.7.0 and 0.8.0. To update an installed Windows, unpack the package, run `install.cmd /online rock4d` as administrator and restart.
:::

![The Mali-G52 GPU in Windows Task Manager, with the RK3576 monitor](/img/rock4/4d/windows-gpu-task-manager.webp)

The wddm-mali GPU driver and the RK3576 monitor. Screenshot from the woa-rockchip project (github.com/gahingwoo/woa-rockchip), taken on another RK3576 board.

![Llama 3.2 1B running on the RK3576 NPU](/img/rock4/4d/windows-npu-llm.webp)

The NPU driver running Llama 3.2 1B. Screenshot from the woa-rockchip project (github.com/gahingwoo/woa-rockchip), taken on another RK3576 board.

## Prerequisites

- A ROCK 4D, an NVMe SSD, a USB keyboard and an HDMI display.
- A microSD card of 16 GB or more, or a USB enclosure for the NVMe SSD.
- [Maskrom Studio](https://github.com/gahingwoo/maskrom-studio/releases/latest) 0.4.0 or later. Older versions can fail to write the microSD card or the NVMe SSD on Windows and Linux.
- A Linux or macOS computer for the firmware (steps 1 and 2). Writing over MaskROM from a Windows computer is not available for the ROCK 4D yet. Step 3 also works on Windows.
- A USB-A to USB-A cable (the ROCK 4D's USB-C port carries power only).
- A Windows 11 23H2 ARM64 ISO and a valid licence. Where to get one: Maskrom Studio's [Windows image notes](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/windows-image.md).

## Steps

1. Enter MaskROM mode: connect the upper USB 3.0 port of the ROCK 4D to the computer with the USB-A to USB-A cable, then hold the MaskROM button while plugging in the power supply. The computer sees USB device `2207:350e`.
2. Write the UEFI firmware: in Maskrom Studio, choose Radxa ROCK 4D, then "Install or update the boot firmware". The browser tool [flash.gahingwoo.com](https://flash.gahingwoo.com/) (Chrome or Edge, on Linux or macOS) also works, or download `ROCK4D-spi-edk2-<version>.img` from the [edk2-rk3576 releases](https://github.com/gahingwoo/edk2-rk3576/releases/latest) and write it with `rkdeveloptool wl 0`. Windows needs firmware 0.5.0 or later.
3. Write Windows: put the microSD card in the computer. In Maskrom Studio's Simple mode choose Radxa ROCK 4D, "Install Windows" and the Windows image. The app adds the driver package and writes the card; the SPI NOR is not touched.

   ![Choosing the board in Maskrom Studio](/img/rock4/4d/windows-maskrom-studio-board-en.webp)

   Screenshot from Maskrom Studio (github.com/gahingwoo/maskrom-studio).

4. Install it on the board: with the NVMe SSD in the ROCK 4D, put the card in and power on. If another system starts, press Esc or F2 during the countdown and choose the card in Boot Manager. The installer shows the NVMe SSD it found and erases it only after you type `ERASE`. Take the card out when it says so.
5. The firmware lists Windows by its version, for example "Windows 11", and boots it by default. At power-on the firmware shows its system picker:

![The firmware's system picker](/img/rock4/4d/windows-boot-picker.webp)

Screenshot from the edk2-rk3576 project (github.com/gahingwoo/edk2-rk3576).

With a USB enclosure instead of the card: connect the NVMe SSD to the computer, use Advanced mode and choose it as the target. Then put it in the ROCK 4D and power on.

Keep "CPU Idle States" Disabled (the default) in firmware setup. With it on, Windows stops at boot with bugcheck 0x5C.

## Windows and Armbian

Maskrom Studio can write Armbian to a microSD card together with Windows (this combination has run only in CI so far): use Advanced mode, with the NVMe SSD in a USB enclosure. It reads the board over MaskROM first, so it needs a Linux or macOS computer, and firmware 0.5.0 or later. Put the card in after Windows has finished installing. Armbian starts once from "Armbian (U-Boot)" in the firmware's boot manager; the next restart is UEFI again. In Armbian, do not run `armbian-install` or the bootloader update of `armbian-config`: they can overwrite the firmware on the SPI NOR.

![Choosing an Armbian image in Maskrom Studio](/img/rock4/4d/windows-maskrom-studio-armbian-en.webp)

Screenshot from Maskrom Studio (github.com/gahingwoo/maskrom-studio).

## Recovery

MaskROM is in the BootROM, which none of these steps writes, so the SPI NOR can always be written again.

## More

- [edk2-rk3576 ROCK 4D notes](https://github.com/gahingwoo/edk2-rk3576/blob/main/docs/boards/rock4d.md)
- [woa-rockchip](https://github.com/gahingwoo/woa-rockchip)
- [Using Maskrom Studio](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/use.md)
