---
sidebar_position: 11
doc_kind: page
title: 瑞莎 CM-A7
description: 瑞莎 CM-A7 产品简介与规格，基于全志 A733，兼容树莓派 CM5 载板（RPi CM5 IO Board）。
locale: zh
---

# 瑞莎 CM-A7

## 产品简介

瑞莎 CM-A7 是一款基于全志 A733 的系统模组（SoM），兼容树莓派 CM5 载板（RPi CM5 IO Board）。模组搭载 8 核 CPU、3 TOPS NPU 和最高可选 16 GB 的 LPDDR5 内存，适用于嵌入式开发、多媒体处理和边缘 AI 应用。

模组集成 Wi-Fi 6 / 蓝牙 5.4，提供多种显示、摄像头及外设接口，支持 Android 和 Debian 操作系统。

## 产品外观

<Tabs queryString="product-appearance">

<TabItem value="module" label="核心模组">

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-appearance.webp" alt="瑞莎 CM-A7 正面、斜视与背面外观图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

</TabItem>

<TabItem value="io-board" label="载板">

树莓派 CM5 载板（RPi CM5 IO Board）。

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/rpi-cm5-io-board.webp" alt="树莓派 CM5 载板产品外观图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

</TabItem>

<TabItem value="dev-kit" label="开发套件">

瑞莎 CM-A7 与树莓派 CM5 载板（RPi CM5 IO Board）组成的开发套件。

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-dev-kit.webp" alt="瑞莎 CM-A7 开发套件接口编号标注图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

</TabItem>

</Tabs>

## 产品规格

| 类别                  | 规格                                                                                                                                           |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 系统级芯片（SoC）     | 全志 A733                                                                                                                                      |
| 中央处理器（CPU）     | 8 核处理器<br />- 2 × Cortex-A76，最高主频 2.0 GHz<br />- 6 × Cortex-A55，最高主频 1.8 GHz                                                     |
| 协处理器              | 1 × RISC-V E902，最高主频 200 MHz                                                                                                              |
| 图形处理器（GPU）     | IMG BXM-4-64 MC1<br />- OpenGL ES 1.1/2.0/3.2<br />- OpenCL 3.0<br />- Vulkan 1.3                                                              |
| 神经网络处理器（NPU） | 3 TOPS                                                                                                                                         |
| 内存                  | LPDDR5<br />- 容量：最高可选 16 GB<br />- 内存总线宽度：32 位                                                                                  |
| 视频编解码            | H.265/VP9/AVS2 解码：最高 8K@24 fps<br />H.264 解码：最高 4K@30 fps<br />H.265/H.264 编码：最高 4K@30 fps<br />MJPEG/JPEG 编码：最高 4K@15 fps |
| 显示                  | 1 × HDMI 2.0，最高 4K@60 Hz<br />1 × 2 通道 DisplayPort 1.4<br />1 × 4 通道 MIPI DSI<br />注：DisplayPort 输出与 USB 3.1 共享 Combo PHY 资源   |
| 摄像头                | 1 × 4 通道 MIPI CSI-2<br />1 × 2 通道 MIPI CSI-2                                                                                               |
| PCIe                  | 1 × PCIe 3.0 x1                                                                                                                                |
| 存储                  | 可选板载 eMMC 5.1<br />支持 UFS 3.0、microSD（SD/SDIO 3.0）及 NVMe SSD（PCIe 3.0 x1）扩展                                                      |
| 网络                  | 1 × 千兆以太网 PHY<br />模组集成 Wi-Fi 6 / 蓝牙 5.4 模块（移远 FCU760K）<br />- 1 × 天线接口                                                   |
| USB                   | 1 × USB 3.1 Gen 2<br />3 × USB 2.0                                                                                                             |
| 音频                  | 模组集成 AC101B 音频编解码器<br />- 支持 I²S / PCM / SAI 数字音频<br />- 支持麦克风输入<br />- 支持立体声耳机和扬声器输出                      |
| 外设接口              | UART / I²C / SPI / PWM / GPIO                                                                                                                  |
| 连接器                | 3 × 100-Pin B2B 接口                                                                                                                           |
| 操作系统              | Android<br />Debian                                                                                                                            |
| 机械尺寸              | 55 mm × 40 mm                                                                                                                                  |

## 接口说明

<Tabs queryString="product-interface">

<TabItem value="module" label="核心模组">

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-interface.webp" alt="瑞莎 CM-A7 正反面器件与接口标注图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| 序号 | 名称                         | 序号 | 名称                    | 序号 | 名称                 |
| ---- | ---------------------------- | ---- | ----------------------- | ---- | -------------------- |
| 1    | LPDDR5 内存                  | 4    | 音频编解码器            | 7    | 千兆以太网 PHY       |
| 2    | 全志 A733 SoC                | 5    | 天线接口                | 8    | 3 × 100-Pin B2B 接口 |
| 3    | 板载 Wi-Fi 6 / 蓝牙 5.4 模块 | 6    | SPI NOR Flash（未焊接） | 9    | 可选板载 eMMC 5.1    |

</TabItem>

<TabItem value="dev-kit" label="开发套件">

开发套件由瑞莎 CM-A7 与树莓派 CM5 载板（RPi CM5 IO Board）组成。

:::note 说明

实际功能以接口显示为准，部分功能可能因软件或硬件限制而无法使用。

:::

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-dev-kit-interface.webp" alt="瑞莎 CM-A7 开发套件接口编号标注图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| 序号 | 名称             | 序号 | 名称       | 序号 | 名称                                        |
| ---- | ---------------- | ---- | ---------- | ---- | ------------------------------------------- |
| 1    | 4 通道 MIPI DSI  | 6    | HDMI 0     | 11   | 风扇接口                                    |
| 2    | 电源按键         | 7    | 不支持     | 12   | microSD 卡槽                                |
| 3    | 4 通道 MIPI CSI  | 8    | PoE 接口   | 13   | M.2 M Key 插槽                              |
| 4    | 40-Pin GPIO 排针 | 9    | 千兆以太网 | 14   | 5 V USB-C 供电                              |
| 5    | RTC 电池座       | 10   | 瑞莎 CM-A7 | 15   | 上：USB 2.0 Type-A<br />下：USB-A（5 Gbps） |

</TabItem>

</Tabs>
