---
sidebar_position: 1
doc_kind: page
---

# 快速上手

本节教程目的是为了让大家快速上手使用 CM-A7 产品。

## 产品实物

本教程使用瑞莎 CM-A7 与树莓派 CM5 载板（RPi CM5 IO Board）组成的开发套件。

<div style={{textAlign: 'center'}}>
   <img src="/img/cm-a7/cm-a7-dev-kit.webp" alt="瑞莎 CM-A7 开发套件" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## 使用前提

### 硬件准备

您需要提前准备以下硬件设备：

- 核心模组：瑞莎 CM-A7
- 兼容载板：树莓派 CM5 载板（RPi CM5 IO Board）
- 系统启动介质：microSD 卡（用于安装系统与启动）
- 显示设备：HDMI 数据线与显示器（用于显示图形界面）
- 输入设备：键盘和鼠标（用于图形界面操作）
- 电源适配器：5V Type-C 电源适配器（用于给开发套件供电）

推荐用户使用显示器、键盘和鼠标搭配使用。

## 安装系统

主要介绍安装系统到 microSD 卡。

:::warning 重要提醒
**安装系统会完全格式化 microSD 卡，所有数据将被永久删除！**

请在操作前确认：

- microSD 卡中没有重要数据，或已完成备份
- 选择了正确的存储设备（避免误格式化其他磁盘）
  :::

### 硬件连接

将 microSD 卡插入 microSD 卡读卡器，再将 microSD 卡读卡器插入电脑。

<div style={{ textAlign: "center" }}>
  <img
    src="/img/common/radxa-os/install-system/sd-reader.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

### 下载系统镜像

请访问 [资源汇总下载](../download) 页面，下载系统镜像文件。该镜像文件为 `.img.xz` 格式的压缩包，下载后需要先解压，得到 `.img` 格式的镜像文件才能使用。

:::tip 镜像说明
下载的系统镜像是压缩文件，需要解压后才能使用！
:::

### 安装系统镜像

使用 Balena Etcher 软件可以将系统镜像安装到 microSD 卡中。

:::tip Balena Etcher
对于 Balena Etcher 的安装和使用，可以参考 [Etcher 使用](/common/radxa-os/install-system/balena-etcher) 教程。
:::

#### 选择系统镜像

点击 `Flash from file` 选项，选择自己提前下载并解压好的系统镜像文件。

<div style={{ textAlign: "center" }}>
  <img
    src="/img/common/radxa-os/install-system/etcher-select-image.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

#### 选择存储设备

点击 `Select target` 选项，选择 microSD 卡设备。

<div style={{ textAlign: "center" }}>
  <img
    src="/img/common/radxa-os/install-system/etcher-select-sd-01.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  <img
    src="/img/common/radxa-os/install-system/etcher-select-sd-02.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

#### 开始烧录

点击 `Flash!` 选项，开始烧录系统镜像到 microSD 卡中。

<div style={{ textAlign: "center" }}>
  <img
    src="/img/common/radxa-os/install-system/etcher-flash.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  等待系统安装完成
  <img
    src="/img/common/radxa-os/install-system/etcher-flashing.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  等待系统校验完成
  <img
    src="/img/common/radxa-os/install-system/etcher-valid.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  成功安装系统镜像后，关闭 Etcher 软件！
  <img
    src="/img/common/radxa-os/install-system/etcher-completed.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

## 启动系统

① : 在断电状态下，将 microSD 卡插入载板的 microSD 卡槽

② : 使用 HDMI 数据线连接显示器和载板的 HDMI 接口

③ : 使用载板的 USB-A 接口连接鼠标和键盘

④ : 使用 5V Type-C 电源适配器给开发套件供电

<div style={{textAlign: 'center'}}>
  <img src="/img/cm-a7/cm-a7-hardware-connection.webp" alt="CM-A7 启动系统的硬件连接示意图" style={{width: '100%', maxWidth: '1200px'}} />
</div>

成功启动系统后，显示器会显示登录界面。

<div style={{textAlign: 'center'}}>
   <img src="/img/common/radxa-os/system-config/debian13-succ.webp" alt="CM-A7 系统启动后的登录界面" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## 系统信息

首次启动系统，你需要使用默认的用户名和密码登录。

默认凭据如下：

| 用户名 | 密码  |
| :----: | :---: |
| radxa  | radxa |

## 使用系统

成功启动系统后，您就可以在 CM-A7 上正式使用瑞莎系统。

<div style={{textAlign: 'center'}}>
  <img src="/img/common/radxa-os/system-config/debian13-desktop.webp" alt="Debian 13 系统登录后的桌面" style={{width: '100%', maxWidth: '1200px'}} />
</div>

:::tip 其它启动系统方式
对于想通过其它方式启动系统的用户（如 eMMC 启动系统），可以参考下面教程完成对应系统启动介质安装系统：

- [安装系统到 eMMC](./install-system/emmc-system)

:::
