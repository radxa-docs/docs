---
sidebar_position: 4
description: "Customise your system with the rsdk tool"

doc_kind: wrapper
source_of_truth: common
imports_resolve_to:
  - i18n/en/docusaurus-plugin-content-docs/current/common/dev/_rsdk.mdx
---

import RSDK from '../../../common/dev/\_rsdk.mdx'

# Build RadxaOS

:::tip ROCK 5B+ build target
The example below is for ROCK 5B. To build a Debian 12 KDE image for ROCK 5B+, select the product `rock-5b-plus` (not `rock-5b` or `rock-5b-6_1`), the suite `bookworm`, and the edition `kde` in the wizard. Alternatively, run the following in the RSDK development environment:

```bash
rsdk build rock-5b-plus bookworm kde
```

If you do not need a custom build, download the official ROCK 5B+ Debian image from the [downloads page](../download).
:::

<RSDK />
