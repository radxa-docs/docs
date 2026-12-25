---
sidebar_position: 1
---

# Product Introduction

## Key features

Radxa ROCK 5C is a compact single-board computer (SBC) that offers a range of cutting-edge features, characteristics, and expansion options. It is the ideal choice for makers, IoT enthusiasts, hobbyists, gamers, PC users, and anyone in need of a high-spec platform with excellent performance and reliability. Radxa ROCK 5C comes in two versions: a standard version based on RK3588S2 and a Lite version based on RK3582. The standard version and Lite version share most of the features, the only difference lies in the SoC (System-on-Chip). In the following documentation, unless otherwise specified, 'ROCK 5C' refers to both the ROCK 5C standard version and 5C Lite version.

ROCK 5C can be used as:

- Personal desktop computer
- Personal private server
- Android video and audio player
- Robot controller
- Blockchain node

More usage scenarios are waiting for you to discover!

### Abundant interfaces

ROCK 5C provides rich interfaces, including multiple USB, HDMI and other interfaces, which are convenient for connecting external devices and expanding functions. See [Parameter Configuration](#Parameter-Configuration) for details.

### Accessory eco-rich

ROCK 5C supports multiple cameras and displays.

### Extensive Operating System Support

A wide range of operating systems are supported, including Radxa's official Debian and Android distributions, as well as a number of third-party operating systems for a variety of application scenarios.

### Powerful Multimedia Processing

The CPU adopts quad-core A76 + quad-core A55 octa-core architecture with a 2.4GHz main frequency, providing powerful computing and multi-tasking capabilities, while the GPU part integrates ARM G610MP4, which supports various graphics interfaces such as OpenGL ES1.1/2.0/3.2, OpenCL 2.2, and Vulkan 1.2, and provides a highly efficient and smooth graphics experience. graphics experience.

### Development Potential

As a powerful development platform, ROCK 5C has great potential for AI, edge computing, embedded systems and other fields.

### Open source support

ROCK 5C provides complete hardware design schematics and software source code, a feature that allows most DIY design enthusiasts and developers to make personalised modifications and functional extensions, and attracts a large number of open source enthusiasts to be active in the community, which is conducive to the promotion of knowledge-sharing and technological innovation.

## Motherboard Preview

<Tabs queryString="Soc">
    <TabItem value="RK3588S2">
        <img src="/img/rock5c/rock-5c-rk3588s2-real.webp" alt="rock 5c rk3588s2" width="700" />
    </TabItem>
    <TabItem value="RK3582">
        <img src="/img/rock5c/rock-5c-rk3582-real.webp" alt="rock 5c rk3582" width="700" />
    </TabItem>
</Tabs>

## Parameter-Configuration

<table>
    <tr>
        <td align="center">Model</td>
        <td align="center">ROCK 5C</td>
        <td align="center">ROCK 5C Lite</td>
    </tr>
    <tr>
        <td align="center">SoC</td>
        <td align="center">Rockchip RK3588S2</td>
        <td align="center">Rockchip RK3582</td>
    </tr>
    <tr>
        <td align="center">CPU</td>
        <td align="center">Quad-core Cortex-A76 with up to 2.4 GHz<br/>Quad-core Cortex-A55 at up to 1.8GHz</td>
        <td align="center">Dual-core Cortex-A76 with up to 2.4 GHz<br/>Quad-core Cortex-A55 at up to 1.8GHz</td>
    </tr>
    <tr>
        <td align="center">GPU</td>
        <td align="center"> Arm Mali‑G610MC4 </td>
        <td align="center"> N/A </td>
    </tr>
    <tr>
        <td align="center">RAM</td>
        <td align="center">2/4/8/16/32GB 64 Bits LPDDR4x</td>
        <td align="center">1/2/4/8/16GB 64 Bits LPDDR4x</td>
    </tr>
    <tr>
        <td align="center">Storage</td>
        <td align="center" colspan="2"> 1x eMMC Connector <br/> 1x microSD Card <br/> No SPI Flash </td>
    </tr>
    <tr>
        <td align="center">Video Output</td>
        <td align="center" colspan="2">1x HDMI 2.1 supporting up to 8K<br/>1x MIPI DSI supporting up 2K</td>
    </tr>
    <tr>
        <td align="center">Multimedia</td>
        <td align="center">H.265 and VP9 decoder by 8K@60fps<br/>H.264 decoder by 8K@30fps<br/>AV1 decoder by 4K@60fps<br/>H.264 and H.265 encoder by 8K@30fps</td>
        <td align="center">H.264 and H.265 encoder by 4K@60fps</td>
    </tr>
    <tr>
        <td align="center">Ethernet</td>
        <td align="center" colspan="2">Gigabit Ethernet with Power over Ethernet (PoE) support<br/>PoE requires additional optional HAT</td>
    </tr>
    <tr>
        <td align="center">Wireless</td>
        <td align="center" colspan="2">1x WiFi 6 and BT 5.4 with External Antenna Connector</td>
    </tr>
    <tr>
        <td align="center">USB</td>
        <td align="center" colspan="2">2x USB 2 port<br/>1x USB 3 HOST port, 1x USB3 OTG port</td>
    </tr>
    <tr>
        <td align="center">Camera</td>
        <td align="center" colspan="2">One MIPI CSI connector: one 4-lane link or two 2-lane links</td>
    </tr>
    <tr>
        <td align="center">Others</td>
        <td align="center" colspan="2">40 Pin Header</td>
    </tr>
        <tr>
        <td align="center">Power</td>
        <td align="center" colspan="2">Supports 5V</td>
    </tr>
        <tr>
        <td align="center">Size</td>
        <td align="center" colspan="2">86 x 56 mm</td>
    </tr>
</table>

For two cameras, both links share the board's MIPI CSI connector and require a breakout adapter or cable that matches its pinout. A 4-lane and a 2-lane camera cannot be connected at the same time. Before selecting a dual-camera setup, verify that both cameras and their drivers can capture simultaneously on your target system image.
