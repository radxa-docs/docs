---
sidebar_position: 1
---

# Build the System

We recommend using Ubuntu 24.04 on the host to build the RoboX D9M system. Make sure the host has a working network connection.

## Run the Build Script

Download [build.sh](https://dl.radxa.com/robox/d9m/images/build.sh) from the [Downloads](../download.md) page, save it on the Ubuntu host, and run:

```bash
chmod +x build.sh
./build.sh
```

The script installs dependencies, synchronizes the RoboX D9M source repositories, and builds the `radxa_robox_d9m` target system.

The core build commands are:

```bash
./build_sdk.sh config d9390 radxa_robox_d9m parallel ubuntu linux6.12
./build_sdk.sh
```

After the build completes, copy `out/images_radxa_robox_d9m/images/global.pac` to the computer used for flashing. You can also download the [prebuilt system image (global.pac.xz)](https://dl.radxa.com/robox/d9m/images/global.pac.xz).

:::warning
`build.sh` installs many packages through `apt` and creates the `radxa_robox_d9m` source directory. Running it in a fresh Ubuntu build environment is recommended.
:::
