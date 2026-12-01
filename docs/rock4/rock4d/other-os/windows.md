---
sidebar_position: 11
doc_kind: page
source_of_truth: local
title: "Windows on Arm（UEFI）"
description: "在 ROCK 4D 上使用社区 UEFI 固件 edk2-rk3576 与 woa-rk3576 驱动，从 NVMe 运行 Windows 11 23H2。"
locale: zh
board: rock4d
task_type: install
last_verified: 2026-12-02
---

# Windows on Arm（UEFI）

ROCK 4D 可以使用社区项目 [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576)（UEFI 固件）和 [woa-rk3576](https://github.com/gahingwoo/woa-rk3576)（Windows 驱动），从 NVMe 运行 Windows 11 23H2（22631）。

:::note
这些是第三方社区项目，不是 Radxa 官方支持的系统。问题请提交到上述仓库。
:::

- UEFI 固件写入 16 MB SPI NOR，Windows 安装在 NVMe 上。
- 只支持 Windows 11 23H2 及更早版本。24H2 及之后的版本需要 ARMv8.1，RK3576 是 ARMv8.0，无法运行。
- 驱动为测试签名，Windows 桌面会显示 “Test Mode”。

## Windows 下可用的功能

以下状态来自 woa-rk3576 README 的状态表和 edk2-rk3576 的 ROCK 4D 说明，均为在一块 ROCK 4D 上的结果。

| 功能                                   | 状态                                                                       |
| -------------------------------------- | -------------------------------------------------------------------------- |
| NVMe（系统盘）                         | 可用                                                                       |
| 以太网                                 | 可用，1 Gbps                                                               |
| HDMI 显示                              | 可用，GPU 驱动 [wddm-mali-g52](https://github.com/gahingwoo/wddm-mali-g52) |
| 耳机、耳机麦克风、HDMI 音频            | 可用                                                                       |
| NPU                                    | 可用（[woa-rk3576-npu](https://github.com/gahingwoo/woa-rk3576-npu)）      |
| 视频解码（VDPU383）                    | 可用，仅测试工具，播放器尚未使用                                           |
| USB-A、USB-C、microSD 卡、GPIO/I2C/SPI | 未测试                                                                     |
| 电源键、LED、EEPROM、看门狗            | 仅 CI 构建，未在板上运行                                                   |
| Wi-Fi、蓝牙（AIC8800D80）              | 不可用，没有驱动                                                           |
| UFS                                    | 不可用，没有驱动                                                           |

![Windows 任务管理器中的 Mali-G52 GPU 和 RK3576 监视器](/img/rock4/4d/windows-gpu-task-manager.webp)

GPU 驱动 wddm-mali-g52 和 RK3576 监视器。图片来自 woa-rk3576 项目（github.com/gahingwoo/woa-rk3576），拍摄于另一块 RK3576 开发板。

![在 RK3576 NPU 上运行 Llama 3.2 1B](/img/rock4/4d/windows-npu-llm.webp)

NPU 驱动运行 Llama 3.2 1B。图片来自 woa-rk3576 项目（github.com/gahingwoo/woa-rk3576），拍摄于另一块 RK3576 开发板。

## 前置条件

- ROCK 4D 和一块 NVMe SSD。
- 一台 Windows、macOS 或 Linux 电脑，安装 [Maskrom Studio](https://github.com/gahingwoo/maskrom-studio)。
- 一根 USB-A 转 USB-A 数据线（ROCK 4D 的 USB-C 口只供电）。
- Windows 11 23H2 ARM64 ISO 和有效的许可证。获取方法见 Maskrom Studio 的 [Windows 镜像说明](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/zh-CN/windows-image.md)。

## 步骤

1. 进入 MaskROM 模式：用 USB-A 转 USB-A 数据线连接 ROCK 4D 上方的 USB 3.0 口和电脑，按住 MaskROM 按键的同时接通电源。电脑上会出现 USB 设备 `2207:350e`。在 Windows 电脑上需要先用 [Zadig](https://zadig.akeo.ie/) 为它安装 WinUSB 驱动。
2. 写入 UEFI 固件：在 Maskrom Studio 中选择 Radxa ROCK 4D，把固件写入 SPI NOR。也可以使用浏览器工具 [flash.gahingwoo.com](https://flash.gahingwoo.com/)（Chrome 或 Edge），或从 [edk2-rk3576 Releases](https://github.com/gahingwoo/edk2-rk3576/releases/latest) 下载 `ROCK4D-spi-edk2-<version>.img`，用 `rkdeveloptool wl 0` 写入。Windows 需要 0.5.0 或更新的固件。
3. 安装 Windows：把 NVMe SSD 装入 USB 硬盘盒并连接到电脑，在 Maskrom Studio 的简单模式中选择 ROCK 4D 和 Windows 镜像。它会把 Windows 11 和 RK3576 驱动包写入 NVMe。

   ![Maskrom Studio 中选择开发板](/img/rock4/4d/windows-maskrom-studio-board.webp)

   图片来自 Maskrom Studio（github.com/gahingwoo/maskrom-studio）。

4. 把 NVMe SSD 装回 ROCK 4D，开机。固件会以 “Windows 11” 的名称列出并默认启动它。开机时固件的系统选择菜单如下（英文界面，也可切换为简体中文）：

![固件的系统选择菜单](/img/rock4/4d/windows-boot-picker.webp)

图片来自 edk2-rk3576 项目（github.com/gahingwoo/edk2-rk3576）。

固件设置中请保持 “CPU Idle States” 为 Disabled（默认值），开启后 Windows 启动时会蓝屏（0x5C）。

## Windows 与 Armbian

Maskrom Studio 可以在写入 Windows 的同时，把 Armbian 写入 microSD 卡（这一组合目前只在 CI 中测试过）。需要 0.5.0 或更新的固件。Windows 安装完成后再插入 microSD 卡。Armbian 通过固件启动管理器中的 “Armbian (U-Boot)” 启动一次，下次重启回到 UEFI。在 Armbian 中不要运行 `armbian-install` 或 `armbian-config` 的引导加载程序更新，它们可能覆盖 SPI NOR 上的固件。

![Maskrom Studio 中选择 Armbian 镜像](/img/rock4/4d/windows-maskrom-studio-armbian.webp)

图片来自 Maskrom Studio（github.com/gahingwoo/maskrom-studio）。

## 恢复

MaskROM 位于 BootROM 中，以上步骤不会改写它，所以随时可以重新写入 SPI NOR。

## 参考

- [edk2-rk3576 ROCK 4D 说明](https://github.com/gahingwoo/edk2-rk3576/blob/main/docs/boards/rock4d.zh-CN.md)
- [woa-rk3576](https://github.com/gahingwoo/woa-rk3576/blob/main/README.zh-CN.md)
- [Maskrom Studio 使用说明](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/zh-CN/use.md)
