---
sidebar_position: 5
doc_kind: page
description: Choose an FPC cable, connect the Radxa Motion Camera 2M, enable the AR0234 on Radxa OS, and use GStreamer to preview and capture images and video.
---

# Radxa Motion Camera 2M

## Overview

![Front and back of the Radxa Motion Camera 2M](/img/accessories/motion-camera-2m-overview.webp)

The Radxa Motion Camera 2M uses an onsemi AR0234 global shutter image sensor with approximately 2.3 million effective pixels. It supports a resolution of 1920 × 1200 and frame rates up to 120 fps.

The global shutter exposes all pixels simultaneously to reduce skew, stretching, and other distortions when capturing fast-moving objects. The 2.88 mm F2.2 wide-angle lens provides a 98° diagonal field of view. The camera connects to the board through a four-lane MIPI CSI interface.

### Applications

- **Robot vision**: Detect obstacles, recognize objects, and guide robot motion.
- **Industrial inspection**: Identify defects, measure dimensions, and assess quality on production lines.
- **Barcode scanning**: Read barcodes and QR codes in sorting systems, warehouses, and automated equipment.
- **Motion tracking**: Capture fast-moving objects for trajectory analysis and action recognition.
- **Interactive systems**: Detect people and recognize gestures for visual interfaces.
- **Traffic monitoring**: Detect vehicles, assess road conditions, and monitor traffic flow.
- **3D vision**: Capture images for depth perception and 3D scanning in multi-camera systems.

## Specifications

| Item              | Specification                                                             |
| ----------------- | ------------------------------------------------------------------------- |
| Product           | Radxa Motion Camera 2M                                                    |
| Image sensor      | onsemi AR0234                                                             |
| Effective pixels  | Approximately 2.3 MP                                                      |
| Resolution        | 1920 × 1200                                                               |
| Sensor format     | 1/2.6 inch                                                                |
| Pixel size        | 3.0 × 3.0 μm                                                              |
| Shutter type      | Global shutter                                                            |
| Frame rate        | Up to 120 fps                                                             |
| Focal length      | 2.88 mm                                                                   |
| Aperture          | F2.2                                                                      |
| Field of view     | 98° diagonal / 89° horizontal / 58° vertical                              |
| Lens construction | 5 elements (1 glass and 4 plastic)                                        |
| Camera interface  | 4-lane MIPI CSI (31 pins, 0.3 mm pitch)                                   |
| Compatible boards | ROCK 3A / 3B / 3C, ROCK 4D, ROCK 5A / 5B / 5B+ / 5C / 5T / 5 ITX / 5 ITX+ |

## Mechanical dimensions

![Top, side, and bottom views showing mounting holes and connector position](/img/accessories/motion-camera-2m-dimensions.webp)

## User guide

### Hardware connection

Shut down the board and disconnect power. The camera has a 31-pin connector with a 0.3 mm pitch. Choose the FPC cable that matches the MIPI CSI connector you plan to use on the board.

| Board                                         | FPC cable                                                                                                                                    |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| ROCK 3A / 3B / 3C                             | [AC008](https://radxa.com/products/accessories/fpc-adapter-cable-ac008/)                                                                     |
| ROCK 4D                                       | [AC008](https://radxa.com/products/accessories/fpc-adapter-cable-ac008/) or [AC006](https://radxa.com/products/accessories/fpc-cable-ac006/) |
| ROCK 5A / 5B / 5B+ / 5C / 5T / 5 ITX / 5 ITX+ | [AC006](https://radxa.com/products/accessories/fpc-cable-ac006/)                                                                             |

:::note Connection precautions

- Check the pin count and pitch at both ends. Use the matching diagram below to orient the contacts.
- Open the latches and fully insert the cable at both ends. Align the cable edges with the sockets and make sure no contacts remain exposed.
- Close both latches and check that the cable is secure and free of creases.

:::

<Tabs queryString="connector">

<TabItem value="31-pin" label="Board: 31 pins, 0.3 mm pitch">

Use the [AC006](https://radxa.com/products/accessories/fpc-cable-ac006/) FPC cable. Both ends have 31 pins at a 0.3 mm pitch. The contacts are on opposite sides of the cable.

![AC006 cable connecting the camera to a 31-pin MIPI CSI connector](/img/accessories/motion-camera-2m-ac006.webp)

</TabItem>

<TabItem value="15-pin" label="Board: 15 pins, 1.0 mm pitch">

Use the [AC008](https://radxa.com/products/accessories/fpc-adapter-cable-ac008/) FPC adapter cable. Connect the 31-pin end (0.3 mm pitch) to the camera and the 15-pin end (1.0 mm pitch) to the board. The contacts are on the same side of the cable.

![AC008 adapter cable connecting the camera to a 15-pin MIPI CSI connector](/img/accessories/motion-camera-2m-ac008.webp)

</TabItem>

</Tabs>

### Enable the camera

Power on the board and boot Radxa OS. Open a terminal and run the following command to start Rsetup:

```bash
rsetup
```

:::tip Rsetup keyboard controls

Use the arrow keys to move the highlight. Press `Enter` to confirm or `Esc` to cancel. In a checklist, press `Space` to toggle an option. `[*]` marks a selected option.

:::

1. Go to `Overlays` → `Manage overlays`.
2. Highlight `[ ] Enable Radxa Camera 2M AR0234 with RAW10 format`.
3. Press `Space` and verify that the entry reads `[*] Enable Radxa Camera 2M AR0234 with RAW10 format`.
4. Press `Enter` to save the settings, then reboot the board to apply them.

:::note

If the option is missing, go to `System` → `System Update` in Rsetup, update the system, and check the overlay list again.

:::

### Preview and capture

The GStreamer examples below use `/dev/video11`. Run `v4l2-ctl --list-devices` to list the devices on your board and replace `/dev/video11` with the camera node that provides NV12 output.

#### Live preview

```bash
gst-launch-1.0 v4l2src device=/dev/video11 io-mode=mmap ! video/x-raw,format=NV12,width=1920,height=1200 ! videorate ! video/x-raw,framerate=30/1 ! videoconvert ! autovideosink sync=false
```

#### Take a photo

The command writes each JPEG frame to `photo.jpg`, replacing the previous frame. The last image remains when the command finishes.

```bash
gst-launch-1.0 -e v4l2src device=/dev/video11 io-mode=mmap num-buffers=120 ! video/x-raw,format=NV12,width=1920,height=1200 ! videorate ! video/x-raw,framerate=5/1 ! jpegenc quality=95 ! multifilesink location=photo.jpg
```

#### Record video

This command requires the `mpph264enc` encoder. Press `Ctrl+C` to stop recording and save `video.mp4`.

```bash
gst-launch-1.0 -e v4l2src device=/dev/video11 io-mode=mmap ! video/x-raw,format=NV12,width=1920,height=1200 ! videorate ! video/x-raw,framerate=30/1 ! mpph264enc bps=10000000 gop=30 ! h264parse ! mp4mux ! filesink location=video.mp4
```

## Pinout

The table describes the 31-pin MIPI CSI connector on the camera. See the mechanical drawing for the positions of pins 1 and 31.

| Pin | Signal           | Function                          |
| --- | ---------------- | --------------------------------- |
| 1   | GND              | Ground                            |
| 2   | MIPI_D3N         | MIPI data lane 3, negative        |
| 3   | MIPI_D3P         | MIPI data lane 3, positive        |
| 4   | GND              | Ground                            |
| 5   | MIPI_D2N         | MIPI data lane 2, negative        |
| 6   | MIPI_D2P         | MIPI data lane 2, positive        |
| 7   | GND              | Ground                            |
| 8   | CLKBN (NC)       | Clock B, negative (not connected) |
| 9   | CLKBP (NC)       | Clock B, positive (not connected) |
| 10  | GND              | Ground                            |
| 11  | MIPI_D1N         | MIPI data lane 1, negative        |
| 12  | MIPI_D1P         | MIPI data lane 1, positive        |
| 13  | GND              | Ground                            |
| 14  | MIPI_D0N         | MIPI data lane 0, negative        |
| 15  | MIPI_D0P         | MIPI data lane 0, positive        |
| 16  | GND              | Ground                            |
| 17  | MIPI_CLKN        | MIPI clock, negative              |
| 18  | MIPI_CLKP        | MIPI clock, positive              |
| 19  | GND              | Ground                            |
| 20  | MCLK             | Master clock                      |
| 21  | GND              | Ground                            |
| 22  | MCLK1            | Clock 1                           |
| 23  | PDN (LDO Enable) | LDO enable                        |
| 24  | SCL              | I²C clock                         |
| 25  | SDA              | I²C data                          |
| 26  | PDN (NC)         | Not connected                     |
| 27  | RESET (XCLR)     | Reset                             |
| 28  | 3V3              | 3.3 V supply                      |
| 29  | 3V3              | 3.3 V supply                      |
| 30  | 5V (NC)          | Not connected                     |
| 31  | 5V (NC)          | Not connected                     |
