---
sidebar_position: 2
---

# Radxa RoboX D9M

## Overview

Radxa RoboX D9M is a high-performance robot motion controller for robotics and industrial control. Powered by the SemiDrive D9-Max platform, it integrates 12 Cortex-A55 cores, three pairs of dual-core lockstep Cortex-R5F real-time processors, and an NPU delivering up to 8 TOPS INT8 performance.

Its interfaces include GMSL2 cameras, Gigabit Ethernet, four 100MbE Ethernet ports, six CAN FD ports, RS485, GNSS, UWB, and Wi-Fi 6 / Bluetooth 5, meeting the needs of AMRs, AGVs, robotic arms, mobile platforms, and industrial gateways.

## Product Appearance

| View                 | View                       | View                |
| :------------------- | :------------------------- | :------------------ |
| RoboX D9M front view | RoboX D9M perspective view | RoboX D9M rear view |

<div style={{textAlign: 'center'}}>
  <img src="/robox/d9m/product.webp" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## Specifications

| Item                  | Specification                                                                                |
| --------------------- | -------------------------------------------------------------------------------------------- |
| Product name          | Radxa RoboX D9M                                                                              |
| SoC                   | SemiDrive D9-Max                                                                             |
| CPU                   | 12× Cortex-A55, up to 2.0 GHz                                                                |
| GPU                   | IMG PowerVR 9XM                                                                              |
| Real-time processor   | 3 pairs of dual-core lockstep Cortex-R5F, up to 800 MHz                                      |
| NPU                   | Up to 8 TOPS (INT8)                                                                          |
| Memory                | 32-bit LPDDR4X, up to 16 GB                                                                  |
| Video codec           | H.265 and H.264 hardware encoding and decoding                                               |
| Storage               | Optional onboard eMMC. 2× M.2 M Key 2280 slots supporting AI accelerator cards and NVMe SSDs |
| Display               | 1× LVDS display connector. 1× LVDS backlight power connector                                 |
| Camera                | 1× 4-pin Mini-FAKRA connector supporting up to 4 GMSL2 camera inputs                         |
| Networking            | 1× 1GbE RJ45. 4× 100MbE RJ45. Onboard Wi-Fi 6 / Bluetooth 5. M.2 B Key slot. Nano-SIM slot   |
| USB                   | 1× USB 3.0 Type-A. 3× USB 2.0 Type-A                                                         |
| Audio                 | 1× audio header                                                                              |
| Industrial I/O        | 1× RS485. 6× CAN FD                                                                          |
| Buttons               | EDL, AP reset, SAF reset, and SEC reset buttons                                              |
| Other                 | EDL, IMU, UWB, and GNSS connectors. 2× fan connectors. AP / SAF / SEC debug UARTs            |
| Power                 | XT60, 12–48 V DC input, 24 V recommended                                                     |
| Operating temperature | −40 °C to 85 °C                                                                              |
| Dimensions            | 100 mm × 100 mm                                                                              |

## Interface Description

<div style={{textAlign: 'center'}}>
  <img src="/robox/d9m/interface-numbering.webp" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| No. | Description                                   | No. | Description                                                           | No. | Description                             |
| :-: | :-------------------------------------------- | :-: | :-------------------------------------------------------------------- | :-: | :-------------------------------------- |
|  1  | USB 2.0 Type-A                                |  2  | 1x 4-Pin Mini-FAKRA connector<br/>- Supports 4 GMSL2 cameras          |  3  | USB 3.0 Type-A                          |
|  4  | AP debug UART                                 |  5  | 6x CAN FD connectors                                                  |  6  | RS485 connector                         |
|  7  | M.2 M Key 2280 slot 2<br/>- Supports NVMe SSD |  8  | M.2 M Key 2280 slot 1<br/>- Supports AI accelerator card and NVMe SSD |  9  | Audio header                            |
| 10  | 1GbE RJ45                                     | 11  | 4x 100MbE RJ45<br/>- Supports EtherCAT communication                  | 12  | SAF reset button                        |
| 13  | RTC reset button                              | 14  | AP reset button                                                       | 15  | EDL button                              |
| 16  | M.2 B Key slot                                | 17  | Nano-SIM slot                                                         | 18  | Wi-Fi 6 / Bluetooth 5 antenna connector |
| 19  | Wi-Fi 6 / Bluetooth 5 module                  | 20  | XT60 power connector<br/>- 12–48 V DC input, 24 V recommended         | 21  | IMU connector                           |
| 22  | Fan connector<br/>- AI accelerator cooling    | 23  | SAF debug UART                                                        | 24  | SEC debug UART                          |
| 25  | EDL connector                                 | 26  | LVDS backlight power connector                                        | 27  | LVDS display connector                  |
| 28  | 2× USB 2.0 Type-A                             | 29  | GNSS connector                                                        | 30  | UWB connector                           |
| 31  | Fan connector<br/>- Processor cooling         | 32  | LPDDR4X memory                                                        | 33  | SemiDrive D9-Max                        |
| 34  | Onboard eMMC                                  |     |                                                                       |     |                                         |

## Applications

### Mobile Robotics

Provides visual perception, positioning, navigation, networking, and motion control for AMRs, AGVs, and delivery robots.

### Industrial Robotics

Connects robotic arms, actuators, and industrial sensors through CAN FD, RS485, and real-time control tasks.

### Robot Vision

Connects multiple cameras through GMSL2 and accelerates visual inference and object recognition with the NPU.

### ROS 2 Development

Acts as a ROS 2 robot controller for connecting sensors, actuators, and application software to build complete robotic systems.

## Software Platforms

RoboX D9M supports the following software platforms:

- Linux 6.12
- Ubuntu 26.04
- ROS 2
- FreeRTOS
