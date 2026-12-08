---
sidebar_position: 3
doc_kind: page
---

# 树莓派 7 英寸一代触摸显示屏

通过 Cubie A7Z 的 MIPI DSI 接口连接树莓派 7 英寸一代触摸显示屏（Raspberry Pi Touch Display）。

:::note
本教程适用于配备 MIPI DSI 接口的 Cubie A7Z V2.00。请通过[硬件接口](../hardware-use/hardware-info)确认主板版本和接口位置。
:::

## 接口规格

| 端口                       | 接口类型                                | 连接方式       |
| -------------------------- | --------------------------------------- | -------------- |
| 显示屏 MIPI DSI 接口       | 15-Pin、1.0 mm 间距的 SMD 卧式 FPC 接口 | 滑动式卡扣     |
| Cubie A7Z 的 MIPI DSI 接口 | 39-Pin、0.3 mm 间距的 SMD 卧式 FPC 接口 | 翻盖式，下接触 |

使用 39-Pin（0.3 mm 间距）转 15-Pin（1.0 mm 间距）的同面 FPC 排线连接两端。 [Radxa FPC Cable AC005](https://radxa.com/products/accessories/fpc-cable-ac005/)

## 硬件连接

关闭主板并断开电源后再接线。

1. 翻开主板背面 MIPI DSI 接口的锁扣。将排线的 39-Pin 端平直插入，金属触点朝向插座的下接触侧，再合上锁扣。
2. 从两侧将显示屏背面 `RPI-DISPLAY` 接口的卡扣向外滑出。将排线的 15-Pin 端平直插入，金属触点朝向远离显示屏的一侧，再将卡扣推回固定排线。
3. 按下表将显示屏背面的 `5V`、`GND` 和 `INT` 接到主板的 [40-Pin GPIO 排针](../hardware-use/pin-gpio)。

   | 显示屏引脚 | 主板物理引脚 | 图中线色 |
   | ---------- | ------------ | -------- |
   | `5V`       | Pin 4（5 V） | 红色     |
   | `GND`      | Pin 6（GND） | 黑色     |
   | `INT`      | Pin 11       | 蓝色     |

4. 对照下图确认排线方向和三个引脚的接线，再给主板上电。

![Cubie A7Z 与树莓派 7 英寸一代触摸显示屏的 MIPI DSI、5 V、GND 和 INT 接线图](/img/cubie/a7z/a7z-raspberry-pi-touch-display-wiring.webp)

## 软件使能

在瑞莎系统的终端中运行以下命令，启动 Rsetup。

```bash
rsetup
```

1. 依次进入 **Overlays** → **Manage overlays**。
2. 找到 **Enable Raspberry Pi 7-inch Display**，按空格键勾选，再按 `Enter` 确认并保存。
3. 重启系统，检查显示画面和触摸输入是否正常。
