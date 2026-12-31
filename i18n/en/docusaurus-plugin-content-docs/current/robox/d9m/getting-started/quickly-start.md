---
sidebar_position: 1
---

import UART_DEBUG from '../../../common/radxa-os/system-config/\_uart_debug.mdx';

# Quick Start

This tutorial helps you get started with the Radxa RoboX D9M.

## Product Overview

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/product.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

## Prerequisites

Prepare the following hardware:

- Board: Radxa RoboX D9M
- Power supply: XT60 power adapter, 14–48 V DC input, 24 V recommended
- System image: `global.pac.xz`
- Flashing tool: `sddownload`
- Cables: dual USB-A cable and USB-to-TTL serial cable

:::warning Power supply
Make sure the input voltage is within 14–48 V DC and that the polarity is correct. A 24 V power supply is recommended.
:::

## Install the System

Download the `global.pac.xz` system image and the `sddownload` flashing tool from the [Downloads](../download.md) page.

Extract `global.pac.xz` to get `global.pac`. Choose the `sddownload` executable for the operating system and processor architecture of the host computer. Save it alongside `global.pac` without renaming it.

### Hardware Connection

1. Connect the board to the computer with a dual USB-A cable.
2. Press and hold the EDL button on the back of the board before applying power.
3. Connect the 14–48 V power supply to the XT60 connector.
4. Release the EDL button.

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/install-connection.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

The board enters system flashing mode after these steps.

### Flash the System

:::warning Data safety
Flashing overwrites the existing eMMC data. Check the target device and back up important data before flashing. Do not disconnect the USB cable or power during flashing.
:::

Open a terminal in that directory (PowerShell on Windows). Select the operating system of your host computer and run the commands in that tab.

<Tabs queryString="host-os">
<TabItem value="ubuntu" label="Ubuntu (x64)" default>

```bash
chmod +x ./sddownload-linux-x64
sudo ./sddownload-linux-x64 --emmc1 ./global.pac
```

</TabItem>
<TabItem value="macos" label="macOS (ARM64)">

```bash
chmod +x ./sddownload-macos-arm64
./sddownload-macos-arm64 --emmc1 ./global.pac
```

</TabItem>
<TabItem value="windows" label="Windows (x64)">

```powershell
.\sddownload-windows-x64.exe --emmc1 .\global.pac
```

</TabItem>
</Tabs>

The terminal displays the progress for each partition. Flashing is complete when you see:

```text
PAC consumed and available CRCs verified: ./global.pac
Download successfully
```

## Use the System

After flashing, close the flashing tool and disconnect the dual USB-A cable. Connect the USB-to-TTL serial cable to the AP or SEC debug UART, then power the board through the XT60 connector.

RoboX D9M supports multiple operating systems. The AP and SEC UARTs connect to different system environments:

| Debug UART | System       | Username | Password   |
| :--------- | :----------- | :------- | :--------- |
| AP         | Ubuntu 26.04 | `root`   | `12345678` |
| SEC        | Buildroot    | `root`   | None       |

### Serial Login

Serial parameters:

- Baud rate: 115200
- Data bits: 8
- Stop bits: 1
- Parity: None
- Flow control: None

Connect the board RXD to the adapter TXD, board TXD to adapter RXD, and GND to GND. Do not connect the adapter VCC to the board.

<Tabs>
  <TabItem value="ap" label="AP UART" default>

The AP UART connects to Ubuntu 26.04.

- Board RXD → adapter TXD
- Board TXD → adapter RXD
- Board GND → adapter GND

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/serial-ap.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

  </TabItem>
  <TabItem value="sec" label="SEC UART">

The SEC UART connects to Buildroot.

- Board RXD → adapter TXD
- Board TXD → adapter RXD
- Board GND → adapter GND

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/serial-sec.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

  </TabItem>
</Tabs>

<UART_DEBUG baud="115200" />
