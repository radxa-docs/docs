---
sidebar_position: 11
doc_kind: page
source_of_truth: local
title: "Windows on Arm (UEFI)"
description: "Run Windows 11 23H2 from NVMe on the ROCK 4D with the community edk2-rk3576 UEFI firmware and the woa-rk3576 drivers."
locale: en
board: rock4d
task_type: install
last_verified: 2026-12-02
---

# Windows on Arm (UEFI)

The ROCK 4D can run Windows 11 23H2 (22631) from NVMe with two community projects: [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576) (UEFI firmware) and [woa-rk3576](https://github.com/gahingwoo/woa-rk3576) (Windows drivers).

:::note
These are third-party community projects, not a system supported by Radxa. Report problems to the repositories above.
:::

- The UEFI firmware goes on the 16 MB SPI NOR, Windows on the NVMe drive.
- Windows 11 23H2 and older only. 24H2 and later need ARMv8.1; the RK3576 is ARMv8.0 and cannot run them.
- The drivers are test-signed, so the Windows desktop shows "Test Mode".

## What works under Windows

From the status table in the woa-rk3576 README and the edk2-rk3576 ROCK 4D notes, each result from one ROCK 4D.

| Feature                                    | Status                                                                        |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| NVMe (boot disk)                           | works                                                                         |
| Ethernet                                   | works, 1 Gbps                                                                 |
| HDMI display                               | works, GPU driver [wddm-mali-g52](https://github.com/gahingwoo/wddm-mali-g52) |
| Headphones, headset microphone, HDMI audio | work                                                                          |
| NPU                                        | works ([woa-rk3576-npu](https://github.com/gahingwoo/woa-rk3576-npu))         |
| Video decoder (VDPU383)                    | works, test tool only, no players yet                                         |
| USB-A, USB-C, microSD card, GPIO/I2C/SPI   | not tried                                                                     |
| Power button, LEDs, EEPROM, watchdog       | built in CI, not run on the board                                             |
| Wi-Fi, Bluetooth (AIC8800D80)              | not available, no driver                                                      |
| UFS                                        | not available, no driver                                                      |

![The Mali-G52 GPU in Windows Task Manager, with the RK3576 monitor](/img/rock4/4d/windows-gpu-task-manager.webp)

The wddm-mali-g52 GPU driver and the RK3576 monitor. Screenshot from the woa-rk3576 project (github.com/gahingwoo/woa-rk3576), taken on another RK3576 board.

![Llama 3.2 1B running on the RK3576 NPU](/img/rock4/4d/windows-npu-llm.webp)

The NPU driver running Llama 3.2 1B. Screenshot from the woa-rk3576 project (github.com/gahingwoo/woa-rk3576), taken on another RK3576 board.

## Prerequisites

- A ROCK 4D and an NVMe SSD.
- A Windows, macOS or Linux computer with [Maskrom Studio](https://github.com/gahingwoo/maskrom-studio).
- A USB-A to USB-A cable (the ROCK 4D's USB-C port carries power only).
- A Windows 11 23H2 ARM64 ISO and a valid licence. Where to get one: Maskrom Studio's [Windows image notes](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/windows-image.md).

## Steps

1. Enter MaskROM mode: connect the upper USB 3.0 port of the ROCK 4D to the computer with the USB-A to USB-A cable, then hold the MaskROM button while plugging in the power supply. The computer sees USB device `2207:350e`. On a Windows computer, first install the WinUSB driver for it with [Zadig](https://zadig.akeo.ie/).
2. Write the UEFI firmware: in Maskrom Studio, choose Radxa ROCK 4D and write the firmware to the SPI NOR. The browser tool [flash.gahingwoo.com](https://flash.gahingwoo.com/) (Chrome or Edge) also works, or download `ROCK4D-spi-edk2-<version>.img` from the [edk2-rk3576 releases](https://github.com/gahingwoo/edk2-rk3576/releases/latest) and write it with `rkdeveloptool wl 0`. Windows needs firmware 0.5.0 or later.
3. Install Windows: put the NVMe SSD in a USB enclosure on the computer, then in Maskrom Studio's Simple mode choose the ROCK 4D and the Windows image. It writes Windows 11 and the RK3576 driver package to the NVMe drive.

   ![Choosing the board in Maskrom Studio](/img/rock4/4d/windows-maskrom-studio-board-en.webp)

   Screenshot from Maskrom Studio (github.com/gahingwoo/maskrom-studio).

4. Put the NVMe SSD back in the ROCK 4D and power on. The firmware lists it as "Windows 11" and boots it by default. At power-on the firmware shows its system picker:

![The firmware's system picker](/img/rock4/4d/windows-boot-picker.webp)

Screenshot from the edk2-rk3576 project (github.com/gahingwoo/edk2-rk3576).

Keep "CPU Idle States" Disabled (the default) in firmware setup. With it on, Windows stops at boot with bugcheck 0x5C.

## Windows and Armbian

Maskrom Studio can write Armbian to a microSD card together with Windows (this combination has run only in CI so far). It needs firmware 0.5.0 or later. Put the card in after Windows has finished installing. Armbian starts once from "Armbian (U-Boot)" in the firmware's boot manager; the next restart is UEFI again. In Armbian, do not run `armbian-install` or the bootloader update of `armbian-config`: they can overwrite the firmware on the SPI NOR.

![Choosing an Armbian image in Maskrom Studio](/img/rock4/4d/windows-maskrom-studio-armbian-en.webp)

Screenshot from Maskrom Studio (github.com/gahingwoo/maskrom-studio).

## Recovery

MaskROM is in the BootROM, which none of these steps writes, so the SPI NOR can always be written again.

## More

- [edk2-rk3576 ROCK 4D notes](https://github.com/gahingwoo/edk2-rk3576/blob/main/docs/boards/rock4d.md)
- [woa-rk3576](https://github.com/gahingwoo/woa-rk3576)
- [Using Maskrom Studio](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/use.md)
