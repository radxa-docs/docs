---
sidebar_position: 3
doc_kind: page
---

# Raspberry Pi 7-inch Touch Display (First Generation)

Connect the original 7-inch Raspberry Pi Touch Display to the MIPI DSI connector on the Cubie A7Z.

:::note
This guide applies to the Cubie A7Z V2.00, which has a MIPI DSI connector. See [Hardware Interfaces](../hardware-use/hardware-info) to identify the board revision and connector.
:::

## Interface Specifications

| Port               | Connector type                                     | Lock and contact type     |
| ------------------ | -------------------------------------------------- | ------------------------- |
| Display MIPI DSI   | 15-pin, 1.0 mm pitch, horizontal SMD FPC connector | Sliding retaining clip    |
| Cubie A7Z MIPI DSI | 39-pin, 0.3 mm pitch, horizontal SMD FPC connector | Flip-lock, bottom contact |

Use a 39-pin (0.3 mm pitch) to 15-pin (1.0 mm pitch) FPC cable with contacts on the same side. [Radxa FPC Cable AC005](https://radxa.com/products/accessories/fpc-cable-ac005/)

## Hardware Connection

Shut down the board and disconnect its power supply before making any connections.

1. Flip open the latch on the MIPI DSI connector on the underside of the board. Insert the 39-pin end straight with the metal contacts facing the bottom contacts in the connector, then close the latch.
2. Slide the retaining clip outward from both sides of the `RPI-DISPLAY` connector on the back of the display. Insert the 15-pin end straight with its metal contacts facing away from the display, then slide the clip back into place.
3. Connect `5V`, `GND`, and `INT` on the back of the display to the board’s [40-pin GPIO header](../hardware-use/pin-gpio) as shown below.

   | Display pin | Physical pin on the board | Wire color in the diagram |
   | ----------- | ------------------------- | ------------------------- |
   | `5V`        | Pin 4 (5 V)               | Red                       |
   | `GND`       | Pin 6 (GND)               | Black                     |
   | `INT`       | Pin 11                    | Blue                      |

4. Check the FPC cable orientation and all three pin connections against the diagram before powering on the board.

![MIPI DSI, 5 V, GND, and INT wiring between the Cubie A7Z and the original Raspberry Pi 7-inch Touch Display](/img/cubie/a7z/a7z-raspberry-pi-touch-display-wiring.webp)

## Enable the Display

Run the following command in a terminal on the Radxa system to open Rsetup.

```bash
rsetup
```

1. Select **Overlays** → **Manage overlays**.
2. Find **Enable Raspberry Pi 7-inch Display**, press `Space` to select it, and then press `Enter` to confirm and save.
3. Reboot the system and check that the display and touch input work.
