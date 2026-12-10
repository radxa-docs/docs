---
sidebar_position: 4
---

# Radxa Camera 4K

![Radxa Camera 4K](/img/accessories/camera-4k.webp)

## Overview

Radxa Camera 4K is an high resolution camera module for Radxa products powered by a Sony IMX415 image sensor with 8.29M pixels and up to 4K resolution. Radxa Camera 4K Module is capable of the following applications:

・ Surveillance cameras  
・ FA cameras  
・ Industrial cameras

## Specification

- Sensor：
  - SONY IMX415
  - Diagonal 6.43 mm (Type 1/2.8)
  - 8.29M pixel
  - Unit cell size: 1.45 µm (H) × 1.45 µm (V)
- Output:
  - MIPI CSI‑2 4‑Lanes serial data output
  - RAW10 / RAW12 output
- Lens Specification:
  - Interface Type： M12XP0.5
  - Focal Length(EFL): 2.95±5%mm
  - Back Focal Length(BFL): 4.64mm
  - Flange Back Length(FBL): 4.00mm
  - Single lens operating temperature：‑40°C ~ +85°C
  - FOV

| Field of view (Diagonal/Horizontal/Vertical) | CRA |
| -------------------------------------------- | --- |
| D=88.2±5° H=75±3° V=59±2°                    | 15° |

- Default ribbon cable length: 150 mm

## Product Brief

- [Radxa Camera 4K](https://dl.radxa.com/accessories/camera-4k/radxa_camera_4k_product_brief.pdf)

## Sensor Datasheet

- [SONY IMX415](https://dl.radxa.com/accessories/camera-4k/IMX415-AAQR-C_Datasheet_E19504.pdf)

## Physical specifications

![Radxa Camera 4K](/img/accessories/camera-4k-spec-1.webp)
![Radxa Camera 4K](/img/accessories/camera-4k-spec-2.webp)

## Pin definitions

| Pin No. | Definition | Pin No. | Definition | Pin No. | Definition | Pin No. | Definition |
| ------- | ---------- | ------- | ---------- | ------- | ---------- | ------- | ---------- |
| 1       | GND        | 2       | MDN4       | 3       | MDP4       | 4       | GND        |
| 5       | MDN3       | 6       | MDP3       | 7       | GND        | 8       | NC         |
| 9       | NC         | 10      | GND        | 11      | MDN2       | 12      | MDP2       |
| 13      | GND        | 14      | MDN1       | 15      | MDP1       | 16      | GND        |
| 17      | MCN        | 18      | MCP        | 19      | GND        | 20      | MCLK       |
| 21      | GND        | 22      | NC         | 23      | NC         | 24      | SCL        |
| 25      | SDA        | 26      | NC         | 27      | RESET      | 28      | VCC3.3V    |
| 29      | VCC3.3V    | 30      | VCC5V      | 31      | VCC5V      |         |            |

These specifications apply to the FPC connector on the camera module.

- MCLK (pin 20), SCL (pin 24), SDA (pin 25), and RESET (pin 27) use 1.8 V logic levels.
- The default MCLK (pin 20) frequency is 37.125 MHz.
- RESET (pin 27, RST_N) is active-low. Drive high for normal operation.
