---
sidebar_position: 5
doc_kind: page
description: 选择 FPC 排线，连接瑞莎 2M 运动摄像头，在瑞莎系统中启用 AR0234 并使用 GStreamer 预览、拍照和录像。
---

# 瑞莎 2M 运动摄像头

## 产品概述

![瑞莎 2M 运动摄像头正面和背面](/img/accessories/motion-camera-2m-overview.webp)

瑞莎 2M 运动摄像头搭载安森美（onsemi）AR0234 全局快门图像传感器，拥有约 230 万有效像素，支持 1920 × 1200 分辨率，帧率最高可达 120 fps。

全局快门让所有像素同时曝光，减少拍摄高速运动物体时常见的倾斜、拉伸和局部形变。2.88 mm、F2.2 广角镜头提供 98° 对角视场角。摄像头通过 4 通道 MIPI CSI 接口连接主板。

### 应用场景

- **机器人视觉**：感知环境、识别目标、检测障碍物并辅助运动控制。
- **工业检测**：检测生产线上的缺陷、测量尺寸并分析产品质量。
- **条码识读**：在物流分拣、仓储管理和自动化设备中识别条码和二维码。
- **运动追踪**：记录快速移动的目标，用于轨迹分析和动作识别。
- **智能交互**：识别手势、检测人体并开发交互式视觉设备。
- **交通监测**：检测车辆、分析路况并监控交通流量。
- **3D 视觉**：在多摄像头系统中采集图像，用于深度感知和 3D 扫描。

## 产品规格

| 类别          | 参数                                                                      |
| ------------- | ------------------------------------------------------------------------- |
| 产品名称      | 瑞莎 2M 运动摄像头                                                        |
| 图像传感器    | onsemi AR0234                                                             |
| 有效像素      | 约 230 万像素                                                             |
| 分辨率        | 1920 × 1200                                                               |
| 传感器尺寸    | 1/2.6 英寸                                                                |
| 像素尺寸      | 3.0 × 3.0 μm                                                              |
| 快门类型      | 全局快门                                                                  |
| 帧率          | 最高 120 fps                                                              |
| 镜头焦距      | 2.88 mm                                                                   |
| 镜头光圈      | F2.2                                                                      |
| 视场角（FOV） | 对角 98° / 水平 89° / 垂直 58°                                            |
| 镜头结构      | 5 片式镜头（1 片玻璃 + 4 片塑料）                                         |
| 摄像头接口    | 4 通道 MIPI CSI（31-Pin，0.3 mm 间距）                                    |
| 兼容主板      | ROCK 3A / 3B / 3C、ROCK 4D、ROCK 5A / 5B / 5B+ / 5C / 5T / 5 ITX / 5 ITX+ |

## 机械尺寸

![摄像头俯视图、侧视图和底视图，标有安装孔和接口位置](/img/accessories/motion-camera-2m-dimensions.webp)

## 使用指南

### 硬件连接

关闭主板并断开电源。摄像头端为 31-Pin、0.3 mm 间距的接口。根据主板上要使用的 MIPI CSI 接口选择 FPC 排线。

| 主板                                          | FPC 排线                                                                                                                                     |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ROCK 3A / 3B / 3C                             | [AC008](https://radxa.com/products/accessories/fpc-adapter-cable-ac008/)                                                                     |
| ROCK 4D                                       | [AC008](https://radxa.com/products/accessories/fpc-adapter-cable-ac008/) 或 [AC006](https://radxa.com/products/accessories/fpc-cable-ac006/) |
| ROCK 5A / 5B / 5B+ / 5C / 5T / 5 ITX / 5 ITX+ | [AC006](https://radxa.com/products/accessories/fpc-cable-ac006/)                                                                             |

:::note 接线注意事项

- 核对主板和摄像头两端接口的引脚数和间距，按下方对应的接线图确认触点朝向。
- 打开锁扣，将排线平直插到底。排线两侧应与插座边缘对齐，触点不能部分裸露。
- 合上两端锁扣，确认排线没有折痕或松动。

:::

<Tabs queryString="connector">

<TabItem value="31-pin" label="主板 31-Pin，0.3 mm 间距">

使用 [AC006](https://radxa.com/products/accessories/fpc-cable-ac006/) 异面 FPC 排线。两端均为 31-Pin、0.3 mm 间距，金属触点位于排线的相反两面。

![使用 AC006 将摄像头连接到主板的 31-Pin MIPI CSI 接口](/img/accessories/motion-camera-2m-ac006.webp)

</TabItem>

<TabItem value="15-pin" label="主板 15-Pin，1.0 mm 间距">

使用 [AC008](https://radxa.com/products/accessories/fpc-adapter-cable-ac008/) 同面 FPC 排线。将 31-Pin、0.3 mm 间距的一端连接摄像头，将 15-Pin、1.0 mm 间距的一端连接主板。两端的金属触点位于排线的同一面。

![使用 AC008 将摄像头连接到主板的 15-Pin MIPI CSI 接口](/img/accessories/motion-camera-2m-ac008.webp)

</TabItem>

</Tabs>

### 软件使能

接通电源并启动瑞莎系统（Radxa OS）。在终端中运行以下命令打开 Rsetup：

```bash
rsetup
```

:::tip Rsetup 操作提示

使用方向键移动高亮光标，按 `Enter` 确认，按 `Esc` 取消。在多选界面中，按 `Space` 切换选中状态。`[*]` 表示已选中。

:::

1. 进入 `Overlays` → `Manage overlays`。
2. 找到 `[ ] Enable Radxa Camera 2M AR0234 with RAW10 format`。
3. 按 `Space`，确认该项显示为 `[*] Enable Radxa Camera 2M AR0234 with RAW10 format`。
4. 按 `Enter` 保存设置，然后重启主板使配置生效。

:::note

如果找不到该选项，请在 Rsetup 中进入 `System` → `System Update` 更新系统，然后重新检查 Overlay 列表。

:::

### 预览、拍照和录像

以下 GStreamer 命令以 `/dev/video11` 为例。运行 `v4l2-ctl --list-devices` 查看本机设备，按实际情况替换为支持 NV12 输出的摄像头节点。

#### 实时预览

```bash
gst-launch-1.0 v4l2src device=/dev/video11 io-mode=mmap ! video/x-raw,format=NV12,width=1920,height=1200 ! videorate ! video/x-raw,framerate=30/1 ! videoconvert ! autovideosink sync=false
```

#### 拍摄照片

以下命令将照片保存为 `photo.jpg`。每帧都会覆盖上一帧，命令结束后保留最后一张。

```bash
gst-launch-1.0 -e v4l2src device=/dev/video11 io-mode=mmap num-buffers=120 ! video/x-raw,format=NV12,width=1920,height=1200 ! videorate ! video/x-raw,framerate=5/1 ! jpegenc quality=95 ! multifilesink location=photo.jpg
```

#### 录制视频

以下命令需要 `mpph264enc` 编码器。按 `Ctrl+C` 停止录制并保存 `video.mp4`。

```bash
gst-launch-1.0 -e v4l2src device=/dev/video11 io-mode=mmap ! video/x-raw,format=NV12,width=1920,height=1200 ! videorate ! video/x-raw,framerate=30/1 ! mpph264enc bps=10000000 gop=30 ! h264parse ! mp4mux ! filesink location=video.mp4
```

## 引脚定义

下表列出摄像头端 31-Pin MIPI CSI 接口的引脚定义。引脚 1 和 31 的位置见机械尺寸图。

| 引脚编号 | 信号名称         | 功能描述             |
| -------- | ---------------- | -------------------- |
| 1        | GND              | 接地                 |
| 2        | MIPI_D3N         | MIPI 数据通道 3 负极 |
| 3        | MIPI_D3P         | MIPI 数据通道 3 正极 |
| 4        | GND              | 接地                 |
| 5        | MIPI_D2N         | MIPI 数据通道 2 负极 |
| 6        | MIPI_D2P         | MIPI 数据通道 2 正极 |
| 7        | GND              | 接地                 |
| 8        | CLKBN (NC)       | 时钟 B 负极，未连接  |
| 9        | CLKBP (NC)       | 时钟 B 正极，未连接  |
| 10       | GND              | 接地                 |
| 11       | MIPI_D1N         | MIPI 数据通道 1 负极 |
| 12       | MIPI_D1P         | MIPI 数据通道 1 正极 |
| 13       | GND              | 接地                 |
| 14       | MIPI_D0N         | MIPI 数据通道 0 负极 |
| 15       | MIPI_D0P         | MIPI 数据通道 0 正极 |
| 16       | GND              | 接地                 |
| 17       | MIPI_CLKN        | MIPI 时钟负极        |
| 18       | MIPI_CLKP        | MIPI 时钟正极        |
| 19       | GND              | 接地                 |
| 20       | MCLK             | 主时钟信号           |
| 21       | GND              | 接地                 |
| 22       | MCLK1            | 时钟信号 1           |
| 23       | PDN (LDO Enable) | LDO 电源使能控制     |
| 24       | SCL              | I²C 时钟信号         |
| 25       | SDA              | I²C 数据信号         |
| 26       | PDN (NC)         | 未连接               |
| 27       | RESET (XCLR)     | 复位信号             |
| 28       | 3V3              | 3.3 V 供电           |
| 29       | 3V3              | 3.3 V 供电           |
| 30       | 5V (NC)          | 未连接               |
| 31       | 5V (NC)          | 未连接               |
