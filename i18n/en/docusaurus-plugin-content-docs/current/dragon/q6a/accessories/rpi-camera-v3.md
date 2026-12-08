---
sidebar_position: 1.5
doc_kind: page
---

import CameraHardware from "./\_camera-hardware.mdx";
import CameraUbuntu2604 from "./\_camera-ubuntu-2604.mdx";

# RPi Camera V3

The RPi Camera V3 (Raspberry Pi Camera Module 3) uses an IMX708 sensor and connects to CAM2 or CAM3 on the Radxa Dragon Q6A.

<CameraHardware
  name="RPi Camera V3"
  interface="15-pin 1.0 mm pitch SMD Horizontal FPC connector"
  pins="15-Pin"
  pitch="1.0mm pitch"
  orientation="opposite sides"
  port="CAM2 / CAM3"
  productImage="/en/img/dragon/q6a/rpi-camera-v3-view.webp"
  connectionImage="/en/img/dragon/q6a/rpi-camera-v3-wiring.webp"
/>

## Software enablement

<CameraUbuntu2604>

Install the IMX708 sensor package for the RPi Camera V3.

<NewCodeBlock tip="radxa@dragon-q6a$" type="device">

```bash
sudo apt install chicdk-kodiak-imx708
```

</NewCodeBlock>

</CameraUbuntu2604>
