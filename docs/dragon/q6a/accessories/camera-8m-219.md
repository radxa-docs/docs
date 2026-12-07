---
sidebar_position: 1
---

import CameraHardware from "./\_camera-hardware.mdx";
import CameraUbuntu2404 from "./\_camera-ubuntu-2404.mdx";
import CameraUbuntu2604 from "./\_camera-ubuntu-2604.mdx";

# 瑞莎 8M 219 摄像头

瑞莎 Dragon Q6A 的板载 MIPI CSI 接口可连接[瑞莎 8M 219 摄像头](https://radxa.com/products/accessories/camera-8m-219)，用于采集图像。

<CameraHardware
  name="瑞莎 8M 219 摄像头"
  interface="15-Pin 1.0 mm 间距 SMD 卧式 FPC 接口"
  pins="15-Pin"
  pitch="1.0mm 间距"
  orientation="异面"
  port="CAM2 / CAM3"
  productImage="/img/common/accessories/camera-8m-219-view.webp"
  connectionImage="/img/common/accessories/camera-8m-219-dragon-q6a.webp"
/>

## 软件使能

请选择 Dragon Q6A 当前安装的 Radxa OS 镜像版本。

<Tabs queryString="camera-os">
<TabItem value="ubuntu-24.04" label="Ubuntu 24.04 (软件 ISP)" default>

<CameraUbuntu2404 overlay="Enable Radxa Camera 8M 219" />

### 排查指南

#### 检查摄像头是否被识别

使用以下命令检查摄像头是否被系统识别：

<NewCodeBlock tip='radxa@dragon-q6a$' type="device">

```bash
sudo dmesg | grep imx
```

</NewCodeBlock>

以下是驱动日志示例。`dummy regulator` 提示本身无法确认摄像头能否出图，请运行上面的预览命令验证。

```text
[    5.949209] imx219 18-0010: supply VANA not found, using dummy regulator
[    5.951349] imx219 18-0010: supply VDIG not found, using dummy regulator
[    5.951506] imx219 18-0010: supply VDDL not found, using dummy regulator
```

若终端输出以下信息，说明摄像头未被系统识别，需要检查摄像头排线是否安装到位：

```text
[    5.949209] imx219 18-0010: supply VANA not found, using dummy regulator
[    5.951349] imx219 18-0010: supply VDIG not found, using dummy regulator
[    5.951506] imx219 18-0010: supply VDDL not found, using dummy regulator
[    5.958515] imx219 18-0010: Error reading reg 0x0000: -6
[    5.958522] imx219 18-0010: error -ENXIO: failed to read chip id 219
```

</TabItem>
<TabItem value="ubuntu-26.04" label="Ubuntu 26.04 (硬件 ISP)">

<CameraUbuntu2604 />

</TabItem>
</Tabs>
