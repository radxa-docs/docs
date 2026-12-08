---
sidebar_position: 2
doc_kind: page
---

# Raspberry Pi 7-inch Touch Display 2

Connect the 7-inch Raspberry Pi Touch Display 2 to the MIPI DSI connector on the Cubie A7Z.

:::note
This guide applies to the Cubie A7Z V2.00, which has a MIPI DSI connector. See [Hardware Interfaces](../hardware-use/hardware-info) to identify the board revision and connector.
:::

## Interface Specifications

| Port               | Connector type                                     | Lock and contact type     |
| ------------------ | -------------------------------------------------- | ------------------------- |
| Display MIPI DSI   | 15-pin, 1.0 mm pitch, horizontal SMD FPC connector | Sliding retaining clip    |
| Cubie A7Z MIPI DSI | 39-pin, 0.3 mm pitch, horizontal SMD FPC connector | Flip-lock, bottom contact |

To connect the two ports, use a 39-pin (0.3 mm pitch) to 15-pin (1.0 mm pitch) [Radxa FPC Cable AC005](https://radxa.com/products/accessories/fpc-cable-ac005/) with contacts on the same side. The display also requires a separate 5 V power lead.

## Hardware Connection

Shut down the board and disconnect its power supply before connecting the FPC cable and display power lead.

1. Flip open the latch on the MIPI DSI connector on the underside of the board. Insert the 39-pin end straight with the metal contacts facing the bottom contacts in the connector, then close the latch.
2. Grip both sides of the retaining clip on the display connector and slide it outward along the direction of cable insertion and removal. Insert the 15-pin end straight with the metal contacts facing away from the display, then slide the clip back into place.
3. Plug the small connector on the power lead into the `J1` power socket on the back of the display. On the board’s [40-pin GPIO header](../hardware-use/pin-gpio), connect the red wire to physical pin **2 (5 V)** and the black wire to physical pin **6 (GND)**.
4. Check the FPC cable and power lead against the diagram below. Verify the 5 V and GND connections before powering on the board.

![MIPI DSI and 5 V wiring between the Cubie A7Z and Raspberry Pi 7-inch Touch Display 2](/img/cubie/a7z/a7z-raspberry-pi-touch-display-2-wiring.webp)

## Enable the Display

Run the following command in a terminal on the Radxa system to open Rsetup.

```bash
rsetup
```

1. Select **Overlays** → **Manage overlays**.
2. Find **Enable Raspberry Pi 7-inch Display 2**, press `Space` to select it, and then press `Enter` to confirm and save.
3. Reboot the system and check that the display shows an image.
