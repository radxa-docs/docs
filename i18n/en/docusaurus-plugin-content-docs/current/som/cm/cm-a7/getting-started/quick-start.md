---
sidebar_position: 1
doc_kind: page
---

# Quick Start

This guide helps you get started with the CM-A7.

## Product Photos

This guide uses a development kit consisting of the Radxa CM-A7 and the Raspberry Pi CM5 IO Board.

<div style={{textAlign: 'center'}}>
   <img src="/en/img/cm-a7/cm-a7-dev-kit.webp" alt="Radxa CM-A7 Development Kit" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## Prerequisites

### Hardware Preparation

Prepare the following hardware:

- Core Module: Radxa CM-A7
- Compatible Carrier Board: Raspberry Pi CM5 IO Board
- Boot medium: microSD card (for system installation and booting)
- Display: HDMI cable and monitor (for the graphical interface)
- Input devices: keyboard and mouse (for operating the graphical interface)
- Power supply: 5 V Type-C power adapter (to power the development kit)

We recommend using a monitor, keyboard, and mouse together.

## Install the System

This section explains how to install the system to a microSD card.

:::warning Important
**Installing the system will completely format the microSD card and permanently delete all data!**

Before proceeding, make sure that:

- The microSD card contains no important data, or you have backed it up
- You have selected the correct storage device to avoid accidentally formatting another disk
  :::

### Hardware Connection

Insert the microSD card into a card reader, then connect the reader to your computer.

<div style={{ textAlign: "center" }}>
  <img
    src="/en/img/common/radxa-os/install-system/sd-reader.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

### Download the System Image

Visit the [Resource Downloads](../download) page to download the system image. The image is compressed in `.img.xz` format. Extract it to obtain an `.img` file before use.

:::tip Image Note
The downloaded system image is compressed and must be extracted before use!
:::

### Write the System Image

Use Balena Etcher to write the system image to the microSD card.

:::tip Balena Etcher
For instructions on installing and using Balena Etcher, see the [Etcher guide](/common/radxa-os/install-system/balena-etcher).
:::

#### Select the System Image

Click `Flash from file` and select the system image you downloaded and extracted.

<div style={{ textAlign: "center" }}>
  <img
    src="/en/img/common/radxa-os/install-system/etcher-select-image.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

#### Select the Storage Device

Click `Select target` and select the microSD card.

<div style={{ textAlign: "center" }}>
  <img
    src="/en/img/common/radxa-os/install-system/etcher-select-sd-01.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  <img
    src="/en/img/common/radxa-os/install-system/etcher-select-sd-02.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

#### Start Writing

Click `Flash!` to start writing the system image to the microSD card.

<div style={{ textAlign: "center" }}>
  <img
    src="/en/img/common/radxa-os/install-system/etcher-flash.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  Wait for the image to finish writing
  <img
    src="/en/img/common/radxa-os/install-system/etcher-flashing.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  Wait for validation to complete
  <img
    src="/en/img/common/radxa-os/install-system/etcher-valid.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

<div style={{ textAlign: "center" }}>
  Close Etcher after the system image has been successfully written.
  <img
    src="/en/img/common/radxa-os/install-system/etcher-completed.webp"
    style={{ width: "100%", maxWidth: "1200px" }}
  />
</div>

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

:::tip Other Boot Methods
To boot from another medium, such as eMMC, follow the guide below to install the system to that boot medium:

- [Install the System to eMMC](./install-system/emmc-system)

:::
