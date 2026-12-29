> 译自 [docs/preset.md](../../docs/preset.md)｜基线 commit `756c589`（2026-12-30 随上游 master 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# llama.cpp INI 预设

## 简介

INI 预设特性由 [PR#17859](https://github.com/ggml-org/llama.cpp/pull/17859) 引入，允许用户为 llama.cpp 创建可复用、可分享的参数配置。

## 在服务器上与预设一起使用

在服务器上运行多个模型（路由模式）时，INI 预设文件可用来配置模型特定的参数。更多细节请看[服务器文档](../../tools/server/README.md)。

### 使用 Hugging Face 预设

> [!IMPORTANT]
>
> 请只使用你能信任的预设！未知的预设可能不安全

你可以把你的预设推到 Hugging Face Hub 与其他用户分享，方法是：
1. 在 Hugging Face 上创建一个空的模型仓库
2. 在仓库的根目录创建一个 `preset.ini` 文件

`preset.ini` 示例：

```ini
[*]
ctx-size             = 0
load-mode            = mmap
kv-unified           = 1
parallel             = 4
spec-default         = 1

[Qwen3.5-4B]
hf                   = unsloth/Qwen3.5-4B-GGUF:Q4_K_M
ctx-size             = 262144
batch-size           = 2048
ubatch-size          = 2048
top-p                = 1.0
top-k                = 0
min-p                = 0.01
temp                 = 1.0

[gpt-oss-120b-hf]
hf                   = ggml-org/gpt-oss-120b-GGUF
ctx-size             = 262144
batch-size           = 2048
ubatch-size          = 2048
top-p                = 1.0
top-k                = 0
min-p                = 0.01
temp                 = 1.0
chat-template-kwargs = {"reasoning_effort": "high"}
```

这个预设的加载方式与 `--models-preset` 选项类似。因此你也可以用 CLI 参数覆盖某些参数：

```sh
# 强制 temp = 0.1，覆盖预设的值
llama-cli -hf username/my-preset --temp 0.1
```

### 具名预设

如果你想为一个或多个 GGUF 模型定义多套预设配置，可以创建一个空白 HF 仓库，里面放一个引用实际模型的 `preset.ini`：

```ini
[*]
load-mode   = mmap

[gpt-oss-20b-hf]
hf          = ggml-org/gpt-oss-20b-GGUF
batch-size  = 2048
ubatch-size = 2048
top-p       = 1.0
top-k       = 0
min-p       = 0.01
temp        = 1.0
chat-template-kwargs = {"reasoning_effort": "high"}

[gpt-oss-120b-hf]
hf          = ggml-org/gpt-oss-120b-GGUF
batch-size  = 2048
ubatch-size = 2048
top-p       = 1.0
top-k       = 0
min-p       = 0.01
temp        = 1.0
chat-template-kwargs = {"reasoning_effort": "high"}
```

然后你可以经 `llama-cli` 或 `llama-server` 使用它，例如：

```sh
llama-server -hf user/repo:gpt-oss-120b-hf
```

请确保为每个子预设提供正确的 `hf-repo`。否则你可能遇到错误：`The specified tag is not a valid quantization scheme.`

## 系统级配置

系统级配置由 PR [#26118](https://github.com/ggml-org/llama.cpp/pull/26118) 加入，允许在多个工具与示例之间共享同一套选项。与上面的各节不同，它不限于服务器。

这些文件如果存在就在启动时加载。后面的文件覆盖前面的：
1. 系统级：`/etc/llama/config.ini`（Windows 上是 `%PROGRAMDATA%\llama\config.ini`）。旧的 `llama.cpp` 文件夹（`/etc/llama.cpp/config.ini` 或 `%PROGRAMDATA%\llama.cpp\config.ini`）仍会在它之前被读取。
2. 用户级：`$XDG_CONFIG_HOME/llama/config.ini`，默认是 `~/.config/llama/config.ini`（Windows 上是 `%APPDATA%\llama\config.ini`）

旧 `llama.cpp` 文件夹里的用户级 `config.ini` 会在工具第一次启动时被移到 `llama` 文件夹。

配置文件先被应用，然后它的选项被 ENV 变量、CLI 参数与模型预设（路由模式下）覆盖。

注意：
- 只用 `[*]` 与 default 节；写在任何节头之前的选项属于 "default"。具名节被无视<br/>工具特定的选项可以指定，但如果示例不支持它们，会被无视（并带一条警告）<br/>例如：你指定 `port = 1234`，只有 `llama-server` 会用它，其他示例会无视它
- 不建议在系统级配置 `model` 或 `hf-repo`，因为它可能引入冲突<br/>例如：配置文件里的一个 `hf-repo` 在你命令行传 `-m` 时仍然生效，于是你可能加载到与预期不同的模型