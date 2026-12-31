---
sidebar_position: 3
---

# Install the System

## Download Files

Download the `global.pac.xz` system image and the `sddownload` flashing tool from the [Downloads](../download.md) page.

Extract `global.pac.xz` to get `global.pac`. Choose the `sddownload` executable for the operating system and processor architecture of the host computer. Save it alongside `global.pac` without renaming it.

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

Flashing is complete when the terminal shows:

```text
PAC consumed and available CRCs verified: ./global.pac
Download successfully
```
