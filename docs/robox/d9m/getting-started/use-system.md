---
sidebar_position: 4
---

import UART_DEBUG from '../../../common/radxa-os/system-config/\_uart_debug.mdx';

# 使用系统

完成系统烧录后，先关闭烧录工具并断开双头 USB-A 数据线。连接 USB 转 TTL 串口数据线到主板的 AP 或 SEC 调试串口，然后通过 XT60 接口重新给主板供电，等待系统启动。

RoboX D9M 支持运行多个系统，AP 和 SEC 串口分别连接不同的系统环境。串口与系统的对应关系如下：

| 调试串口 | 对应系统     | 用户名 | 密码       |
| :------- | :----------- | :----- | :--------- |
| AP       | Ubuntu 26.04 | `root` | `12345678` |
| SEC      | Buildroot    | `root` | 无密码     |

## 串口登录

:::info
串口通讯参数

- 波特率：115200
- 数据位：8
- 停止位：1
- 校验位：无
- 流控：无
  :::

使用 USB 转 TTL 串口工具连接时，主板 RXD 连接串口工具 TXD，主板 TXD 连接串口工具 RXD，主板 GND 连接串口工具 GND。VCC 线不要连接到主板。

<Tabs>
  <TabItem value="ap" label="AP 串口" default>

AP 串口对应 Ubuntu 26.04 系统。

- 主板 RXD → 串口工具 TXD
- 主板 TXD → 串口工具 RXD
- 主板 GND → 串口工具 GND

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/serial-ap.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

  </TabItem>
  <TabItem value="sec" label="SEC 串口">

SEC 串口对应 Buildroot 系统。

- 主板 RXD → 串口工具 TXD
- 主板 TXD → 串口工具 RXD
- 主板 GND → 串口工具 GND

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/serial-sec.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

  </TabItem>
</Tabs>

<UART_DEBUG baud="115200" />
