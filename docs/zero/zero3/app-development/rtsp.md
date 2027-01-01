---
sidebar_position: 5

doc_kind: wrapper
source_of_truth: common
imports_resolve_to:
  - docs/common/dev/_rtsp.mdx
---

import Rtsp from '../../../common/dev/\_rtsp.mdx';

# RTSP 推流

:::warning ZERO 3W 编码分辨率限制
Radxa ZERO 3W 的 H.264/H.265 硬件编码最高支持 1080p@60fps。使用 ZERO 3W 摄像头推流时，请根据摄像头当前模式调整命令中的 `-s` 参数，不要设置超过 `1920x1080` 的编码输出；示例中的 `3840x2160` 不适用于 ZERO 3W 的硬件编码。
:::

<Rtsp />
