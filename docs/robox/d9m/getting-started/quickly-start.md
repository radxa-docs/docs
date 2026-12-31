---
sidebar_position: 1
---

import UART_DEBUG from '../../../common/radxa-os/system-config/\_uart_debug.mdx';

# 快速上手

本节教程目的是为了帮助大家快速上手使用瑞莎 RoboX D9M 产品。

## 产品实物

<div style={{ textAlign: "center" }}>
  <img
    src="/robox/d9m/product.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

## 使用前提

您需要提前准备以下硬件设备：

- 主板：瑞莎 RoboX D9M
- 供电：XT60 电源适配器，支持 14–48 V DC 输入，推荐 24 V
- 系统镜像：`global.pac.xz`
- 烧录工具：`sddownload`
- 数据线：双头 USB-A 数据线和 USB 转 TTL 串口数据线

:::warning 供电提醒
请确认电源电压处于 14–48 V DC 范围内，并确认正负极连接正确。推荐使用 24 V 电源。
:::

## 安装系统

请先从[资源汇总下载](../download.md)页面下载 `global.pac.xz` 系统镜像和 `sddownload` 烧录工具。

解压 `global.pac.xz` 得到 `global.pac`。请选用与烧录电脑的操作系统和处理器架构匹配的 `sddownload` 可执行文件，保留原文件名，并将其与 `global.pac` 放在同一目录下。

### 硬件连接

1. 使用双头 USB-A 数据线连接主板和电脑。
2. 主板通电前按住背面的 EDL 按键。
3. 使用 XT60 接口的电源适配器给主板供电。
4. 松开 EDL 按键。

<div style={{ textAlign: "center" }}>
  <img
    src="/robox/d9m/install-connection.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

完成以上操作后，主板会进入系统烧录模式。

### 线刷系统

:::warning 数据安全
烧录会覆盖 eMMC 中已有的数据。请确认设备连接正确，并在操作前备份重要数据。烧录过程中不要断开 USB 数据线或电源。
:::

在上述目录中打开终端（Windows 使用 PowerShell），选择烧录电脑的操作系统，执行对应的命令。

<Tabs queryString="host-os">
<TabItem value="ubuntu" label="Ubuntu（x64）" default>

```bash
chmod +x ./sddownload-linux-x64
sudo ./sddownload-linux-x64 --emmc1 ./global.pac
```

</TabItem>
<TabItem value="macos" label="macOS（ARM64）">

```bash
chmod +x ./sddownload-macos-arm64
./sddownload-macos-arm64 --emmc1 ./global.pac
```

</TabItem>
<TabItem value="windows" label="Windows（x64）">

```powershell
.\sddownload-windows-x64.exe --emmc1 .\global.pac
```

</TabItem>
</Tabs>

烧录过程中，终端会显示各分区的写入进度。出现以下提示表示烧录完成：

```text
PAC consumed and available CRCs verified: ./global.pac
Download successfully
```

## 使用系统

完成系统烧录后，先关闭烧录工具并断开双头 USB-A 数据线。连接 USB 转 TTL 串口数据线到主板的 AP 或 SEC 调试串口，然后通过 XT60 接口重新给主板供电，等待系统启动。

RoboX D9M 支持运行多个系统，AP 和 SEC 串口分别连接不同的系统环境。串口与系统的对应关系如下：

| 调试串口 | 对应系统     | 用户名 | 密码       |
| :------- | :----------- | :----- | :--------- |
| AP       | Ubuntu 26.04 | `root` | `12345678` |
| SEC      | Buildroot    | `root` | 无密码     |

### 串口登录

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
  <img
    src="/robox/d9m/serial-ap.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

  </TabItem>
  <TabItem value="sec" label="SEC 串口">

SEC 串口对应 Buildroot 系统。

- 主板 RXD → 串口工具 TXD
- 主板 TXD → 串口工具 RXD
- 主板 GND → 串口工具 GND

<div style={{ textAlign: "center" }}>
  <img
    src="/robox/d9m/serial-sec.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

  </TabItem>
</Tabs>

<UART_DEBUG baud="115200"/>
