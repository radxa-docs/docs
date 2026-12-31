---
sidebar_position: 3
---

# Install the System

## Download Files

Download the `global.pac.xz` system image and the `sddownload` flashing tool from the [Downloads](../download.md) page.

Extract both files. The system image becomes `global.pac`, and the flashing tool becomes the `sddownload` executable.

:::tip

Place `global.pac` and `sddownload` in the same directory before flashing. If they are in different directories, provide their full paths in the flashing command.

:::

## Hardware Connection

1. Connect the board to the computer with a dual USB-A cable.
2. Press and hold the EDL button on the back of the board before applying power.
3. Connect the power adapter to the XT60 connector.
4. Release the EDL button.

<div style={{ textAlign: "center" }}>
  <img src="/robox/d9m/install-connection.webp" style={{ width: "100%", maxWidth: "1200px" }} />
</div>

The board enters system flashing mode after these steps.

## Flash the System

Open a terminal in the directory containing `global.pac` and `sddownload`:

```bash
./sddownload --emmc1 ./global.pac
```

If `sddownload` is in your `PATH`, run:

```bash
sddownload --emmc1 ./global.pac
```

Flashing is complete when the terminal shows:

```text
PAC consumed and available CRCs verified: ./global.pac
Download successfully
```

:::warning Data safety
Flashing overwrites the existing eMMC data. Do not disconnect the USB cable or power during flashing.
:::
