---
sidebar_position: 4
---

# 瑞莎 4K 摄像头

![Radxa Camera 4K](/img/accessories/camera-4k.webp)

## 概述

Radxa Camera 4K 是一款适用于 Radxa 产品的高分辨率相机模块，采用索尼 IMX415 图像传感器，具有 829 万像素和高达 4K 的分辨率。 Radxa Camera 4K Module 可用于以下应用：

- 监控摄像头
- FA相机
- 工业相机

## 规格

- 传感器：
  - SONY IMX415
  - 对角线 6.43 mm ( 1/2.8 型 )
  - 8.29万像素
  - Unit cell size: 1.45 µm (H) × 1.45 µm (V)
- Output:
  - MIPI CSI‑2 4‑通道串行数据输出
  - RAW10 / RAW12 输出
- 镜头规格:
  - 接口类型： M12XP0.5
  - 焦距（EFL）：2.95±5%mm
  - 后焦距: 4.64mm
  - 镜间距: 4.00mm
  - 工作温度：‑40°C ~ +85°C
  - FOV

| 视野（对角线/水平/垂直）  | CRA |
| ------------------------- | --- |
| D=88.2±5° H=75±3° V=59±2° | 15° |

- 默认带状电缆长度: 150 mm

## 产品规格书

- [Radxa Camera 4K](https://dl.radxa.com/accessories/camera-4k/radxa_camera_4k_product_brief.pdf)

## 传感器数据手册

- [SONY IMX415](https://dl.radxa.com/accessories/camera-4k/IMX415-AAQR-C_Datasheet_E19504.pdf)

## 物理规格

![Radxa Camera 4K](/img/accessories/camera-4k-spec-1.webp)
![Radxa Camera 4K](/img/accessories/camera-4k-spec-2.webp)

## 引脚定义

| 引脚号 | 定义    | 引脚号 | 定义  | 引脚号 | 定义  | 引脚号 | 定义    |
| ------ | ------- | ------ | ----- | ------ | ----- | ------ | ------- |
| 1      | GND     | 2      | MDN4  | 3      | MDP4  | 4      | GND     |
| 5      | MDN3    | 6      | MDP3  | 7      | GND   | 8      | NC      |
| 9      | NC      | 10     | GND   | 11     | MDN2  | 12     | MDP2    |
| 13     | GND     | 14     | MDN1  | 15     | MDP1  | 16     | GND     |
| 17     | MCN     | 18     | MCP   | 19     | GND   | 20     | MCLK    |
| 21     | GND     | 22     | NC    | 23     | NC    | 24     | SCL     |
| 25     | SDA     | 26     | NC    | 27     | RESET | 28     | VCC3.3V |
| 29     | VCC3.3V | 30     | VCC5V | 31     | VCC5V |        |         |

以下参数适用于摄像头模组侧的 FPC 接口。

- MCLK（20 脚）、SCL（24 脚）、SDA（25 脚）和 RESET（27 脚）的逻辑电平为 1.8 V。
- MCLK（20 脚）的默认频率为 37.125 MHz。
- RESET（27 脚，RST_N）为低电平有效，正常工作时应驱动为高电平。
