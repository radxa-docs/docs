---
sidebar_position: 4
doc_kind: page
---

# Use with Raspberry Pi 5

Use the Radxa 4K HDMI IN to MIPI CSI-2 Adapter with a Raspberry Pi 5 to capture HDMI video and audio.

- **Video** is captured through the Raspberry Pi 5’s 4-lane MIPI CSI-2 interface.
- **Audio** is captured through the Raspberry Pi 5’s I2S interface. Connect the I2S signals and enable the overlay’s `audio` option.

These steps are for 64-bit Raspberry Pi OS. Video capture on the Pi 5 was tested with a 6.18 kernel. The RK628 driver also works with PiKVM. See [Further reading](#further-reading) for the PiKVM installation guide and tested environments.

The adapter accepts HDMI input up to 4K at 30 fps. The Pi 5 uses a 4-lane CSI-2 interface and supports capture up to 3840 × 2160 at 30 fps. For the first test, set your HDMI source to 1920 × 1080 at 60 fps.

## Hardware connections

Shut down the Raspberry Pi and disconnect power before wiring. Prepare an HDMI cable, an AC021 FPC cable, and jumper wires for `INT`, `DET`, and optional I2S audio. The `INT`, `DET`, I2S, and `GND` connections use the same physical pins on the 40-pin header as on the Raspberry Pi 4B.

1. Connect the HDMI source output to the adapter's HDMI IN.
2. Plug the 22-pin end of the AC021 cable (0.5 mm pitch) into a CAM/DISP connector on the Raspberry Pi 5. Plug the 31-pin end (0.3 mm pitch) into the adapter's 4-lane CSI-2 connector. Align the exposed contacts at each end with the connector contacts, insert the cable fully, and close both latches. Select the overlay configuration for the CAM/DISP connector you use.
3. Connect `INT` and `DET` from the adapter's 7-pin header as shown below. The pin numbers are physical positions on the Raspberry Pi 5's 40-pin header.

| Adapter signal | Pi 5 physical pin | BCM GPIO |
| -------------- | ----------------- | -------- |
| `INT`          | 11                | GPIO17   |
| `DET`          | 22                | GPIO25   |

![Figure 1 — Raspberry Pi 5 HDMI, CSI-2, INT, and DET wiring](/img/accessories/display/hdmi-in-to-mipi-csi2/hdmi-in-to-mipi-csi2-raspberry-pi-5-video.webp)

To capture audio, also connect I2S and `GND` as shown below. Leave `I2S_MCLK` unconnected. You can use any ground pin on the Raspberry Pi for `GND`.

| Adapter signal           | Pi 5 physical pin | BCM GPIO         |
| ------------------------ | ----------------- | ---------------- |
| `I2S_D0` (data out)      | 38                | GPIO20 (PCM DIN) |
| `I2S_LRCK` (frame clock) | 35                | GPIO19           |
| `I2S_SCLK` (bit clock)   | 12                | GPIO18           |
| `GND`                    | 39 (example)      | —                |

![Figure 2 — Raspberry Pi 5 I2S and GND wiring](/img/accessories/display/hdmi-in-to-mipi-csi2/hdmi-in-to-mipi-csi2-raspberry-pi-5-audio.webp)

## Install the driver and enable the overlay

Installing from a `.deb` package is recommended. You can also download the source and run the installation script. Choose either method below, then configure the overlay and reboot.

### Install from a `.deb` package (recommended)

Download the `rk628-rpi-dkms` package and run the commands below from the download directory. Replace `PACKAGE.deb` with the downloaded filename. [Driver releases](https://github.com/NujoulDev/rk628-rpi-driver/releases)

```bash
sudo apt update
sudo apt install "linux-headers-$(uname -r)"
sudo apt install ./PACKAGE.deb
```

### Install from source

Install the build tools and kernel headers. Confirm that the last command finds the kernel build Makefile before continuing.

```bash
sudo apt update
sudo apt install git ca-certificates build-essential dkms device-tree-compiler \
  "linux-headers-$(uname -r)"
ls -l "/lib/modules/$(uname -r)/build/Makefile"
```

Clone the source and run the installer. For a reproducible installation, check out the desired release tag before running the script.

```bash
git clone https://github.com/NujoulDev/rk628-rpi-driver.git
cd rk628-rpi-driver
sudo ./scripts/install.sh
```

After installation, run `dkms status` and confirm the RK628 module is `installed` for the running kernel. Resolve any DKMS build errors before enabling the overlay.

### Configure the overlay and reboot

Back up `/boot/firmware/config.txt`, then open it with `sudoedit /boot/firmware/config.txt`. Set `camera_auto_detect` to `0`. In the final `[all]` section, add one `dtoverlay` line for the connector in use.

| Connector | Video only                 | Video and audio                  |
| --------- | -------------------------- | -------------------------------- |
| CAM/DISP0 | `dtoverlay=rk628-pi5`      | `dtoverlay=rk628-pi5,audio`      |
| CAM/DISP1 | `dtoverlay=rk628-pi5,cam1` | `dtoverlay=rk628-pi5,cam1,audio` |

Disable any other overlay that uses the same CSI connector or I2S pins, then run `sudo reboot`.

## Check devices and configure video capture

Install the configuration tools and check that the RK628 devices were created after reboot.

```bash
sudo apt update
sudo apt install v4l-utils
ls -l /dev/rk628-*
```

All three device aliases below should be present. This example shows only the link targets. The target device numbers may differ.

```text
/dev/rk628-media -> media0
/dev/rk628-subdev -> v4l-subdev0
/dev/rk628-video -> video0
```

| Device path         | Purpose                                                                                      |
| ------------------- | -------------------------------------------------------------------------------------------- |
| `/dev/rk628-video`  | Capture video                                                                                |
| `/dev/rk628-media`  | Inspect and configure the capture pipeline; also used by the automatic configuration service |
| `/dev/rk628-subdev` | Query HDMI input timings and RK628 audio status                                              |

Then check the driver log.

```bash
sudo dmesg | grep -i rk628
```

When the driver loads correctly, the log should contain messages similar to these:

```text
RK628 I2C driver version: 00.01.00
rk628 version is: RK628F/H (20230321)
rk628_csi_format_change: New format: 1920x1080p60.00 (2200x1125)
```

Once all three aliases are present and the log shows that RK628 was detected, choose either video configuration method below. If a device is missing or the log reports errors, check `dkms status`, `config.txt`, the overlay connector option, and the hardware connections.

### Configure manually

Turn on the HDMI source. Inspect the capture pipeline and query the HDMI input timings.

```bash
media-ctl -d /dev/rk628-media -p
v4l2-ctl -d /dev/rk628-subdev --query-dv-timings
```

Check that `--query-dv-timings` reports valid timings before configuring capture. The example uses a 1920 × 1080 progressive input. Set all dimensions to match the reported `Active width` and `Active height`. If your topology shows different pad numbers, use the reported numbers.

```bash
media-ctl -d /dev/rk628-media \
  -l '"csi2":4 -> "rp1-cfe-csi2_ch0":0 [1]'
media-ctl -d /dev/rk628-media \
  -V '"csi2":0 [fmt:UYVY8_1X16/1920x1080 field:none]'
media-ctl -d /dev/rk628-media \
  -V '"csi2":4 [fmt:UYVY8_1X16/1920x1080 field:none]'
v4l2-ctl -d /dev/rk628-video \
  --set-fmt-video=width=1920,height=1080,pixelformat=UYVY,field=none
v4l2-ctl -d /dev/rk628-video --get-fmt-video
```

After switching sources, changing the input resolution, or reconnecting HDMI, stop capture, query the timings again, and repeat the capture configuration.

### Configure automatically with `rk628-media-initd` (optional)

Follow the [media-initd installation guide](https://github.com/NujoulDev/rk628-media-initd#readme) to install the service. Each time the service starts, it waits for a stable HDMI signal and configures the capture device once. Look for `Ready:` in the current boot log before starting capture. After switching sources, changing the input resolution, or reconnecting HDMI, stop capture and restart the service.

```bash
systemctl status rk628-media-initd.service
sudo journalctl -u rk628-media-initd.service -b
# Restart after an HDMI input change, once capture has stopped.
sudo systemctl restart rk628-media-initd.service
```

## Capture HDMI video

Capture 300 frames to `/dev/null` and check the reported frame rate and dropped frames. The command should finish normally at a frame rate close to the HDMI input. If it hangs or reports a `VIDIOC_STREAMON` error, press `Ctrl+C`, check whether another process is using the capture device, and verify the input timings and capture format.

```bash
v4l2-ctl -d /dev/rk628-video \
  --stream-mmap=4 --stream-count=300 --stream-to=/dev/null
```

Run the preview from a terminal on the Pi 5 desktop. Both preview examples use 1920 × 1080 at 60 fps. Adjust `width`, `height`, and `framerate` to match the HDMI input timings.

```bash
sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good gstreamer1.0-gl

gst-launch-1.0 -e \
  v4l2src device=/dev/rk628-video io-mode=dmabuf do-timestamp=true ! \
  video/x-raw,format=UYVY,width=1920,height=1080,framerate=60/1 ! \
  queue max-size-buffers=2 max-size-bytes=0 max-size-time=0 leaky=downstream ! \
  glimagesink sync=true
```

If V4L2 capture works but the preview is blank or reports a negotiation error, check that you are running it from a local graphical session. Try removing `io-mode=dmabuf` and adding `videoconvert !` before `glimagesink`.

## Record HDMI audio

Confirm that the I2S and ground wires are connected, the overlay's `audio` option is enabled, and the source is playing sound over HDMI.

```bash
sudo apt install alsa-utils
arecord -l
v4l2-ctl -d /dev/rk628-subdev --get-ctrl=audio_sampling_rate,audio_present
```

`arecord -l` should list `RK628HDMI`. When `audio_present` is `1`, use the reported `audio_sampling_rate`. The example uses 48000 Hz. If the driver reports 44100 Hz, set `-r` in the recording command and `rate` in the audio and video preview example to `44100`.

```bash
arecord -D hw:CARD=RK628HDMI,DEV=0 \
  -t wav -f S32_LE -r 48000 -c 2 -d 10 rk628-audio.wav
aplay rk628-audio.wav
```

If the sound card appears but the recording is silent, check the HDMI source's audio output and sample rate. Then try recording again while video capture is running in another terminal. To choose a different playback device, use `aplay -l` to list the devices and select one with `aplay -D`.

## Play video and audio together

Stop the earlier capture and recording commands. On the Pi 5 desktop, select the audio output device. The example uses `pulsesink`, which requires a PulseAudio-compatible desktop service. If `gst-inspect-1.0 pulsesink` cannot find the plugin, install `gstreamer1.0-pulseaudio` and try again.

```bash
sudo apt install gstreamer1.0-alsa

gst-launch-1.0 -e \
  v4l2src device=/dev/rk628-video io-mode=dmabuf do-timestamp=true ! \
  video/x-raw,format=UYVY,width=1920,height=1080,framerate=60/1 ! \
  queue max-size-buffers=2 max-size-bytes=0 max-size-time=0 leaky=downstream ! \
  glimagesink sync=true \
  alsasrc device="hw:CARD=RK628HDMI,DEV=0" \
  buffer-time=40000 latency-time=5000 ! \
  audio/x-raw,format=S32LE,rate=48000,channels=2 ! \
  queue ! audioconvert ! audioresample ! \
  pulsesink buffer-time=40000 latency-time=5000 sync=true
```

## Upgrade and uninstall

- **Upgrade** by installing a newer `rk628-rpi-dkms` package with APT or running `sudo ./scripts/install.sh` from the desired source release. Check `dkms status`, reboot, and verify capture again. If you use `rk628-media-initd`, update it separately from its project releases.
- **Uninstall** the automatic configuration service first if installed (`sudo apt purge rk628-media-initd`). To remove a packaged driver, run `sudo apt purge rk628-rpi-dkms`. For a source installation, run `sudo ./scripts/uninstall.sh` from the corresponding source directory. Remove the `dtoverlay=rk628-pi5` line and its options from `/boot/firmware/config.txt`, restore `camera_auto_detect` and any overlays you disabled during setup, and reboot.

## Further reading

For PiKVM OS, the `pikvm-rk628` project provides a preconfigured Raspberry Pi 5 image and instructions for manual installation. [PiKVM OS installation guide](https://github.com/NujoulDev/pikvm-rk628)

- [RK628 driver and tested environments](https://github.com/NujoulDev/rk628-rpi-driver#tested-environments)
- [Adapter connectors and accessories](./README.md)
