> 译自 [docs/multi-gpu.md](../../docs/multi-gpu.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 在 llama.cpp 中使用多 GPU

本指南讲解如何在多块 GPU 上运行 [llama.cpp](https://github.com/ggml-org/llama.cpp)。内容包括：切分模式、控制它们的命令行参数、你需要了解的限制，以及可直接使用的 `llama-cli` 与 `llama-server` 配方。

这里列出的 CLI 参数对这两个工具都适用——事实上对大多数 llama.cpp 二进制都一样。

---

## 什么时候需要多 GPU

满足以下任一条件时，就该考虑多 GPU：

- **模型装不进单块 GPU 的显存。** 把权重分散到两块或更多 GPU 上，整个模型就能留在加速器上。否则模型的一部分将不得不在相对更慢的系统内存里运行。
- **你想要更高的吞吐量。** 把计算分摊到多块 GPU 上，每块 GPU 要做的活就少了。视切分模式以及 GPU 互连速度与单块 GPU 速度的对比而定，这可能带来更好的 prefill 和/或 token 生成性能。

---

## 切分模式

用 `--split-mode` / `-sm` 设置。

| 模式 | 作用 | 何时使用 |
|---|---|---|
| `none` | 只使用单块 GPU。用 `--main-gpu` 挑选是哪一块。 | 尽管可见多块 GPU，你明确只想把模型限定在一块 GPU 上。 |
| `layer`（**默认**） | 流水线并行。每块 GPU 持有连续的一段层。第 *l* 层的 KV 缓存位于拥有第 *l* 层的那块 GPU 上。 | 默认且兼容性最好的多 GPU 选择。当你需要比单块 GPU 更多的内存、且优先要快的 prefill 时。能容忍 GPU 之间较慢的互连速度。 |
| `row` | **已弃用。** 旧的按行切分张量并行路径，性能相对较差。只在 GPU 间切分稠密权重。凡是能用 `tensor` 的场合，它都应全面更优，`tensor` 已取代它。 | 新部署中避免使用。 |
| `tensor` | **实验性。** 张量并行，通过"元设备"（meta device）抽象把权重*和* KV 一起切分到参与的各块 GPU 上。 | 当你需要比单块 GPU 更多的内存、且优先要快的 token 生成时。对大型稠密模型、且 GPU 互连速度快时，prefill 速度接近流水线并行。请当作实验特性对待，因为代码不如流水线并行成熟。使用 CUDA 后端的多块 NVIDIA GPU 上性能应该不错，其他情形不保证。 |

> 流水线并行（`layer`）与张量并行（`tensor`）：流水线并行让不同的层在不同 GPU 上运行，token 沿流水线顺序处理。这最大限度地减少了 GPU 间的数据传输，但需要许多 token 才能良好地扩展。张量并行把每一层切分到各块 GPU 上，每层要做多次跨 GPU 归约。这使任何工作负载都能并行化，但受 GPU 互连速度的瓶颈影响大得多。流水线并行最大化批量吞吐量；张量并行最小化延迟。

---

## 命令行参数参考

| 短参数 | 长参数 | 取值 | 默认 | 说明 |
|---|---|---|---|---|
| `-sm` | `--split-mode` | `none` \| `layer` \| `tensor` | `layer` | 见上文的模式。 |
| `-ts` | `--tensor-split` | 逗号分隔的比例，例如 `3,1` | 取决于模式 | 模型各部分分到每块 GPU 多少。若省略，`layer`/`row` 按内存比例自动切分，而 `tensor` 均匀切分张量段。在两块 GPU 上用 `3,1` 时，GPU 0 得 75%，GPU 1 得 25%。数值的顺序遵循 `--device` 中的顺序。 |
| `-mg` | `--main-gpu` | 整数设备索引 | `0` | `--split-mode none` 时使用的单块 GPU。 |
| `-ngl` | `--n-gpu-layers` / `--gpu-layers` | 整数 \| `auto` \| `all` | `auto` | 保留在显存中的最大层数。用 `999` 或 `all` 把尽可能多的一切都推到 GPU 上。 |
| `-dev` | `--device` | 逗号分隔的设备名，或 `none` | auto | 限定 llama.cpp 可以使用哪些设备。设备名见 `--list-devices`。 |
| | `--list-devices` | - | - | 打印可用设备及其内存。先运行它，了解要传给 `--device` 的名字。 |
| `-fa` | `--flash-attn` | `on` \| `off` \| `auto` | `auto` | 使用 `--split-mode tensor` 和/或量化 V 缓存时必需。对大多数模型与后端的组合都受支持（因而默认启用）。 |
| `-ctk` | `--cache-type-k` | `f32` \| `f16` \| `bf16` \| `q8_0` \| `q4_0` \| ... | `f16` | K 的 KV 缓存类型。 |
| `-ctv` | `--cache-type-v` | 同 `-ctk` | `f16` | V 的 KV 缓存类型。 |
| `-fit` | `--fit` | `on` \| `off` | `on` | 按设备内存自动适配未设置的参数。**与 `tensor` 一起使用不受支持。你可能需要手动设置 `--ctx-size` 才能放下模型。** |

与任何 CUDA 程序一样，可以用环境变量 `CUDA_VISIBLE_DEVICES` 控制 CUDA 后端使用哪些 GPU：一旦设置它，llama.cpp 就只能看到指定的 GPU。用 `--device` 从 llama.cpp 可见的 GPU 中选择，这对任何后端都有效。

---

## 配方

### 1. 默认——在所有可见 GPU 上流水线并行

```bash
llama-cli -m model.gguf
llama-server -m model.gguf
```

最省事的配置。KV 缓存随各层一起分散到各块 GPU 上。`--fit`（默认开启）会自动算好各项尺寸。

### 2. 自定义切分比例的流水线并行

```bash
llama-cli -m model.gguf -ts 3,1
```

各 GPU 内存不同时很有用：GPU 0（3 份）与 GPU 1（1 份）。比例会归一化，所以 `-ts 3,1` 与例如 `-ts 75,25` 相同。

### 3. 单 GPU 模式，挑选特定 GPU

```bash
llama-cli --list-devices
llama-cli -m model.gguf -dev CUDA1
```

只用 `--list-devices` 列出为 `CUDA1` 的那个设备。

### 4. 张量并行（实验性）

```bash
llama-cli -m model.gguf -sm tensor -ctk f16 -ctv f16
```

- `--flash-attn off` 或（`--flash-attn auto` 在不支持时解析为 `off`）都会硬报错。
- KV 缓存类型必须是非量化的：`f32`、`f16` 或 `bf16`。量化 KV 缓存的支持尚未实现，尝试使用会报错。
- 在你的工具链里把这个配置标记为实验性：部署前先验证输出质量。
- `--split-mode tensor` 并非对所有架构都实现了。以下架构会失败并报错 *"LLAMA_SPLIT_MODE_TENSOR not implemented for architecture '...'"*：

  - **MoE / 混合：** Grok、MPT、OLMoE、DeepSeek2、GLM-DSA、Nemotron-H、Nemotron-H-MoE、Granite-Hybrid、LFM2-MoE、Minimax-M2、Mistral4、Kimi-Linear、Jamba、Falcon-H1
  - **状态空间 / RWKV 风格：** Mamba、Mamba2（以及上面的混合 Mamba-attention 模型）
  - **其他：** PLAMO2、MiniCPM3、Gemma-3n、OLMo2、BitNet、T5

### 5. 使用 NCCL

NCCL 没有运行时参数——它在构建时选择（`-DGGML_CUDA_NCCL=ON`，这是默认值）。注意 NCCL **不会**随 CUDA 自动分发，你可能需要手动安装——拿不准时查看 CMake 日志，看它能否找到这个包。llama.cpp 用 NCCL 支持编译后，会在 `tensor` 模式的跨 GPU 归约中自动使用它。多 GPU 构建上如果缺 NCCL，你会看到这条一次性警告，且性能会偏低：

```
NVIDIA Collective Communications Library (NCCL) is unavailable, multi GPU performance will be suboptimal
```

使用 "ROCm" 后端时（它是经 HIP 为 AMD 转译的 ggml CUDA 代码），可以用 `-DGGML_HIP_RCCL=ON` 编译来使用 AMD 对应的 RCCL。注意 RCCL 默认是*禁用*的，因为（与 NCCL 不同）测试中它并非普遍有益。

### 6. CUDA 对等访问（`GGML_CUDA_P2P`）

CUDA 对等访问（P2P）让 GPU 之间直接传输数据，而不必经过系统内存，通常能改善多 GPU 性能。它在运行时是**选择性开启**的——把环境变量 `GGML_CUDA_P2P` 设为任意值即可启用：

```bash
GGML_CUDA_P2P=1 llama-cli -m model.gguf -sm tensor
```

P2P 需要驱动支持（通常局限于工作站/数据中心级 GPU），并且**在某些主板或 BIOS 配置上可能导致崩溃或输出损坏**（例如启用 IOMMU 时）。如果开启后出现不稳定，请取消设置这个变量。

---

## 故障排除

| 症状 | 解决方法 |
|---|---|
| 启动报错 *"SPLIT_MODE_TENSOR requires flash_attn to be enabled"* | 加上 `-fa on`，或去掉 `-fa off`。 |
| 启动报错 *"simultaneous use of SPLIT_MODE_TENSOR and KV cache quantization not implemented"* | 在 `--split-mode tensor` 下使用 `-ctk f16 -ctv f16`（或 `bf16`/`f32`）。 |
| 启动报错 *"LLAMA_SPLIT_MODE_TENSOR not implemented for architecture 'X'"* | 该架构不在 TENSOR 的允许列表里。改用 `--split-mode layer`。 |
| 警告 *"NCCL is unavailable, multi GPU performance will be suboptimal"* | llama.cpp 构建时没有带 NCCL。要么接受较低的性能，要么安装 NCCL 后重新构建。 |
| `--split-mode tensor` 下启动或 prefill 时 CUDA OOM | 此模式下自动适配被禁用，需要你自己降低内存压力。按干扰从小到大排序：调低 `--ctx-size`（`-c`）（KV 缓存大致与 `n_ctx` 成正比）；对 `llama-server`，调低 `--parallel`（`-np`）（每个并发序列都会分配一份槽位 KV 缓存）；万不得已再调低 `--n-gpu-layers`（`-ngl`）（剩余的层会在 CPU 上跑，推理会慢得多）。 |
| 多 GPU 性能反而不如单 GPU | 性能受 GPU 互连速度瓶颈限制。对 `--split-mode tensor`，确认 NCCL 正在被使用。试试 `--split-mode layer`（通信比 `tensor` 少）。通过更多 PCIe 通道或例如 NVLink（如果可用）提高 GPU 互连速度。 |
| GPU 完全没被使用 | `--n-gpu-layers` 是 `0` 或太低——试试显式设置 `-ngl all`。或者你不小心用环境变量（如 `CUDA_VISIBLE_DEVICES=-1`）把 GPU 藏起来了。或者你的构建不包含相应后端的支持。 |
| 设置 `GGML_CUDA_P2P=1` 后崩溃或输出损坏 | 某些主板和 BIOS 设置（例如启用 IOMMU 时）不能可靠地支持 CUDA 对等访问。取消设置 `GGML_CUDA_P2P`。 |