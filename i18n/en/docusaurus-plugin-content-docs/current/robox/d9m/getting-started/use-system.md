---
sidebar_position: 4
---

import UART_DEBUG from '../../../common/radxa-os/system-config/\_uart_debug.mdx';

# Use the System

After flashing, close the flashing tool and disconnect the dual USB-A cable. Connect the USB-to-TTL serial cable to the AP or SEC debug UART, then power the board through the XT60 connector.

RoboX D9M supports multiple operating systems. The AP and SEC UARTs connect to different system environments:

| Debug UART | System       | Username | Password   |
| :--------- | :----------- | :------- | :--------- |
| AP         | Ubuntu 26.04 | `root`   | `12345678` |
| SEC        | Buildroot    | `root`   | None       |

## Serial Login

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
