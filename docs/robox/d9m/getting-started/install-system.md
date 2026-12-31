---
sidebar_position: 3
---

# 安装系统

## 下载文件

请先从[资源汇总下载](../download.md)页面下载 `global.pac.xz` 系统镜像和 `sddownload` 烧录工具。

解压 `global.pac.xz` 得到 `global.pac`。请选用与烧录电脑的操作系统和处理器架构匹配的 `sddownload` 可执行文件，保留原文件名，并将其与 `global.pac` 放在同一目录下。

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
