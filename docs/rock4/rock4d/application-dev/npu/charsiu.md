---
sidebar_position: 26

doc_kind: page
source_of_truth: local
title: "charsiu：在主线内核上用 NPU 运行开源大模型运行时"
description: "使用 charsiu 在 ROCK 4D 上，通过主线 rocket 驱动在 RK3576 NPU 上运行 GGUF 大模型，不依赖厂商运行时：本地对话、看图问答，以及 OpenAI 兼容 API。"
locale: zh
board: rock4d
task_type: getting-started
last_verified: 2026-12-02
---

# charsiu：在主线内核上用 NPU 运行开源大模型运行时

[charsiu](https://github.com/gahingwoo/charsiu) 让 **ROCK 4D（RK3576）** 用 NPU 当本地
聊天助手。装一个包、下一个模型，就能用：

- 终端里对话（`charsiu`），或者一次问一个问题；
- 看图问答（`charsiu --image photo.jpg "..."`）；
- 11434 端口上的 OpenAI 和 Anthropic 兼容 API，Open WebUI 这类工具可以直接把板子当
  模型服务器用。

它跑在 Armbian edge 内核的主线 Linux `rocket` 驱动（`/dev/accel/accel0`）上。执行路径里
没有任何厂商库：不用 `rknpu` 驱动，也不用 `librkllmrt`。它直接加载普通的 **GGUF**
文件（llama.cpp 的格式），不需要转换模型。支持 llama、qwen2、qwen3、gemma3、gemma4、
phi3 和 smollm3 模型，也能做语音转写（whisper.cpp 的模型文件）。

:::note
charsiu 是独立的第三方开源项目，不属于 Radxa 官方支持范围。问题与反馈请到其
[仓库](https://github.com/gahingwoo/charsiu)。
:::

## 快速开始

在运行 Armbian edge 内核的 ROCK 4D 上：

```bash
curl -fLO https://github.com/gahingwoo/charsiu/releases/download/v0.4.1/charsiu_0.4.1_arm64.deb
sudo apt install ./charsiu_0.4.1_arm64.deb
charsiu pull qwen3-0.6b-q8
charsiu
```

下面逐步说明。

## 性能

模型 Qwen3-0.6B，使用本页的 Q8_0 文件，在**另一块 RK3576 板子**（立创泰山派 3M）上测得，
CPU 调速器为 `performance`。作为对比，llama.cpp 跑在同一块板子的四个 Cortex-A72 上。
ROCK 4D 是同一颗芯片，跑同样的内核驱动，所以结果应该相近；不同板子之间主要差在散热。

| 运行时                          | 生成速度        | 读提示                   |
| ------------------------------- | --------------- | ------------------------ |
| charsiu，使用 NPU               | 26.0-26.5 tok/s | 127 个 token，557-573 ms |
| llama.cpp Q4_0，4 个 Cortex-A72 | 19.5 tok/s      | 128 个 token，1.53 s     |
| llama.cpp Q8_0，4 个 Cortex-A72 | 10.4 tok/s      | 128 个 token，1.95 s     |

NPU 上主要用 int4 权重，和同一个文件在 CPU 上运行相比会损失一些质量。困惑度数据，以及一次
较早的和 Rockchip rkllm 的对比，见 charsiu 的 README。

## 前提条件

- 一块 **ROCK 4D**，运行 **Armbian**，使用 **edge** 内核。这个内核带有 `rocket` 的
  RK3576 NPU 支持。用下面的命令确认：

  ```bash
  ls /dev/accel/
  ```

  应该能看到 `accel0`。
- 可用网络，用来下载安装包和模型。

## 步骤

### 1. 安装

安装发布版的软件包：

```bash
curl -fLO https://github.com/gahingwoo/charsiu/releases/download/v0.4.1/charsiu_0.4.1_arm64.deb
sudo apt install ./charsiu_0.4.1_arm64.deb
```

装好之后通过 apt 更新。Armbian 软件源里也有 charsiu（`sudo apt install charsiu`），
但那里的版本可能比最新发布版旧。

如果内核还不能驱动 NPU，改用安装脚本。它会编译 charsiu、检查内核，在内核不支持 NPU
时提供 Armbian 的 edge 内核。加 `--dry-run` 时只打印要做的事，不做任何改动：

```bash
curl -fsSL https://raw.githubusercontent.com/gahingwoo/charsiu/stable/scripts/charsiu-install.sh | sh
```

### 2. 检查板子

```bash
charsiu doctor
```

### 3. 下载模型

`charsiu pull` 不带参数会列出测试过的模型供选择。也可以直接指定：

```bash
charsiu pull qwen3-0.6b-q8
```

### 4. 对话

```bash
charsiu                          # 进入对话
charsiu "what is a bandgap"      # 只问一次
charsiu --image photo.jpg "图里有什么"
```

### 5. OpenAI 兼容 API

```bash
charsiu serve
```

默认监听 11434 端口，并打印访问地址。客户端可以用 `/v1/chat/completions`（OpenAI）
或 `/v1/messages`（Anthropic），Open WebUI 这类工具可以直接接上。

## 故障排查

- `charsiu doctor` 会列出缺了什么。提 issue 时请附上它的完整输出。
- 没有 `/dev/accel/accel0`：内核不支持 RK3576 NPU，请换用 Armbian 的 edge 内核。
- `CHARSIU_NPU=0 charsiu ...` 只用 CPU 运行。如果 CPU 的回答正确而 NPU 不正确，问题
  出在 NPU 这一侧。

## 参考

- charsiu 仓库：[gahingwoo/charsiu](https://github.com/gahingwoo/charsiu)
- Rockchip NPU 的内核与 Mesa 工作：
  [gahingwoo/linux-rockchip-npu](https://github.com/gahingwoo/linux-rockchip-npu)
