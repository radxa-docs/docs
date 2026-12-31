---
sidebar_position: 1
---

# 系统编译

RoboX D9M 的系统编译适用于 Ubuntu 编译环境。请先准备 Ubuntu 主机，并确保网络连接正常。

## 获取并运行编译脚本

请从[资源汇总下载](../download.md#编译系统)页面下载 [build.sh](https://dl.radxa.com/robox/d9m/images/build.sh)，保存到 Ubuntu 主机后执行：

```bash
chmod +x build.sh
./build.sh
```

脚本会安装编译依赖、同步 RoboX D9M 相关源码，并编译 `d9390` 目标系统。

核心编译命令如下：

```bash
./build_sdk.sh config d9390 radxa_robox_d9m parallel ubuntu linux6.12
./build_sdk.sh
```

编译完成后，请在输出目录中找到 `global.pac`，并将它复制到用于烧录的电脑。也可以直接下载[预编译系统镜像（global.pac.xz）](https://dl.radxa.com/robox/d9m/images/global.pac.xz)。

烧录工具可从 [sddownload Releases](https://github.com/radxa/sddownload/releases) 下载。

:::warning
`build.sh` 会通过 `apt` 安装大量依赖，并创建 `radxa_robox_d9m` 源码目录。建议在全新的 Ubuntu 编译环境中运行。
:::
