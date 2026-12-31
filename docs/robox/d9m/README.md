---
sidebar_position: 2
---

# 瑞莎 RoboX D9M

## 产品概述

瑞莎 RoboX D9M 是一款面向机器人与工业控制的高性能机器人控制器，基于芯驰 D9-Max 计算平台，集成 12 核 Cortex-A55、三对双核锁步 Cortex-R5F 实时处理器和最高 8 TOPS INT8 NPU。

接口配置涵盖 GMSL2 摄像头、千兆以太网、4 路百兆以太网、6 路 CAN FD、RS485、GNSS、UWB 以及 Wi-Fi 6 / Bluetooth 5 等连接能力，可满足 AMR、AGV、机械臂、移动平台和工业网关等应用需求。

## 产品外观

| 视图           | 视图               | 视图           |
| :------------- | :----------------- | :------------- |
| RoboX D9M 正面 | RoboX D9M 立体视图 | RoboX D9M 背面 |

<div style={{textAlign: 'center'}}>
  <img src="/robox/d9m/product.webp" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## 产品规格

| 产品名称       | 瑞莎 RoboX D9M                                                              |
| -------------- | --------------------------------------------------------------------------- |
| 主控型号       | 芯驰 D9-Max                                                                 |
| 中央处理器     | 12 核 Cortex-A55，最高 2.0 GHz                                              |
| 图形处理器     | IMG PowerVR 9XM                                                             |
| 实时处理器     | 3 对双核锁步 Cortex-R5F，最高 800 MHz                                       |
| 神经网络处理器 | 最高 8 TOPS（INT8）                                                         |
| 内存           | 32-bit LPDDR4X，最高 16 GB                                                  |
| 视频编解码     | 支持 H.265、H.264 硬件编解码                                                |
| 存储           | 可选板载 eMMC；2×M.2 M Key 2280，支持 AI 加速卡和 NVMe SSD                  |
| 显示           | 1×LVDS 显示接口；1×LVDS 背光电源接口                                        |
| 摄像头         | 1×4-Pin Mini-FAKRA，支持最多 4 路 GMSL2 摄像头输入                          |
| 网络           | 1×1GbE RJ45；4×100MbE RJ45；板载 Wi-Fi 6 / Bluetooth 5；M.2 B Key；Nano-SIM |
| USB            | 1×USB 3.0 Type-A；3×USB 2.0 Type-A                                          |
| 音频           | 1×音频排针                                                                  |
| 工业接口       | 1×RS485；6×CAN FD                                                           |
| 按键           | EDL、AP 重启、SAF 重启、SEC 重启                                            |
| 其他           | EDL、IMU、UWB、GNSS 接口；2×风扇接口；AP / SAF / SEC 调试串口               |
| 供电           | XT60，12–48 V DC 输入，推荐 24 V                                            |
| 工作温度       | −40 °C～85 °C                                                               |
| 尺寸           | 100 mm × 100 mm                                                             |

## 接口说明

<div style={{textAlign: 'center'}}>
  <img src="/robox/d9m/interface-numbering.webp" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| 序号 | 说明                                      | 序号 | 说明                                                  | 序号 | 说明                       |
| :--: | :---------------------------------------- | :--: | :---------------------------------------------------- | :--: | :------------------------- |
|  1   | USB 2.0 Type-A                            |  2   | 1x 4-Pin Mini-FAKRA 接口<br/>- 支持 4 路 GMSL2 摄像头 |  3   | USB 3.0 Type-A             |
|  4   | AP 调试串口                               |  5   | 6x CAN FD 接口                                        |  6   | RS485 接口                 |
|  7   | M.2 M Key 2280 插槽 2<br/>- 支持 NVMe SSD |  8   | M.2 M Key 2280 插槽 1<br/>- 支持 AI 加速卡和 NVMe SSD |  9   | 音频接口                   |
|  10  | 1GbE RJ45                                 |  11  | 4x 100MbE RJ45<br/>- 支持 EtherCAT 通信               |  12  | SAF 重启按键               |
|  13  | RTC 重启按键                              |  14  | AP 重启按键                                           |  15  | EDL 按键                   |
|  16  | M.2 B Key 插槽                            |  17  | Nano-SIM 卡槽                                         |  18  | Wi-Fi / Bluetooth 天线接口 |
|  19  | Wi-Fi / Bluetooth 模组                    |  20  | XT60 电源接口<br/>- 12–48V DC 输入，推荐 24V          |  21  | IMU 接口                   |
|  22  | 风扇接口<br/>- 算力卡散热                 |  23  | SAF 调试串口                                          |  24  | SEC 调试串口               |
|  25  | EDL 接口                                  |  26  | LVDS 背光电源接口                                     |  27  | LVDS 显示接口              |
|  28  | 2×USB 2.0 Type-A                          |  29  | GNSS 接口                                             |  30  | UWB 接口                   |
|  31  | 风扇接口<br/>- 处理器散热                 |  32  | LPDDR4X 内存                                          |  33  | 芯驰 D9-Max                |
|  34  | 板载 eMMC                                 |      |                                                       |      |                            |

## 应用场景

### 移动机器人

为 AMR、AGV 和配送机器人提供视觉感知、定位导航、网络通信与运动控制能力。

### 工业机器人

连接机械臂、执行器和工业传感器，支持 CAN FD、RS485 与实时控制任务。

### 机器人视觉

通过 GMSL2 接入多路摄像头，结合 NPU 加速视觉推理和目标识别。

### ROS 2 开发

作为 ROS 2 机器人主控，连接传感器、执行器和上层应用，构建完整机器人系统。

## 系统平台

RoboX D9M 支持以下系统平台：

- Linux 6.12
- Ubuntu 26.04
- ROS 2
- FreeRTOS
