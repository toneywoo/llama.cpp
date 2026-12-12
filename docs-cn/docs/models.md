> 译自 [docs/models.md](../../docs/models.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 获取与量化模型

[Hugging Face](https://huggingface.co) 平台托管着成千上万个兼容 `llama.cpp` 的模型：

- [趋势榜](https://huggingface.co/models?library=gguf&sort=trending)

你可以用这个 CLI 参数使用 [Hugging Face](https://huggingface.co/) 上任何兼容 `llama.cpp` 的模型：`-hf <user>/<model>[:quant]`。例如：

```sh
llama cli -hf ggml-org/gemma-3-1b-it-GGUF
```

把 `MODEL_ENDPOINT` 环境变量指向一个兼容 Hugging Face API 的端点，同样的 CLI 调用就能从其他站点下载。
`llama.cpp` 也能运行你已经下载到本地文件系统的模型。

下载模型之后，用 CLI 工具在本地运行它——见下文。

`llama.cpp` 要求模型以 [GGUF](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md) 文件格式存储。其他数据格式的模型可以用本仓库的 `convert_*.py` Python 脚本转换成 GGUF。
想更多了解模型量化，[读这份文档](../../tools/quantize/README.md)

Hugging Face 平台提供了多种在线工具，用于转换、量化与托管 `llama.cpp` 模型：

- 用 [GGUF-my-repo space](https://huggingface.co/spaces/ggml-org/gguf-my-repo) 转换成 GGUF 格式并把模型权重量化到更小体积
- 用 [GGUF-my-LoRA space](https://huggingface.co/spaces/ggml-org/gguf-my-lora) 把 LoRA 适配器转换成 GGUF 格式（更多信息：https://github.com/ggml-org/llama.cpp/discussions/10123）
- 用 [GGUF-editor space](https://huggingface.co/spaces/CISCai/gguf-editor) 在浏览器里编辑 GGUF 元数据（更多信息：https://github.com/ggml-org/llama.cpp/discussions/9268）
- 用 [Inference Endpoints](https://ui.endpoints.huggingface.co/) 直接在云端托管 `llama.cpp`（更多信息：https://github.com/ggml-org/llama.cpp/discussions/9669）

## 单独导出逐层嵌入

对带逐层嵌入（PLE）表的模型，从同一个 checkpoint 导出主干与表：

```sh
python3 convert_hf_to_gguf.py /path/to/model --no-ple --outfile model-no-ple.gguf
python3 convert_hf_to_gguf.py /path/to/model --ple-only --outfile model-ple.gguf
llama-cli -m model-no-ple.gguf --shard model-ple.gguf
```

`--no-ple` 只排除 `per_layer_token_embd.weight`，保留 PLE 元数据与投影权重。`--ple-only` 只导出那张表、不带分词器。每种导出都支持 `--outtype`，所以表与主干可以用不同的精度。默认输出名分别以 `no-ple-` 与 `ple-` 开头。

这些模式互斥，且要求模型带 PLE 表，比如 Qwen3.8 Flash Next 或 Gemma 4。它们不能与词表、多模态投影、仅 MTP 或仅 DSpark 导出组合。`--no-ple` 可以与 `--no-mtp` 组合。

`--ple` 是 `--shard` 的别名。额外的分片可以用逗号分隔或用重复的选项提供，例如 `-m backbone.gguf --shard /fast/ple.gguf,/other/token-embd.gguf`。路径可以在不同的驱动器上。张量名在所有文件之间必须唯一，下面的 PLE 情形除外。

带编号的主干会被自动发现并照常检查；显式提供的、不在这个编号集合里的路径作为额外分片追加。它们的分片编号被无视，加载器使用实际合并后的张量数。已在发现集合里的路径只加载一次。如果主文件名不符合编号命名方案，显式的主干列表仍须匹配它声明的分片数与顺序。

如果一个额外分片只装 `per_layer_token_embd.weight`，它替换模型的 PLE 表。如果模型已经带了那张表，额外分片覆盖它。只装那个张量的主干分片被跳过，且它可以在磁盘上缺席。这让一个 PLE 文件能跨量化版本与发行版共享，例如 `-m model-Q4_K_M-00001-of-00003.gguf --shard /fast/ple-Q8_0.gguf`。