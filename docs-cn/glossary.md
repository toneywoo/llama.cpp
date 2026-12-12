# 术语对照表

全书统一。左列原文不译或保留英文之处，右列为译本采用的中文。

## 产品与专有名词（不译）

| 原文 | 说明 |
| --- | --- |
| llama.cpp | 本项目名；永不译 |
| llama-server、llama-cli、llama-quantize 等 | 各工具二进制名，保留英文 |
| `llama cli`、`llama serve` | 统一入口子命令，保留英文原样 |
| ggml、GGML | 底层张量库与其格式名 |
| GGUF、GBNF、LoRA、MTP、DSpark | 格式/规范/技术缩写 |
| CUDA、Vulkan、Metal、SYCL、OpenVINO、CANN、ZenDNN、AOCL、BLIS、zDNN、ET、OpenCL | 后端名 |
| Hugging Face、Docker、conda、Homebrew、MacPorts、Nix、Winget、Pixi | 产品名 |
| CMake、Ninja、Rust、cargo | 构建工具名 |
| NVIDIA、AMD、Intel、Apple、Qualcomm | 厂商名 |

## 概念术语

| 原文 | 译文 | 备注 |
| --- | --- | --- |
| inference | 推理 | |
| LLM / MLLM | LLM / MLLM | 缩写保留 |
| backend | 后端 | CUDA backend = CUDA 后端 |
| frontend | 前端 | |
| model / GGUF model | 模型 / GGUF 模型 | |
| quantization / quant | 量化 / 量化 | `Q4_K_M` 等格式名保留 |
| expert / MoE experts | 专家 / MoE 专家 | MoE 缩写保留 |
| host memory | 主存 | 与 device memory 相对 |
| device memory / VRAM | 设备内存 / VRAM | |
| pinned memory | 锁页内存 | `-lm mlock`、`-lm dio` 等 flag 保留 |
| pageable | 可换页的 | |
| offload | offload / 卸载到 | 配置语境保留 `--n-gpu-layers`、`-ngl` |
| KV cache | KV 缓存 | |
| context / context window | 上下文 / 上下文窗口 | |
| prompt processing | 提示词处理 | 与 decode 相对 |
| decode / generation | 解码 / 生成 | |
| batch / ubatch | 批 / 微批 | `--batch-size`、`--ubatch-size` 保留 |
| speculative decoding | 投机解码 | draft model = 草稿模型 |
| router mode | 路由模式 | llama-server 多模型模式 |
| preset | preset | INI 预设，配置概念保留英文 |
| shard | 分片 | `--shard`、`-00001-of-00003` 保留 |
| embedding / PLE table | 嵌入 / PLE 表 | per-layer embedding = 逐层嵌入 |
| grammar / constrained decoding | 语法 / 受限解码 | GBNF 保留；structured outputs = 结构化输出 |
| tokenizer | 分词器 | |
| multimodal | 多模态 | |
| mmproj | mmproj | 多模态投影文件，保留 |
| graph | 图 | CUDA graph = CUDA 图 |
| upload | 上传 | 主存→设备内存方向 |
| round trip | 往返 | |
| page cache | 页缓存 | |
| direct I/O | 直接 I/O | `O_DIRECT` 保留 |
| mmap | mmap | 保留英文 |
| cgroup limit | cgroup 限额 | |
| t/s（tokens per second） | t/s | 单位保留，可注"每秒 token 数" |
| build / release build | 构建 / 发行构建 | |

## 句式惯例

- "You can ..." → "可以……"；"must" → "必须"；"never" → "绝不/从不"；"should" → "应该"。
- 警告块 `> [!TIP]` / `> [!NOTE]` / `> [!WARNING]` / `> [!IMPORTANT]` 语法原样保留，正文译出。
- 日志原文、错误消息字符串保留英文，可附中文说明。
- 表格表头译出，单元格内的 flag、命令、值、格式名保留英文。
- flag 与配置键第一次出现可加中文解释，之后保留英文原样。