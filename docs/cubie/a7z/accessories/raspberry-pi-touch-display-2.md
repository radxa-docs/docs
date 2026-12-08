---
sidebar_position: 2
doc_kind: page
---

# 树莓派 7 英寸二代触摸显示屏

通过 Cubie A7Z 的 MIPI DSI 接口连接树莓派 7 英寸二代触摸显示屏（Raspberry Pi Touch Display 2）。

:::note
本教程适用于配备 MIPI DSI 接口的 Cubie A7Z V2.00。请通过[硬件接口](../hardware-use/hardware-info)确认主板版本和接口位置。
:::

## 接口规格

| 端口                       | 接口类型                                | 连接方式       |
| -------------------------- | --------------------------------------- | -------------- |
| 显示屏 MIPI DSI 接口       | 15-Pin、1.0 mm 间距的 SMD 卧式 FPC 接口 | 滑动式卡扣     |
| Cubie A7Z 的 MIPI DSI 接口 | 39-Pin、0.3 mm 间距的 SMD 卧式 FPC 接口 | 翻盖式，下接触 |

连接这两个接口需要一条 39-Pin（0.3 mm 间距）转 15-Pin（1.0 mm 间距）的同面 [Radxa FPC Cable AC005](https://radxa.com/products/accessories/fpc-cable-ac005/) 排线。显示屏还需通过单独的 5 V 电源线供电。

## 硬件连接

先关闭主板并断开电源，再连接排线和显示屏电源线。

1. 翻开主板背面的 MIPI DSI 接口的锁扣。将排线的 39-Pin 端平直插入，金属触点朝向插座的下接触侧，然后合上锁扣。
2. 捏住显示屏接口卡扣的两侧，沿排线插拔方向向外滑开。将排线的 15-Pin 端平直插入，金属触点朝向远离显示屏的一侧，再将卡扣推回固定排线。
3. 将电源线的小插头插入显示屏背面的 `J1` 电源接口。在主板的 [40-Pin GPIO 排针](../hardware-use/pin-gpio)上，将红线接到物理引脚 **2（5 V）**，将黑线接到物理引脚 **6（GND）**。
4. 对照下图检查排线和电源线的连接，确认 5 V 与 GND 接线正确后，再给主板上电。

![Cubie A7Z 与树莓派 7 英寸二代触摸显示屏的 MIPI DSI 排线和 5 V 供电接线图](/img/cubie/a7z/a7z-raspberry-pi-touch-display-2-wiring.webp)

## 软件使能

在瑞莎系统的终端中运行以下命令，启动 Rsetup。

```bash
rsetup
```

1. 依次进入 **Overlays** → **Manage overlays**。
2. 找到 **Enable Raspberry Pi 7-inch Display 2**，按空格勾选，再按 `Enter` 确认并保存。
3. 重启系统，检查显示屏是否正常显示。
