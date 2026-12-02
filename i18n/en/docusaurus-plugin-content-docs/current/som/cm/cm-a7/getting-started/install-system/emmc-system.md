---
sidebar_position: 2
doc_kind: page
---

import DDUse from '../../../../../common/radxa-os/install-system/\_use_dd_emmc.mdx';

# Install the System to eMMC

:::note Note
This guide applies to CM-A7 variants with onboard eMMC. The system must already be running from a microSD card and able to detect the onboard eMMC.
:::

<DDUse
  tag="emmc_board"
  board="cm-a7"
  download_page="../../download"
  download_url="https://github.com/radxa-build/radxa-a733/releases/download/rsdk-r9/radxa-a733_trixie_kde_r9.output_512.img.xz"
  path_to_image_unxz="radxa-a733_trixie_kde_r9.output_512.img.xz"
  path_to_image="radxa-a733_trixie_kde_r9.output_512.img"
/>

## Boot the System

① : With the power disconnected, insert the microSD card into the carrier board's microSD card slot

② : Connect the monitor to the carrier board's HDMI port using an HDMI cable

③ : Connect the mouse and keyboard to the carrier board's USB-A ports

④ : Power the development kit using a 5 V Type-C power adapter

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-hardware-connection.webp" alt="CM-A7 hardware connections for booting the system" style={{width: '100%', maxWidth: '1200px'}} />
</div>

Once the system boots successfully, the monitor displays the login screen.

<div style={{textAlign: 'center'}}>
   <img src="/en/img/common/radxa-os/system-config/debian13-succ.webp" alt="CM-A7 login screen after booting" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## System Information

On the first boot, log in with the default username and password.

The default credentials are:

| Username | Password |
| :------: | :------: |
|  radxa   |  radxa   |

## Use the System

Once the system boots successfully, you can start using Radxa OS on the CM-A7.

<div style={{textAlign: 'center'}}>
  <img src="/en/img/common/radxa-os/system-config/debian13-desktop.webp" alt="Debian 13 desktop after logging in" style={{width: '100%', maxWidth: '1200px'}} />
</div>
