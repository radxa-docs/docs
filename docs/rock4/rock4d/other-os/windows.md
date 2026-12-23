---
sidebar_position: 11
doc_kind: page
source_of_truth: local
title: "Windows on Arm（UEFI）"
description: "在 ROCK 4D 上使用社区 UEFI 固件 edk2-rk3576 与 woa-rockchip 驱动，从 NVMe 运行 Windows 11 23H2。"
locale: zh
board: rock4d
task_type: install
last_verified: 2026-12-23
---

# Windows on Arm（UEFI）

ROCK 4D 可以使用社区项目 [edk2-rk3576](https://github.com/gahingwoo/edk2-rk3576)（UEFI 固件）和 [woa-rockchip](https://github.com/gahingwoo/woa-rockchip)（Windows 驱动），从 NVMe 运行 Windows 11 23H2（22631）。

:::note
这些是第三方社区项目，不是 Radxa 官方支持的系统。问题请提交到上述仓库。
:::

- UEFI 固件写入 16 MB SPI NOR，Windows 安装在 NVMe 上。
- 推荐 Windows 11 23H2。Windows 11 21H2、22H2 和 Windows 10 2004 至 22H2 也可以安装。Windows 11 24H2 及之后的版本需要 ARMv8.1，RK3576 是 ARMv8.0，无法运行。
- 驱动为测试签名，Windows 桌面会显示 “Test Mode”。

## Windows 下可用的功能

以下状态来自 woa-rockchip README 的状态表和 edk2-rk3576 的 ROCK 4D 说明，均为在一块 ROCK 4D 上运行 Windows 11 23H2 的结果。固件最低需要 0.5.0，建议使用[最新版本](https://github.com/gahingwoo/edk2-rk3576/releases/latest)。

| 功能                                      | 状态                                                                      |
| ----------------------------------------- | ------------------------------------------------------------------------- |
| NVMe（系统盘）                            | 可用                                                                      |
| 以太网                                    | 可用，1 Gbps                                                              |
| HDMI 显示                                 | 可用，GPU 驱动 [wddm-mali](https://github.com/gahingwoo/wddm-mali)        |
| 耳机、耳机麦克风、HDMI 音频               | 可用                                                                      |
| 视频解码：H.264、HEVC、VP9、AV1           | 可用，支持 Edge、Chrome 和 mpv                                            |
| NPU                                       | 可用（[woa-rockchip-npu](https://github.com/gahingwoo/woa-rockchip-npu)） |
| 供应用程序使用的 40-Pin 排针              | 可用，在固件设置中默认关闭                                                |
| 电源键、MaskROM 按键、LED、EEPROM、看门狗 | 可用                                                                      |
| USB-A、USB-C、microSD 卡、耳机插拔检测    | 未测试                                                                    |
| Wi-Fi、蓝牙（AIC8800D80）                 | 不可用，没有驱动                                                          |
| UFS                                       | 不可用，没有驱动                                                          |

:::caution
请使用[驱动包 0.8.1](https://github.com/gahingwoo/woa-rockchip/releases/tag/0.8.1) 或更新版本，它修复了 0.7.0 和 0.8.0 中 GPU 驱动的安全问题。更新已安装的 Windows：解压驱动包，以管理员身份运行 `install.cmd /online rock4d`，然后重启。
:::

![Windows 任务管理器中的 Mali-G52 GPU 和 RK3576 监视器](/img/rock4/4d/windows-gpu-task-manager.webp)

GPU 驱动 wddm-mali 和 RK3576 监视器。图片来自 woa-rockchip 项目（github.com/gahingwoo/woa-rockchip），拍摄于另一块 RK3576 开发板。

![在 RK3576 NPU 上运行 Llama 3.2 1B](/img/rock4/4d/windows-npu-llm.webp)

NPU 驱动运行 Llama 3.2 1B。图片来自 woa-rockchip 项目（github.com/gahingwoo/woa-rockchip），拍摄于另一块 RK3576 开发板。

## 前置条件

- ROCK 4D、一块 NVMe SSD、USB 键盘和 HDMI 显示器。
- 一张 16 GB 或更大的 microSD 卡，或者一个 NVMe SSD 的 USB 硬盘盒。
- [Maskrom Studio](https://github.com/gahingwoo/maskrom-studio/releases/latest) 0.4.0 或更新版本。更早的版本在 Windows 和 Linux 上写入 microSD 卡或 NVMe SSD 时可能失败。
- 一台 Linux 或 macOS 电脑，用于写入固件（第 1、2 步）。目前还不能在 Windows 电脑上通过 MaskROM 写入 ROCK 4D。第 3 步也可以在 Windows 上完成。
- 一根 USB-A 转 USB-A 数据线（ROCK 4D 的 USB-C 口只供电）。
- Windows 11 23H2 ARM64 ISO 和有效的许可证。获取方法见 Maskrom Studio 的 [Windows 镜像说明](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/zh-CN/windows-image.md)。

## 步骤

1. 进入 MaskROM 模式：用 USB-A 转 USB-A 数据线连接 ROCK 4D 上方的 USB 3.0 口和电脑，按住 MaskROM 按键的同时接通电源。电脑上会出现 USB 设备 `2207:350e`。
2. 写入 UEFI 固件：在 Maskrom Studio 中选择 Radxa ROCK 4D，再选择“安装或更新启动固件”。也可以使用浏览器工具 [flash.gahingwoo.com](https://flash.gahingwoo.com/)（Linux 或 macOS 上的 Chrome 或 Edge），或从 [edk2-rk3576 Releases](https://github.com/gahingwoo/edk2-rk3576/releases/latest) 下载 `ROCK4D-spi-edk2-<version>.img`，用 `rkdeveloptool wl 0` 写入。Windows 需要 0.5.0 或更新的固件。
3. 写入 Windows：把 microSD 卡插入电脑，在 Maskrom Studio 的简单模式中选择 Radxa ROCK 4D、“安装 Windows”和 Windows 镜像。它会加入驱动包并写入 microSD 卡，不会改动 SPI NOR。

   ![Maskrom Studio 中选择开发板](/img/rock4/4d/windows-maskrom-studio-board.webp)

   图片来自 Maskrom Studio（github.com/gahingwoo/maskrom-studio）。

4. 在开发板上安装：NVMe SSD 装在 ROCK 4D 上，插入 microSD 卡并开机。如果启动了其他系统，在倒计时期间按 Esc 或 F2，在 Boot Manager 中选择 microSD 卡。安装程序会显示找到的 NVMe SSD，输入 `ERASE` 后才会清空它。看到提示后取出 microSD 卡。
5. 固件会按版本列出 Windows（例如 “Windows 11”）并默认启动它。开机时固件的系统选择菜单如下（英文界面，也可切换为简体中文）：

![固件的系统选择菜单](/img/rock4/4d/windows-boot-picker.webp)

图片来自 edk2-rk3576 项目（github.com/gahingwoo/edk2-rk3576）。

也可以用 USB 硬盘盒代替 microSD 卡：把 NVMe SSD 连接到电脑，在高级模式中选择它作为目标，写入后装回 ROCK 4D 并开机。

固件设置中请保持 “CPU Idle States” 为 Disabled（默认值），开启后 Windows 启动时会蓝屏（0x5C）。

## Windows 与 Armbian

Maskrom Studio 可以在写入 Windows 的同时，把 Armbian 写入 microSD 卡（这一组合目前只在 CI 中测试过）：使用高级模式，并把 NVMe SSD 装入 USB 硬盘盒。它会先通过 MaskROM 读取开发板，所以需要 Linux 或 macOS 电脑，以及 0.5.0 或更新的固件。Windows 安装完成后再插入 microSD 卡。Armbian 通过固件启动管理器中的 “Armbian (U-Boot)” 启动一次，下次重启回到 UEFI。在 Armbian 中不要运行 `armbian-install` 或 `armbian-config` 的引导加载程序更新，它们可能覆盖 SPI NOR 上的固件。

![Maskrom Studio 中选择 Armbian 镜像](/img/rock4/4d/windows-maskrom-studio-armbian.webp)

图片来自 Maskrom Studio（github.com/gahingwoo/maskrom-studio）。

## 恢复

MaskROM 位于 BootROM 中，以上步骤不会改写它，所以随时可以重新写入 SPI NOR。

## 参考

- [edk2-rk3576 ROCK 4D 说明](https://github.com/gahingwoo/edk2-rk3576/blob/main/docs/boards/rock4d.zh-CN.md)
- [woa-rockchip](https://github.com/gahingwoo/woa-rockchip/blob/main/README.zh-CN.md)
- [Maskrom Studio 使用说明](https://github.com/gahingwoo/maskrom-studio/blob/main/docs/zh-CN/use.md)
