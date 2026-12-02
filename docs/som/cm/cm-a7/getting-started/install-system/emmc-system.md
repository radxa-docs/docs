---
sidebar_position: 2
doc_kind: page
---

import DDUse from '../../../../../common/radxa-os/install-system/\_use_dd_emmc.mdx';

# 安装系统到 eMMC

:::note 说明
教程适用于 CM-A7 板载 eMMC 版本的用户，前提是已通过 microSD 卡启动系统，且系统可以识别板载 eMMC。
:::

<DDUse
  tag="emmc_board"
  board="cm-a7"
  download_page="../../download"
  download_url="https://github.com/radxa-build/radxa-a733/releases/download/rsdk-r9/radxa-a733_trixie_kde_r9.output_512.img.xz"
  path_to_image_unxz="radxa-a733_trixie_kde_r9.output_512.img.xz"
  path_to_image="radxa-a733_trixie_kde_r9.output_512.img"
/>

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
