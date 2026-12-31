---
sidebar_position: 3
---

# 安装系统

## 下载文件

请先从[资源汇总下载](../download.md)页面下载 `global.pac.xz` 系统镜像和 `sddownload` 烧录工具。

下载完成后，请分别解压系统镜像和烧录工具。系统镜像解压后得到 `global.pac` 文件，烧录工具解压后得到 `sddownload` 可执行文件。

:::tip

建议将 `global.pac` 和 `sddownload` 放在同一目录中，然后在该目录执行烧录命令。如果两个文件位于不同目录，请在线刷系统时在命令中分别填写它们的完整路径。

:::

## 硬件连接

1. 使用双头 USB-A 数据线连接主板和电脑。
2. 主板通电前按住背面的 EDL 按键。
3. 使用 XT60 接口的电源适配器给主板供电。
4. 松开 EDL 按键。

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/install-connection.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

完成以上操作后，主板会进入系统烧录模式。

## 线刷系统

打开终端，进入 `global.pac` 和 `sddownload` 所在目录，执行：

```bash
./sddownload --emmc1 ./global.pac
```

如果 `sddownload` 已加入系统 `PATH`，可以执行：

```bash
sddownload --emmc1 ./global.pac
```

烧录过程中，终端会显示各分区的写入进度。出现以下提示表示烧录完成：

```text
PAC consumed and available CRCs verified: ./global.pac
Download successfully
```

:::warning 数据安全
烧录会覆盖 eMMC 中已有的数据。请确认设备连接正确，并在操作前备份重要数据。烧录过程中不要断开 USB 数据线或电源。
:::
