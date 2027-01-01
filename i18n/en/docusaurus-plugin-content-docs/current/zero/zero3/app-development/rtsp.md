---
sidebar_position: 5

doc_kind: wrapper
source_of_truth: common
imports_resolve_to:
  - i18n/en/docusaurus-plugin-content-docs/current/common/dev/_rtsp.mdx
---

import Rtsp from '../../../common/dev/\_rtsp.mdx';

# RTSP Streaming

:::warning ZERO 3W encoding resolution limit
The Radxa ZERO 3W H.264/H.265 hardware encoder supports up to 1080p@60fps. When streaming from a camera on ZERO 3W, adjust the `-s` option to match the camera mode and do not set an encoded output above `1920x1080`; the `3840x2160` example is not applicable to ZERO 3W hardware encoding.
:::

<Rtsp />
