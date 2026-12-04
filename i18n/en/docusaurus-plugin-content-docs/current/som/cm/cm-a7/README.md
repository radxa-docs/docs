---
sidebar_position: 11
doc_kind: page
title: Radxa CM-A7
description: Radxa CM-A7 overview and specifications, based on the Allwinner A733 and compatible with the Raspberry Pi CM5 IO Board.
locale: en
---

# Radxa CM-A7

## Product Overview

The Radxa CM-A7 is a system on module (SoM) based on the Allwinner A733, compatible with the Raspberry Pi CM5 IO Board. It features an octa-core CPU, a 3 TOPS NPU, and up to 16 GB of LPDDR5 memory for embedded development, multimedia processing, and edge AI applications.

The module integrates Wi-Fi 6 and Bluetooth 5.4, provides display, camera, and peripheral interfaces, and supports Android and Debian.

## Product Appearance

<Tabs queryString="product-appearance">

<TabItem value="module" label="Core Module">

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-appearance.webp" alt="Radxa CM-A7 front, angled, and rear views" style={{width: '100%', maxWidth: '1200px'}} />
</div>

</TabItem>

<TabItem value="io-board" label="Carrier Board">

Raspberry Pi CM5 IO Board.

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/rpi-cm5-io-board.webp" alt="Raspberry Pi CM5 IO Board appearance" style={{width: '100%', maxWidth: '1200px'}} />
</div>

</TabItem>

<TabItem value="dev-kit" label="Development Kit">

A development kit consisting of the Radxa CM-A7 and the Raspberry Pi CM5 IO Board.

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-dev-kit.webp" alt="Radxa CM-A7 development kit with numbered interface labels" style={{width: '100%', maxWidth: '1200px'}} />
</div>

</TabItem>

</Tabs>

## Specifications

| Category              | Specification                                                                                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| System on Chip (SoC)  | Allwinner A733                                                                                                                                                     |
| CPU                   | Octa-core processor<br />- 2 × Cortex-A76, up to 2.0 GHz<br />- 6 × Cortex-A55, up to 1.8 GHz                                                                      |
| Coprocessor           | 1 × RISC-V E902, up to 200 MHz                                                                                                                                     |
| GPU                   | IMG BXM-4-64 MC1<br />- OpenGL ES 1.1/2.0/3.2<br />- OpenCL 3.0<br />- Vulkan 1.3                                                                                  |
| NPU                   | 3 TOPS                                                                                                                                                             |
| Memory                | LPDDR5<br />- Capacity: up to 16 GB<br />- Memory bus width: 32 bits                                                                                               |
| Video Codec           | H.265/VP9/AVS2 decoding: up to 8K@24 fps<br />H.264 decoding: up to 4K@30 fps<br />H.265/H.264 encoding: up to 4K@30 fps<br />MJPEG/JPEG encoding: up to 4K@15 fps |
| Display               | 1 × HDMI 2.0, up to 4K@60 Hz<br />1 × 2-lane DisplayPort 1.4<br />1 × 4-lane MIPI DSI<br />Note: DisplayPort output shares Combo PHY resources with USB 3.1        |
| Camera                | 1 × 4-lane MIPI CSI-2<br />1 × 2-lane MIPI CSI-2                                                                                                                   |
| PCIe                  | 1 × PCIe 3.0 x1                                                                                                                                                    |
| Storage               | Optional onboard eMMC 5.1<br />Supports UFS 3.0, microSD (SD/SDIO 3.0), and NVMe SSD (PCIe 3.0 x1) expansion                                                       |
| Networking            | 1 × Gigabit Ethernet PHY<br />Integrated Wi-Fi 6 / Bluetooth 5.4 module (Quectel FCU760K)<br />- 1 × Antenna Connector                                             |
| USB                   | 1 × USB 3.1 Gen 2<br />3 × USB 2.0                                                                                                                                 |
| Audio                 | Integrated AC101B audio codec<br />- Supports I²S / PCM / SAI digital audio<br />- Supports microphone input<br />- Supports stereo headphone and speaker output   |
| Peripheral Interfaces | UART / I²C / SPI / PWM / GPIO                                                                                                                                      |
| Connectors            | 3 × 100-Pin B2B Connectors                                                                                                                                         |
| Operating Systems     | Android<br />Debian                                                                                                                                                |
| Dimensions            | 55 mm × 40 mm                                                                                                                                                      |

## Interfaces

<Tabs queryString="product-interface">

<TabItem value="module" label="Core Module">

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-interface.webp" alt="Radxa CM-A7 front and rear component and interface labels" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| No. | Name                                   | No. | Name                       | No. | Name                       |
| --- | -------------------------------------- | --- | -------------------------- | --- | -------------------------- |
| 1   | LPDDR5 Memory                          | 4   | Audio Codec                | 7   | Gigabit Ethernet PHY       |
| 2   | Allwinner A733 SoC                     | 5   | Antenna Connector          | 8   | 3 × 100-Pin B2B Connectors |
| 3   | Onboard Wi-Fi 6 / Bluetooth 5.4 module | 6   | SPI NOR Flash (Not fitted) | 9   | Optional onboard eMMC 5.1  |

</TabItem>

<TabItem value="dev-kit" label="Development Kit">

The development kit consists of the Radxa CM-A7 and the Raspberry Pi CM5 IO Board.

:::note Note

Refer to the interface diagram for available functions. Some functions may be unavailable due to software or hardware limitations.

:::

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-dev-kit-interface.webp" alt="Radxa CM-A7 development kit with numbered interface labels" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| No. | Name               | No. | Name             | No. | Name                                            |
| --- | ------------------ | --- | ---------------- | --- | ----------------------------------------------- |
| 1   | 4-lane MIPI DSI    | 6   | HDMI 0           | 11  | Fan Connector                                   |
| 2   | Power Button       | 7   | Not supported    | 12  | microSD Card Slot                               |
| 3   | 4-lane MIPI CSI    | 8   | PoE Connector    | 13  | M.2 M Key Slot                                  |
| 4   | 40-Pin GPIO Header | 9   | Gigabit Ethernet | 14  | 5 V USB-C Power Input                           |
| 5   | RTC Battery Holder | 10  | Radxa CM-A7      | 15  | Top: USB 2.0 Type-A<br />Bottom: USB-A (5 Gbps) |

</TabItem>

</Tabs>
