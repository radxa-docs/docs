---
sidebar_position: 26

doc_kind: page
source_of_truth: local
title: "charsiu: an open LLM runtime on the NPU (mainline kernel)"
description: "Use charsiu on the ROCK 4D to run GGUF language models on the RK3576 NPU through the mainline rocket driver, with no vendor runtime: local chat, image questions, and an OpenAI-compatible API."
locale: en
board: rock4d
task_type: getting-started
last_verified: 2026-12-02
---

# charsiu: an open LLM runtime on the NPU (mainline kernel)

[charsiu](https://github.com/gahingwoo/charsiu) turns the **ROCK 4D (RK3576)**
into a local chat assistant on its NPU. Install one package, pull a model, and
you have:

- a chat in the terminal (`charsiu`), or one question at a time;
- questions about a picture (`charsiu --image photo.jpg "..."`);
- an OpenAI and Anthropic compatible API on port 11434, so Open WebUI and
  similar tools can use the board as their model server.

It runs on the mainline Linux `rocket` driver (`/dev/accel/accel0`) of
Armbian's edge kernel. No vendor library is in the execution path: there is no
`rknpu` driver and no `librkllmrt`. It loads ordinary **GGUF** files (the
llama.cpp format), so there is no model conversion step. It loads llama,
qwen2, qwen3, gemma3, gemma4, phi3 and smollm3 models, and also transcribes
speech (whisper.cpp files).

:::note
charsiu is an independent third-party open-source project, not part of official
Radxa support. Report issues on its
[repository](https://github.com/gahingwoo/charsiu).
:::

## Quick start

On a ROCK 4D running Armbian with the edge kernel:

```bash
curl -fLO https://github.com/gahingwoo/charsiu/releases/download/v0.4.0/charsiu_0.4.0_arm64.deb
sudo apt install ./charsiu_0.4.0_arm64.deb
charsiu pull qwen3-0.6b-q4
charsiu
```

The sections below explain each step.

## Performance

charsiu against the vendor's rkllm 1.3.1 running on Rockchip's own kernel at
its highest NPU clock, Qwen3-0.6B, the same token ids on both sides. These
numbers were measured on **another RK3576 board** (ArmSoM CM5-IO). The ROCK 4D
has the same SoC and runs the same kernel driver with the same 594 MHz NPU
clock, so results should be close; the main difference between boards is
cooling.

| Metric                                | charsiu, 594 MHz | vendor, 950 MHz  |
| ------------------------------------- | ---------------- | ---------------- |
| Time to first token, 128-token prompt | 443 ms           | 502 ms           |
| Decode, speculation off               | 27.0-28.0 tok/s  | 23.2-23.75 tok/s |
| Peak memory                           | 0.73 GB          | 1.12 GB          |

The NPU computes int4 weights, which costs some quality compared with the same
model at four bits on the CPU. The charsiu README gives the perplexity figures.

## Prerequisites

- A **ROCK 4D** running **Armbian** with the **edge** kernel. That kernel
  carries RK3576 NPU support for `rocket`. Check it with:

  ```bash
  ls /dev/accel/
  ```

  It should list `accel0`.
- A network connection to download the package and a model.

## Steps

### 1. Install

Install the release package:

```bash
curl -fLO https://github.com/gahingwoo/charsiu/releases/download/v0.4.0/charsiu_0.4.0_arm64.deb
sudo apt install ./charsiu_0.4.0_arm64.deb
```

The package updates through apt once installed. charsiu is also in the Armbian
repository (`sudo apt install charsiu`), but that copy can lag behind the
newest release.

If the kernel cannot drive the NPU, use the installer script instead. It builds
charsiu, checks the kernel, and on a kernel without NPU support offers Armbian's
edge kernel. With `--dry-run` it only prints what it would do:

```bash
curl -fsSL https://raw.githubusercontent.com/gahingwoo/charsiu/stable/scripts/charsiu-install.sh | sh
```

### 2. Check the board

```bash
charsiu doctor
```

### 3. Get a model

`charsiu pull` with no argument shows a menu of tested models. To fetch one
directly:

```bash
charsiu pull qwen3-0.6b-q4
```

### 4. Chat

```bash
charsiu                          # a conversation
charsiu "what is a bandgap"      # ask once
charsiu --image photo.jpg "what is in this picture"
```

### 5. OpenAI-compatible API

```bash
charsiu serve
```

It listens on port 11434 and prints its address. Clients can use
`/v1/chat/completions` (OpenAI) or `/v1/messages` (Anthropic), so Open WebUI and
similar tools can connect to it.

## Troubleshooting

- `charsiu doctor` reports what is missing. Include its output when you open an
  issue.
- No `/dev/accel/accel0`: the kernel has no RK3576 NPU support. Use the Armbian
  edge kernel.
- `CHARSIU_NPU=0 charsiu ...` runs on the CPU only. If the CPU gives the right
  answer and the NPU does not, the problem is on the NPU side.

## References

- charsiu repository: [gahingwoo/charsiu](https://github.com/gahingwoo/charsiu)
- Kernel and Mesa work for the Rockchip NPUs:
  [gahingwoo/linux-rockchip-npu](https://github.com/gahingwoo/linux-rockchip-npu)
