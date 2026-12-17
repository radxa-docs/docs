---
sidebar_position: 4
description: "使用 rsdk 工具定制您的系统"

doc_kind: wrapper
source_of_truth: common
imports_resolve_to:
  - docs/common/dev/_rsdk.mdx
---

import RSDK from '../../../common/dev/\_rsdk.mdx'

# 编译 RadxaOS

:::tip ROCK 5B+ 构建目标
下方示例以 ROCK 5B 为例。为 ROCK 5B+ 构建 Debian 12 KDE 镜像时，在向导中选择产品 `rock-5b-plus`（不要选择 `rock-5b` 或 `rock-5b-6_1`）、发行版 `bookworm` 和版本 `kde`。也可以在 RSDK 开发环境中运行：

```bash
rsdk build rock-5b-plus bookworm kde
```

无需自行构建时，可从[资源下载汇总](../download)下载 ROCK 5B+ 的官方 Debian 镜像。
:::

<RSDK />
