---
sidebar_position: 11
doc_kind: page
description: Connect, enable, and verify an 8 MHz MCP2515 CAN module on Cubie A5E, A7A, A7S, and A7Z.
---

# MCP2515 CAN Module

Connect an MCP2515 CAN module to SPI1 on the 40-pin header to add a CAN interface to Cubie A5E, A7A, A7S, or A7Z. This guide uses the Radxa OS system image for these boards.

## Prerequisites

Use an MCP2515 CAN module with an **8 MHz crystal** that supports **3.3 V power and 3.3 V logic levels**. Check the crystal marking and the module's electrical specifications before wiring.

![Example MCP2515 CAN module with a crystal marked 8.000](/img/accessories/mcp2515-can/module.webp)

The photo shows how to identify the crystal marking. The pictured TJA1050 CAN transceiver requires a 5 V supply. For the wiring in this guide, choose a module that can operate entirely from a 3.3 V supply. The wiring diagrams use the pictured module to show where the pins are. See the [NXP TJA1050 datasheet](https://www.nxp.com/docs/en/data-sheet/TJA1050.pdf).

## Hardware Connection

Shut down the board and disconnect its power supply. Connect the module to the 40-pin header using the physical pin numbers in the table. The SPI connections are the same on all four boards. The INT pin depends on the board model.

| MCP2515 CAN Module | Cubie A5E | Cubie A7A / A7S / A7Z |
| ------------------ | --------- | --------------------- |
| SI / MOSI          | 19        | 19                    |
| SO / MISO          | 21        | 21                    |
| SCK / CLK          | 23        | 23                    |
| CS                 | 24        | 24                    |
| INT                | 22        | 26                    |
| GND                | GND       | GND                   |
| VCC                | 3.3 V     | 3.3 V                 |

Select your board to view its wiring diagram.

<Tabs queryString="board">

<TabItem value="cubie-a5e" label="Cubie A5E">

![Wiring diagram for the Cubie A5E and MCP2515 CAN module](/img/accessories/mcp2515-can/cubie-a5e-wiring.webp)

</TabItem>

<TabItem value="cubie-a7a" label="Cubie A7A">

![Wiring diagram for the Cubie A7A and MCP2515 CAN module](/img/accessories/mcp2515-can/cubie-a7a-wiring.webp)

</TabItem>

<TabItem value="cubie-a7s" label="Cubie A7S">

![Wiring diagram for the Cubie A7S and MCP2515 CAN module](/img/accessories/mcp2515-can/cubie-a7s-wiring.webp)

</TabItem>

<TabItem value="cubie-a7z" label="Cubie A7Z">

![Wiring diagram for the Cubie A7Z and MCP2515 CAN module](/img/accessories/mcp2515-can/cubie-a7z-wiring.webp)

</TabItem>

</Tabs>

Check the wiring, then power on the board and boot Radxa OS.

## Install the Tools

```bash
sudo apt update
sudo apt install -y can-utils iproute2
```

## Enable the Module

Launch Rsetup from the terminal.

```bash
rsetup
```

1. Go to `Overlays` → `Manage overlays`.
2. Use the arrow keys to find `Enable MCP2515 (8 MHz) on SPI1 CS0` and press `Space` to select it. The checkbox changes from `[ ]` to `[*]`.
3. Press `Enter` to confirm and save the setting.
4. Reboot the system to apply the setting.

## Verify the Device

After rebooting, load the drivers and check the kernel log.

```bash
sudo modprobe mcp251x
sudo modprobe can_raw
sudo dmesg | grep -i mcp251
```

When the module is detected, the kernel log shows a message like the following. Note the CAN interface name in the message.

```text
mcp251x spi1.0 can0: MCP2515 successfully initialized.
```

Check the interface status. If the log shows a different interface name, replace `can0` with that name in the command.

```bash
ip -details link show can0
```

The output should include `mcp251x` and `clock 4000000`. With an 8 MHz crystal, the driver uses a 4 MHz clock to calculate CAN bit timing. The `DOWN` and `STOPPED` states are expected until you configure and bring up the interface.

If the system has multiple CAN interfaces, list the network interfaces and check the driver for each one. Replace `can0` with the interface name you want to inspect. The MCP2515 driver path ends with `/mcp251x`.

```bash
ip -brief link
readlink -f /sys/class/net/can0/device/driver
```
