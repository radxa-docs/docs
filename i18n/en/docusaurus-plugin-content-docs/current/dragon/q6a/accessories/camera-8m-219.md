---
sidebar_position: 1
---

import CameraHardware from "./\_camera-hardware.mdx";
import CameraUbuntu2404 from "./\_camera-ubuntu-2404.mdx";
import CameraUbuntu2604 from "./\_camera-ubuntu-2604.mdx";

# Radxa Camera 8M 219

The onboard MIPI CSI interface on the Radxa Dragon Q6A connects to the [Radxa Camera 8M 219](https://radxa.com/products/accessories/camera-8m-219) for image capture.

<CameraHardware
  name="Radxa Camera 8M 219"
  interface="15-pin 1.0 mm pitch SMD Horizontal FPC connector"
  pins="15-Pin"
  pitch="1.0mm pitch"
  orientation="opposite sides"
  port="CAM2 / CAM3"
  productImage="/en/img/common/accessories/camera-8m-219-view.webp"
  connectionImage="/en/img/common/accessories/camera-8m-219-dragon-q6a.webp"
/>

## Software enablement

Follow the instructions for the Radxa OS image installed on your Dragon Q6A.

<Tabs queryString="camera-os">
<TabItem value="ubuntu-24.04" label="Ubuntu 24.04 (Software ISP)" default>

<CameraUbuntu2404 overlay="Enable Radxa Camera 8M 219" />

### Troubleshooting

#### Check if the camera is recognized

Use the following command to check if the camera is recognized by the system:

<NewCodeBlock tip='radxa@dragon-q6a$' type="device">

```bash
sudo dmesg | grep imx
```

</NewCodeBlock>

The following is an example driver log. Run the preview command above to verify video capture.

```text
[    5.949209] imx219 18-0010: supply VANA not found, using dummy regulator
[    5.951349] imx219 18-0010: supply VDIG not found, using dummy regulator
[    5.951506] imx219 18-0010: supply VDDL not found, using dummy regulator
```

If the terminal outputs the following information, the camera is not recognized by the system, and you need to check if the camera cable is properly installed:

```text
[    5.949209] imx219 18-0010: supply VANA not found, using dummy regulator
[    5.951349] imx219 18-0010: supply VDIG not found, using dummy regulator
[    5.951506] imx219 18-0010: supply VDDL not found, using dummy regulator
[    5.958515] imx219 18-0010: Error reading reg 0x0000: -6
[    5.958522] imx219 18-0010: error -ENXIO: failed to read chip id 219
```

</TabItem>
<TabItem value="ubuntu-26.04" label="Ubuntu 26.04 (Hardware ISP)">

<CameraUbuntu2604 />

</TabItem>
</Tabs>
