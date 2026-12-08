---
sidebar_position: 1.5
doc_kind: page
---

import CameraHardware from "./\_camera-hardware.mdx";
import CameraUbuntu2604 from "./\_camera-ubuntu-2604.mdx";

# 树莓派 V3 摄像头

树莓派 V3 摄像头采用 IMX708 传感器，可连接瑞莎 Dragon Q6A 的 CAM2 或 CAM3 接口。

<CameraHardware
  name="树莓派 V3 摄像头"
  interface="15-Pin 1.0 mm 间距 SMD 卧式 FPC 接口"
  pins="15-Pin"
  pitch="1.0mm 间距"
  orientation="异面"
  port="CAM2 / CAM3"
  productImage="/img/dragon/q6a/rpi-camera-v3-view.webp"
  connectionImage="/img/dragon/q6a/rpi-camera-v3-wiring.webp"
/>

## 软件使能

<CameraUbuntu2604>

安装树莓派 V3 摄像头所需的 IMX708 传感器软件包。

<NewCodeBlock tip="radxa@dragon-q6a$" type="device">

```bash
sudo apt install chicdk-kodiak-imx708
```

</NewCodeBlock>

</CameraUbuntu2604>
