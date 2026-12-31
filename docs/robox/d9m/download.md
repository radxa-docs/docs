---
sidebar_position: 150
---

# 资源汇总下载

## 系统镜像

- [RoboX D9M 系统镜像（global.pac.xz）](https://dl.radxa.com/robox/d9m/images/global.pac.xz)

:::tip 下载后解压

系统镜像为 `.pac.xz` 压缩文件。下载完成后，请先解压得到 `global.pac` 文件，再使用 `sddownload` 进行系统烧录。

macOS 或 Linux 系统可以使用以下命令解压：

```bash
xz -d global.pac.xz
```

:::

## 烧录工具

- [sddownload 烧录工具](https://github.com/radxa/sddownload/releases)

## 编译系统

- [RoboX D9M 系统编译脚本（build.sh）](https://dl.radxa.com/robox/d9m/images/build.sh)

系统编译方法请参考[系统编译](./low-level-dev/compile-system.md)教程。
