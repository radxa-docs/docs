---
sidebar_position: 11
doc_kind: page
description: 在 Cubie A5E、A7A、A7S 和 A7Z 上连接、启用并验证 8 MHz MCP2515 CAN 模块。
---

# MCP2515 CAN 模块

通过 40 Pin 排针的 SPI1 接口连接 MCP2515 CAN 模块，为 Cubie A5E、A7A、A7S 或 A7Z 扩展 CAN 接口。本教程适用于上述主板的 Radxa OS 系统镜像。

## 使用前提

使用配有 **8 MHz 晶振**、支持 **3.3 V 供电和 3.3 V 逻辑电平**的 MCP2515 CAN 模块。接线前请检查模块的晶振标识和电气规格。

![带有 8.000 晶振标识的 MCP2515 CAN 模块示例](/img/accessories/mcp2515-can/module.webp)

上图用于辨认晶振标识。图中模块采用的 TJA1050 CAN 收发器需要 5 V 供电。按本教程接线时，请选择整块模块可由 3.3 V 供电的型号。接线图中的模块外观仅用于标示各引脚的位置。参考 [NXP TJA1050 数据手册](https://www.nxp.com/docs/en/data-sheet/TJA1050.pdf)。

## 硬件连接

关闭主板并断开电源，然后按下表把模块接到主板的 40 Pin 排针。表中使用的是排针的物理引脚编号。四款主板的 SPI 接线相同，INT 引脚随型号而异。

| MCP2515 CAN 模块 | Cubie A5E | Cubie A7A / A7S / A7Z |
| ---------------- | --------- | --------------------- |
| SI / MOSI        | 19        | 19                    |
| SO / MISO        | 21        | 21                    |
| SCK / CLK        | 23        | 23                    |
| CS               | 24        | 24                    |
| INT              | 22        | 26                    |
| GND              | GND       | GND                   |
| VCC              | 3.3 V     | 3.3 V                 |

选择主板型号查看接线图。

<Tabs queryString="board">

<TabItem value="cubie-a5e" label="Cubie A5E">

![Cubie A5E 与 MCP2515 CAN 模块接线图](/img/accessories/mcp2515-can/cubie-a5e-wiring.webp)

</TabItem>

<TabItem value="cubie-a7a" label="Cubie A7A">

![Cubie A7A 与 MCP2515 CAN 模块接线图](/img/accessories/mcp2515-can/cubie-a7a-wiring.webp)

</TabItem>

<TabItem value="cubie-a7s" label="Cubie A7S">

![Cubie A7S 与 MCP2515 CAN 模块接线图](/img/accessories/mcp2515-can/cubie-a7s-wiring.webp)

</TabItem>

<TabItem value="cubie-a7z" label="Cubie A7Z">

![Cubie A7Z 与 MCP2515 CAN 模块接线图](/img/accessories/mcp2515-can/cubie-a7z-wiring.webp)

</TabItem>

</Tabs>

确认接线后，接通主板电源并启动 Radxa OS。

## 安装工具

```bash
sudo apt update
sudo apt install -y can-utils iproute2
```

## 软件使能

在终端启动 Rsetup。

```bash
rsetup
```

1. 进入 `Overlays` → `Manage overlays`。
2. 使用方向键找到 `Enable MCP2515 (8 MHz) on SPI1 CS0`，按空格键选中。选项前的 `[ ]` 会变为 `[*]`。
3. 按 `Enter` 确认并保存设置。
4. 重启系统，使配置生效。

## 验证设备

重启后，加载驱动并检查内核日志。

```bash
sudo modprobe mcp251x
sudo modprobe can_raw
sudo dmesg | grep -i mcp251
```

识别成功时，内核日志会显示类似信息。记下日志中的 CAN 接口名称。

```text
mcp251x spi1.0 can0: MCP2515 successfully initialized.
```

查看该接口的状态。如果日志中显示其他接口名称，将命令中的 `can0` 替换为实际名称。

```bash
ip -details link show can0
```

输出中应包含 `mcp251x` 和 `clock 4000000`。对于 8 MHz 晶振，驱动使用 4 MHz 时钟计算 CAN 位时序。尚未配置和启用接口时，`DOWN` 和 `STOPPED` 是正常状态。

如果系统有多个 CAN 接口，可以列出网络接口并检查对应的驱动。对相应接口执行以下命令，将 `can0` 替换为要检查的接口名。MCP2515 对应的驱动路径以 `/mcp251x` 结尾。

```bash
ip -brief link
readlink -f /sys/class/net/can0/device/driver
```
