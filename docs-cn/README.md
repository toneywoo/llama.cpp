> 译自 [README.md](../README.md)｜基线 commit `aa23e88`（2026-12-24 随上游 master 重译）｜2026-12-13 译｜[索引与约定](INDEX.md)

# llama.cpp

![llama.cpp](https://raw.githubusercontent.com/ggml-org/llama-brand/refs/heads/master/logo/svg/cover/llama-cpp/cover-llama-cpp-dark.svg)

<div align="center">

<b>用 C/C++ 做 LLM 推理</b>

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Release](https://img.shields.io/github/v/release/ggml-org/llama.cpp?color=brightgreen)](https://github.com/ggml-org/llama.cpp/releases?q=tag:v1)
[![Nightly](https://img.shields.io/github/v/release/ggml-org/llama.cpp?label=nightly&filter=b*&color=orange)](https://github.com/ggml-org/llama.cpp/releases?q=b)
[![Server](https://img.shields.io/github/actions/workflow/status/ggml-org/llama.cpp/server.yml?label=Server)](https://github.com/ggml-org/llama.cpp/actions/workflows/server.yml)
[![Docker](https://img.shields.io/github/actions/workflow/status/ggml-org/llama.cpp/docker.yml?label=Docker)](https://github.com/ggml-org/llama.cpp/actions/workflows/docker.yml)
[![Winget](https://img.shields.io/github/actions/workflow/status/ggml-org/llama.cpp/winget.yml?label=Winget)](https://github.com/ggml-org/llama.cpp/actions/workflows/winget.yml)

[v1.0.0](https://huggingface.co/blog/ggml-org/llama-cpp-v1) / [ggml](https://github.com/ggml-org/ggml) / [ops](https://github.com/ggml-org/llama.cpp/blob/master/docs/ops.md) / [maintainer PRs](https://github.com/ggml-org/llama.cpp/pulls?q=is%3Apr%20is%3Aopen%20draft%3AFalse%20(author%3Asanmai%20OR%20author%3Argerganov%20OR%20author%3AKitaitiMakoto%20OR%20author%3Adanbev%20OR%20author%3Aaldehir%20OR%20author%3Amax-krasnyansky%20OR%20author%3ACISC%20OR%20author%3Aggerganov%20OR%20author%3Aam17an%20OR%20author%3Ajhen0409%20OR%20author%3Abartowski1182%20OR%20author%3Anikwen%20OR%20author%3Ahipudding%20OR%20author%3Aravi9%20OR%20author%3AServeurpersoCom%20OR%20author%3Athelittlefireman%20OR%20author%3Apwilkin%20OR%20author%3Areeselevine%20OR%20author%3Angxson%20OR%20author%3Ajeffbolznv%20OR%20author%3Amarty1885%20OR%20author%3A0cc4m%20OR%20author%3ATitaniumtown%20OR%20author%3Aangt%20OR%20author%3AIMbackK%20OR%20author%3Aarthw%20OR%20author%3AJohannesGaessler%20OR%20author%3AORippler%20OR%20author%3Aruixiang63%20OR%20author%3Axctan%20OR%20author%3AmasterFoad%20OR%20author%3Aallozaur%20OR%20author%3AAndreas-Krebbel%20OR%20author%3Ayomaytk%20OR%20author%3Aaendk%20OR%20author%3Awine99%20OR%20author%3Agaugarg-nv%20OR%20author%3Ataronaeo%20OR%20author%3Aforforever73%20OR%20author%3Achaxu01%20OR%20author%3Alhez%20OR%20author%3AAlekseiNikiforovIBM%20OR%20author%3Anetrunnereve%20OR%20author%3Afairydreaming%20OR%20author%3Aynankani%20OR%20author%3Aanujj%20OR%20author%3AAaronStGeorge%20OR%20author%3Aanavp-nvidia%20OR%20author%3AGeramy%20OR%20author%3Atboinovski1%20OR%20author%3Awanghqc)%20sort%3Aupdated-desc) / [dev stats](https://github.com/ggml-org/llama.cpp-dev) / [lib llama API](https://github.com/ggml-org/llama.cpp/issues/9289) / [llama-server REST API](https://github.com/ggml-org/llama.cpp/issues/9291)

</div>

## 简介

`llama.cpp` 的主要目标，是在广泛的硬件上——本地与云端——以最小的设置和最先进的性能运行 LLM（与 MLLM）推理。

`llama.cpp` 项目构建在 [ggml](https://github.com/ggml-org/ggml) 库之上。

## 快速开始

把 `llama.cpp` 装到你机器上的几种途径：

```bash
# curl
curl -LsSf https://llama.app/install.sh | sh

# powershell
irm https://llama.app/install.ps1 | iex
```

- 访问 https://llama.app 并按说明操作
- 用 Docker 运行——见我们的 [Docker 文档](docs/docker.md)
- 从 [releases 页](https://github.com/ggml-org/llama.cpp/releases)下载预构建的二进制
- 克隆本仓库从源码构建——看我们的[构建指南](docs/build.md)

装好之后：

```sh
# 直接从 Hugging Face 下载并运行一个模型
llama cli -hf ggml-org/Qwen3.5-0.8B-GGUF

# 启动 OpenAI 兼容的 API 服务器
llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF
```

<table align="center">
    <tr>
        <td align="center" width=50%">
            <img width="1310" height="888" alt="VLM session with `llama cli`" src="https://github.com/user-attachments/assets/88726b48-1713-48aa-a525-95a02e78afc4" />
            <i><b>llama cli</b> 的 VLM 会话</i>
        </td>
        <td align="center">
            <img width="1392" height="958" alt="Llama Chat, the built-in chat app, against `llama serve` running Qwen 3.6" src="https://github.com/user-attachments/assets/b402f972-2e32-4def-8771-8d849f08cf2e" />
            <i>对着 <b>llama serve</b> 的内置聊天应用 Llama Chat</i>
        </td>
    </tr>
<table>

## 文档

#### 工具

- [cli](../tools/cli/README.md)
- [completion](../tools/completion/README.md)
- [server](../tools/server/README.md)
- [文本转语音（TTS）模型](../docs/multimodal/tts.md)
- [GBNF 语法](../grammars/README.md)

#### 开发

- [如何构建](docs/build.md)
- [在 Docker 上运行](docs/docker.md)
- [在 Android 上构建](docs/android.md)
- [多 GPU 使用](docs/multi-gpu.md)
- [性能故障排查](../docs/development/token_generation_performance_tips.md)
- [GGML 技巧与诀窍](https://github.com/ggml-org/llama.cpp/wiki/GGML-Tips-&-Tricks)
- [XCFramework](../docs/xcframework.md)
- [Completions](docs/completions.md)
- [模型](docs/models.md)
- [发布流程](../docs/release.md)

## 贡献

- 贡献者可以开 PR
- 协作者将基于贡献被邀请
- 维护者可以推送到 `llama.cpp` 仓库的分支，并把 PR 合并进 `master` 分支
- 任何对管理 issue、PR 与项目的帮助都非常欢迎！
- 阅读 [CONTRIBUTING.md](../CONTRIBUTING.md) 了解更多信息

## 致谢

- [yhirose/cpp-httplib](https://github.com/yhirose/cpp-httplib) — 单头文件 HTTP 服务器与客户端，`llama-server`、`llama-cli` 与模型下载使用 — MIT 许可
- [google/wuffs](https://github.com/google/wuffs) — 单文件图像格式解码器，多模态子系统使用 — Apache 2.0 或 MIT 许可
- [nlohmann/json](https://github.com/nlohmann/json) — 单头文件 JSON 库，各工具/示例使用 — MIT 许可
- [mackron/miniaudio](https://github.com/mackron/miniaudio) — 单头文件音频格式解码器，多模态子系统使用 — 公有领域或 MIT-0
- [sheredom/subprocess.h](https://github.com/sheredom/subprocess.h) — 面向 C 与 C++ 的单头文件进程启动方案，`llama-server`、`llama service` 与多模态子系统使用 — 公有领域
- [Cyan4973/xxHash](https://github.com/Cyan4973/xxHash) — 快速非加密哈希算法，`llama-gguf-hash` 使用 — BSD 2-Clause 许可
- [clibs/sha1](https://github.com/clibs/sha1) — C 语言 SHA-1 实现，`llama-gguf-hash` 使用 — 公有领域
- [jb55/sha256.c](https://github.com/jb55/sha256.c) — SHA-256 实现，`llama-server`、多模态子系统与 `llama-gguf-hash` 使用 — 公有领域
- [jb55/rotate-bits.h](https://github.com/jb55/rotate-bits.h) — 单头文件位旋转辅助函数，`sha256.c` 使用 — MIT 许可
- [google/shaderc](https://github.com/google/shaderc) — 着色器编译库，Vulkan 后端使用 — Apache 2.0 许可