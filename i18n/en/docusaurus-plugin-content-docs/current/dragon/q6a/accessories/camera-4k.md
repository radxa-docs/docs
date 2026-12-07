---
sidebar_position: 1
---

import CameraHardware from "./\_camera-hardware.mdx";
import CameraUbuntu2404 from "./\_camera-ubuntu-2404.mdx";
import CameraUbuntu2604 from "./\_camera-ubuntu-2604.mdx";

# Radxa Camera 4K

The onboard MIPI CSI interface on the Radxa Dragon Q6A connects to the [Radxa Camera 4K](https://radxa.com/products/accessories/camera4k) for image capture.

<CameraHardware
  name="Radxa Camera 4K"
  interface="31-pin 0.3 mm pitch SMD Horizontal FPC connector"
  pins="31-Pin"
  pitch="0.3mm pitch"
  orientation="opposite side"
  port="CAM1"
  productImage="/en/img/common/accessories/camera-4k-view.webp"
  connectionImage="/en/img/common/accessories/camera-4k-dragon-q6a.webp"
/>

## Software enablement

Follow the instructions for the Radxa OS image installed on your Dragon Q6A.

<Tabs queryString="camera-os">
<TabItem value="ubuntu-24.04" label="Ubuntu 24.04 (Software ISP)" default>

<CameraUbuntu2404 overlay="Enable Radxa Camera 4K on CAM1" />

</TabItem>
<TabItem value="ubuntu-26.04" label="Ubuntu 26.04 (Hardware ISP)">

<CameraUbuntu2604 />

</TabItem>
</Tabs>
