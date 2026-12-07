---
sidebar_position: 1
---

import CameraHardware from "./\_camera-hardware.mdx";
import CameraUbuntu2404 from "./\_camera-ubuntu-2404.mdx";
import CameraUbuntu2604 from "./\_camera-ubuntu-2604.mdx";

# 瑞莎 4K 摄像头

瑞莎 Dragon Q6A 的板载 MIPI CSI 接口可连接[瑞莎 4K 摄像头](https://radxa.com/products/accessories/camera4k)，用于采集图像。

<CameraHardware
  name="瑞莎 4K 摄像头"
  interface="31-Pin 0.3 mm 间距 SMD 卧式 FPC 接口"
  pins="31-Pin"
  pitch="0.3mm 间距"
  orientation="异面"
  port="CAM1"
  productImage="/img/common/accessories/camera-4k-view.webp"
  connectionImage="/img/common/accessories/camera-4k-dragon-q6a.webp"
/>

## 软件使能

请选择 Dragon Q6A 当前安装的 Radxa OS 镜像版本。

<Tabs queryString="camera-os">
<TabItem value="ubuntu-24.04" label="Ubuntu 24.04 (软件 ISP)" default>

<CameraUbuntu2404 overlay="Enable Radxa Camera 4K on CAM1" />

</TabItem>
<TabItem value="ubuntu-26.04" label="Ubuntu 26.04 (硬件 ISP)">

<CameraUbuntu2604 />

</TabItem>
</Tabs>
