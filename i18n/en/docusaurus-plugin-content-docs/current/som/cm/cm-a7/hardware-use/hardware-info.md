---
sidebar_position: 1
doc_kind: page
---

# Hardware Information

## SoC Block Diagram

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/a733-block-diagram.webp" alt="Allwinner A733 SoC block diagram" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## System Block Diagram

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-block-diagram.webp" alt="Radxa CM-A7 system block diagram" style={{width: '100%', maxWidth: '1200px'}} />
</div>

## Interfaces

<Tabs queryString="product-interface">

<TabItem value="module" label="Core Module">

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-interface.webp" alt="Radxa CM-A7 front and rear component and interface labels" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| No. | Name                                   | No. | Name                       | No. | Name                       |
| --- | -------------------------------------- | --- | -------------------------- | --- | -------------------------- |
| 1   | LPDDR5 Memory                          | 4   | Audio Codec                | 7   | Gigabit Ethernet PHY       |
| 2   | Allwinner A733 SoC                     | 5   | Antenna Connector          | 8   | 3 × 100-Pin B2B Connectors |
| 3   | Onboard Wi-Fi 6 / Bluetooth 5.4 module | 6   | SPI NOR Flash (Not fitted) | 9   | Optional onboard eMMC 5.1  |

</TabItem>

<TabItem value="dev-kit" label="Development Kit">

The development kit consists of the Radxa CM-A7 and the Raspberry Pi CM5 IO Board.

:::note Note

Refer to the interface diagram for available functions. Some functions may be unavailable due to software or hardware limitations.

:::

<div style={{textAlign: 'center'}}>
  <img src="/en/img/cm-a7/cm-a7-dev-kit-interface.webp" alt="Radxa CM-A7 development kit with numbered interface labels" style={{width: '100%', maxWidth: '1200px'}} />
</div>

| No. | Name               | No. | Name             | No. | Name                                            |
| --- | ------------------ | --- | ---------------- | --- | ----------------------------------------------- |
| 1   | 4-lane MIPI DSI    | 6   | HDMI 0           | 11  | Fan Connector                                   |
| 2   | Power Button       | 7   | Not supported    | 12  | microSD Card Slot                               |
| 3   | 4-lane MIPI CSI    | 8   | PoE Connector    | 13  | M.2 M Key Slot                                  |
| 4   | 40-Pin GPIO Header | 9   | Gigabit Ethernet | 14  | 5 V USB-C Power Input                           |
| 5   | RTC Battery Holder | 10  | Radxa CM-A7      | 15  | Top: USB 2.0 Type-A<br />Bottom: USB-A (5 Gbps) |

</TabItem>

</Tabs>
