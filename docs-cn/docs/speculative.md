> 译自 [docs/speculative.md](../../docs/speculative.md)｜基线 commit `12994e6f6`（2026-12-31 随上游 master 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 投机解码

llama.cpp 支持投机解码（speculative decoding），这项技术通过在主模型之前预测多个 token，可以显著加速 token 生成。

[投机解码](https://en.wikipedia.org/wiki/Transformer_(deep_learning)#Speculative_decoding)利用这样一个事实：一批计算 n 个 token（如提示词处理）比逐个顺序计算 n 个 token（如响应生成）更高效。通过快速生成草稿 token，再用目标模型在单个批次里验证它们，当草稿预测经常正确时，这种做法能带来可观的加速。

## 实现

`llama-server` 应用支持多种投机解码实现。带草稿模型的实现可以与不带草稿模型的实现混合使用。

### 草稿模型（`draft`）

一个小得多的模型（称为_草稿模型_）生成草稿。
草稿模型是投机解码中使用最多的方法。

### EAGLE-3（`draft-eagle3`）

EAGLE-3 使用一个读取目标模型隐藏状态来预测后续 token 的小草稿模型，因此比同等大小的独立草稿模型有更高的接受率。草稿是一个针对特定目标模型训练的单层 transformer；它共享目标模型的分词器，并且可以选择使用缩减的草稿词表和自己的 `lm_head`，通过一张 `d2t` 表映射回去。

用 `--target-model-dir` 转换 EAGLE-3 checkpoint，让它继承目标的 tokenizer 以及要读取的层索引。SpecForge 的 `LlamaForCausalLMEagle3` 与 vLLM/AngelSlim 的 `Eagle3LlamaForCausalLM` 两种 checkpoint 格式都受支持（例如 [`AngelSlim/Qwen3-4B_eagle3`](https://huggingface.co/AngelSlim/Qwen3-4B_eagle3) 对应 `Qwen/Qwen3-4B`）：

```bash
python convert_hf_to_gguf.py AngelSlim/Qwen3-4B_eagle3 \
    --target-model-dir Qwen/Qwen3-4B --outtype bf16 --outfile Qwen3-4B-eagle3.gguf

llama-server -m Qwen3-4B.gguf -md Qwen3-4B-eagle3.gguf --spec-type draft-eagle3
```

受支持的 EAGLE-3 草稿模型包括：

- [yuhuili/EAGLE3-LLaMA3.1-Instruct-8B](https://huggingface.co/yuhuili/EAGLE3-LLaMA3.1-Instruct-8B)
- [yuhuili/EAGLE3-LLaMA3.3-Instruct-70B](https://huggingface.co/yuhuili/EAGLE3-LLaMA3.3-Instruct-70B)
- [RedHatAI/gemma-4-31B-it-speculator.eagle3](https://huggingface.co/RedHatAI/gemma-4-31B-it-speculator.eagle3)
- [RedHatAI/gemma-4-26B-A4B-it-speculator.eagle3](https://huggingface.co/RedHatAI/gemma-4-26B-A4B-it-speculator.eagle3)
- [Tengyunw/qwen3_8b_eagle3](https://huggingface.co/Tengyunw/qwen3_8b_eagle3)
- [Tengyunw/qwen3_30b_moe_eagle3](https://huggingface.co/Tengyunw/qwen3_30b_moe_eagle3)
- [AngelSlim/Qwen3-1.7B_eagle3](https://huggingface.co/AngelSlim/Qwen3-1.7B_eagle3)
- [AngelSlim/Qwen3-4B_eagle3](https://huggingface.co/AngelSlim/Qwen3-4B_eagle3)
- [AngelSlim/Qwen3-8B_eagle3](https://huggingface.co/AngelSlim/Qwen3-8B_eagle3)
- [AngelSlim/Qwen3-14B_eagle3](https://huggingface.co/AngelSlim/Qwen3-14B_eagle3)
- [AngelSlim/Qwen3-32B_eagle3](https://huggingface.co/AngelSlim/Qwen3-32B_eagle3)
- [AngelSlim/Qwen3-a3B_eagle3](https://huggingface.co/AngelSlim/Qwen3-a3B_eagle3)
- [RedHatAI/gpt-oss-20b-speculator.eagle3](https://huggingface.co/RedHatAI/gpt-oss-20b-speculator.eagle3)
- [lmsys/EAGLE3-gpt-oss-120b-bf16](https://huggingface.co/lmsys/EAGLE3-gpt-oss-120b-bf16)
- [nvidia/gpt-oss-120b-Eagle3-long-context](https://huggingface.co/nvidia/gpt-oss-120b-Eagle3-long-context)

完整且最新的受支持模型列表见 #18039。

### HY4 Flash DFly2（`draft-dfly`）

把 [HY4 Flash 目标模型](https://huggingface.co/Serveurperso/Hy4-flash-GGUF)与 [AngelSlim DFly2 边车](https://huggingface.co/AngelSlim/Hy4-flash-GGUF/blob/c50d4dd30be42f2b91138e5731de0e2f32ad56b2/hy4-flash_dfly_Q8_0.gguf)（schema 1、`hy_v4_next_dfly`）配成一对。HY4.1 Flash 用 DFly2.1 草稿（schema 2）：它校正 logits 而非隐藏状态，并在锚点位置给出第一个提议。每个模型需要它自己的草稿。

草稿存放在目标模型的检查点里。用它导出：

```bash
python3 convert_hf_to_gguf.py --remote tencent/Hy4.1-flash --dfly --outtype q8_0
```

草稿读取目标的归一化隐藏状态、token 嵌入、输出头与选中的 MLA 缓存行。每条活动序列得到一个锚点与可配置数量的因果掩码槽。起草器把这些块批在一起、各用各的注意力掩码。目标模型验证提议，并按序列丢弃被拒绝的后缀。

```bash
llama-server -m models/Hy4-flash/Hy4-flash-220B-A12B-v1.0-Q3_K_L.gguf \
    -md models/Hy4-flash/hy4-flash_dfly_Q8_0.gguf \
    --spec-type draft-dfly --spec-draft-n-max 7 -np 4 -c 16384 -b 512 -ub 512 \
    -ngl 99 -ot per_layer_token_embd=CPU -fa on --jinja
```

例子把大的 Engram 表放在 CPU 上。按你的硬件调整放置。服务器从 `-md` 检测本地边车。HY4 Flash 在所有槽之间共享上下文预算。默认是五个提议。设 `--spec-draft-n-max` 改图宽度。一个位置留给锚点，所以八位置的 AngelSlim GGUF 至多支持七个提议。更大的请求被夹到边车的上限。用文本提示词与未量化的目标 KV 缓存。草稿用贪心提议。概率性起草、以及把本模式与其他 speculator 组合，都不支持。批量的目标模型评估可能改变接近边界的贪心决定。

### DFlash（`draft-dflash`）

DFlash 在单次前向传播中产出整块草稿 token（块扩散），并把目标模型的隐藏状态注入草稿模型的注意力，而不是一次只起草一个 token。这让草稿模型保持小体积，同时让起草过程对 GPU 友好。与 EAGLE-3（单层自回归草稿）不同，DFlash 草稿使用若干层 transformer，但每个起草步骤产出整块。

草稿是为特定目标训练的小型块扩散模型（例如 `z-lab/Qwen3-4B-DFlash` 对应 `Qwen/Qwen3-4B`）。用 `--target-model-dir` 转换它，让它继承目标的 tokenizer 与 token 嵌入：

```bash
python convert_hf_to_gguf.py z-lab/Qwen3-4B-DFlash \
    --target-model-dir Qwen/Qwen3-4B --outtype bf16 --outfile Qwen3-4B-DFlash.gguf

llama-server -m Qwen3-4B.gguf -md Qwen3-4B-DFlash.gguf \
    --spec-type draft-dflash --spec-draft-n-max 15 -fa on --jinja
```

`--spec-draft-n-max` 会被截断到草稿模型训练时的块大小。

DFlash2、DSpark 与 LiliCorr 草稿都是在块上带一个头的 DFlash 骨干，头从草稿模型中读取。
`draft-dflash` 用各自头的驱动器运行它们。
其他 spec 类型必须与草稿模型的头匹配：`draft-dspark` 需要 Markov 头，`draft-dflash2` 需要候选选择器，`draft-lilicorr` 需要候选打分器。不匹配时，投机解码不会初始化。
不指定 `--spec-type` 时，类型会从草稿模型中检测出来。

参见：

- #22105

### DFlash2（`draft-dflash2`）

[DFlash2](https://inco.ai/blog/dflash2/) 在 DFlash 各层上加了局部卷积，并在块上加了一个_候选选择器_。

DFlash2 草稿的转换方式与 DFlash 草稿相同，用 `--target-model-dir`：

```bash
python convert_hf_to_gguf.py <dflash2-draft-dir> \
    --target-model-dir <target-model-dir> --outtype bf16 --outfile DFlash2.gguf

llama-server -m target.gguf -md DFlash2.gguf \
    --spec-type draft-dflash2 --spec-draft-n-max 7 -fa on --jinja
```

`--spec-draft-p-min P` 在选择器概率首次低于 `P` 的那一步截断草稿。

配合 `--spec-draft-sampling probabilistic` 时，草稿按请求的温度采样路径，目标模型用拒绝采样来验证。

参见：

- #27816、#30663

### DSpark（`draft-dspark`）

[DSpark](https://arxiv.org/pdf/2607.05147) 在 DFlash 的基础上扩展了一个半自回归的 _Markov 头_：草稿仍然在每次前向传播中产出整块，但块中每个位置的 logits 会加上一个以前一个 token 为键的低秩项进行偏置，并在图内沿块链式传递。这让起草保持每块一次解码，同时挽回一部分纯块扩散丢失的从左到右信号。

草稿是为特定目标训练的小型 DeepSpec checkpoint（例如 [`deepseek-ai/dspark_qwen3_4b_block7`](https://huggingface.co/deepseek-ai/dspark_qwen3_4b_block7) 对应 `Qwen/Qwen3-4B`）。用 `--target-model-dir` 转换它，让它继承目标的 tokenizer 与 token 嵌入：

```bash
python convert_hf_to_gguf.py deepseek-ai/dspark_qwen3_4b_block7 \
    --target-model-dir Qwen/Qwen3-4B --outtype bf16 --outfile Qwen3-4B-DSpark.gguf

llama-server -m Qwen3-4B.gguf -md Qwen3-4B-DSpark.gguf \
    --spec-type draft-dspark --spec-draft-n-max 7 -fa on --jinja
```

`--spec-draft-n-max` 会被截断到草稿模型训练时的块大小。

`--spec-draft-p-min P` 在预测接受率（来自草稿的置信度头）首次低于 `P` 的位置截断每个起草块（默认 0 = 禁用）。
大于 0 的值要求草稿带置信度头。

Inkling 2 把它的 DSpark 起草器以 `mtp.safetensors` 的形式放在模型目录里。用 `--dspark` 从本地 checkpoint 导出它；转换器同时也会从那里读取目标的 lm head 与 embedding norm：

```bash
python convert_hf_to_gguf.py /path/to/Inkling-2-Mini --dspark --outtype bf16 --outfile Inkling-2-Mini-DSpark.gguf

llama-server -m Inkling-2-Mini.gguf -md Inkling-2-Mini-DSpark.gguf \
    --spec-type draft-dspark --spec-draft-n-max 3 -fa on --jinja
```

Inkling 2 起草器支持 `--spec-draft-sampling probabilistic`：
在正的请求温度下，每个抽出的 token 都以下一个为条件，目标模型用拒绝采样验证草稿。

目前只支持带 Qwen3 骨干的草稿；对其他骨干（如 Gemma4）的支持已在计划中。

以 [speculators](https://github.com/vllm-project/speculators) 格式导出的 DSpark 草稿（例如 [`RedHatAI/gemma-4-31B-it-speculator.dspark`](https://huggingface.co/RedHatAI/gemma-4-31B-it-speculator.dspark)）转换方式相同。

参见：

- #25173

### LiliCorr（`draft-lilicorr`）

[LiliCorr](https://arxiv.org/pdf/2608.20530) 在 DFlash 块上放了一个_候选打分器_：一个作用于每个块位置 top-k 候选的小型 transformer，以上一个位置的目标隐藏状态为条件，像 DFlash2 的选择器那样为穿过块的路径打分。

LiliCorr 草稿（`LiLiCorrDraftModel`）用 `--target-model-dir` 转换：

```bash
python convert_hf_to_gguf.py <lilicorr-draft-dir> \
    --target-model-dir <target-model-dir> --outtype bf16 --outfile LiliCorr.gguf

llama-server -m target.gguf -md LiliCorr.gguf --spec-type draft-lilicorr -fa on --jinja
```

`--spec-draft-p-min P` 在打分器概率首次低于 `P` 的那一步截断草稿。

参见：

- #30506

### n-gram 缓存（`ngram-cache`）

n-gram 是 n 个 token 组成的序列。n-gram 缓存实现维护关于短 n-gram 序列的统计信息。
草稿由这些统计信息导出的概率计算得出。也可以从文件加载外部统计信息以提高准确性。

参见：

- #5479、#6828、#6848

### n-gram 映射（`ngram-simple`、`ngram-map-*`）

这些实现在 token 历史中搜索模式，并把匹配的序列用作草稿候选。
它们不需要额外的模型，但依赖生成文本中已经出现过的模式。
一个例子是让 LLM 改写源代码时使用这种做法。

#### n-gram 映射（`ngram-simple`）

这个实现在历史中查找与当前 n-gram 匹配的最后一个 n-gram，并用匹配 n-gram 之后的 m 个 token 创建草稿。它是最简单的自投机方法，开销极小。

```
llama-server [...] --spec-type ngram-simple --spec-draft-n-max 64
```

#### n-gram 映射键（`ngram-map-k`）

这个实现在 token 历史中查找大小为 n 的当前 n-gram（称为_键_）。如果这个键 n-gram 之后多次跟着相同的 m 个 token（称为 _mgram_），它就用这 m 个 token 创建草稿。这种方法要求在生成草稿之前，出现次数达到一个最小值（参数 `--spec-ngram-map-k-min-hits`，默认为 1）。

每个用到的 n-gram 都会存储被接受的 token 数。

**示例：**

```
llama-server [...] --spec-type ngram-map-k --spec-draft-n-max 64
```

#### n-gram 键-4-值映射（`ngram-map-k4v`）

这个实验性实现在 token 历史中查找大小为 n 的当前 n-gram（称为_键_）。对每个键，最多追踪四个_值_（大小为 m 的 n-gram，称为 _mgram_）。一个内部统计量计数每个 mgram 在键 n-gram 之后出现的次数。如果某个 mgram 明显比其他更频繁，就用它作为草稿。

每个用到的 n-gram 都会存储被接受的 token 数。

**示例：** 当存在大量较长重复时建议使用的服务器选项。

```
llama-server [...] --spec-type ngram-map-k4v --spec-ngram-map-k4v-size-n 8 --spec-ngram-map-k4v-size-m 8 --spec-ngram-map-k4v-min-hits 2 --spec-draft-n-max 64
```

### n-gram Mod（`ngram-mod`）

为投机解码添加基础的 ngram 哈希器：

- 对每个 ngram，用 LCG 计算一个哈希
- 对每个计算出的哈希，存储下一个 token
- 投机过程中，迭代地计算最后 n 个 token 的滚动哈希，并从存储中挑选下一个 token

一些特性：

- 轻量（约 16 MB）
- 内存与复杂度恒定
- 可以生成可变长度的草稿（即 m 不固定）

目前，所有服务器槽位共享一个哈希池，因此不同的请求可以互相受益。

**用法示例：**

```
# 注意：
# - 不建议用小的 `n`
# - MoE 需要长草稿
# - 稠密模型：可以调低 `--spec-ngram-mod-n-min` 与 `--spec-ngram-mod-n-max`

llama-server ... --spec-type ngram-mod --spec-ngram-mod-n-match 24 --spec-ngram-mod-n-min 48 --spec-ngram-mod-n-max 64
```

应用场景：

- 对一段文本/代码进行迭代修改（例如在 [llama.vim](https://github.com/ggml-org/llama.vim) 中）
- 推理模型（当它们必须在最终答案中复述自己的思考过程时）
- 摘要

示例视频：

- 参见 #19164

### ngram-simple、ngram-map 与 ngram-mod 的区别

- ngram-simple 查找之前匹配的 n-gram，并插入其后的 m-gram。
- ngram-map-k 查找之前匹配的 n-gram 并插入其后的 m-gram，但使用当前上下文窗口内 n-gram 的内部哈希映射。
- ngram-mod 使用一个在所有服务器槽位间共享的哈希池。哈希池是从 n-gram 哈希到下一个 token 的映射（不像 ngram-map 那样映射到下一个 m-gram）。

## 命令行选项

如果草稿模型与无草稿解码组合使用，无草稿解码优先级更高。

### 后端采样

用 `--backend-sampling` 可以让受支持的目标模型采样器在模型后端上运行。草稿模型的采样默认使用后端，可以用 `--spec-draft-backend-sampling` 与 `--no-spec-draft-backend-sampling` 控制。

不受支持的采样器与设备布局会回退到 CPU 采样。张量切分模式不支持后端采样。固定种子能产生可复现的随机抽样，但随机的 CPU 采样与后端采样仍可能选出不同的 token，因为浮点运算在不同实现与设备之间可能有差异。需要精确匹配输出时请使用贪婪采样。

### 合成接受率

`llama-server` 与 `llama-cli` 可以用合成的判定代替正常的投机验证来做基准测试。生成的输出不是有效的模型输出，因为被接受的草稿 token 不必与目标模型匹配。

只能使用下面选项中的恰好一个：

- `--spec-synth-rates P0,P1,...` 设置无条件的逐位置接受概率。第 `i` 项是前 `i+1` 个草稿 token 全部被接受的概率。项数必须与有效的最大草稿长度一致。取值必须有限、在 `[0, 1]` 之内，且单调不增。
- `--spec-synth-len L` 设置目标平均接受长度（含目标 token）。对 `K` 个最大草稿 token，`L` 必须在 `[1, K+1]` 之内。服务器会找到一个常数条件概率 `p`，使得 `p + p^2 + ... + p^K = L - 1`，然后使用无条件比率 `[p, p^2, ..., p^K]`。

### 通用投机参数

```
--spec-type [none|draft-simple|draft-eagle3|draft-dflash|draft-dflash2|draft-dspark|draft-lilicorr|draft-mtp|ngram-cache|ngram-simple|ngram-map-k|ngram-map-k4v|ngram-mod]
                                        要使用的投机解码类型，逗号分隔的列表
                                        （默认：none）
                                        （环境变量：LLAMA_ARG_SPEC_TYPE）
--spec-default                          使用默认投机解码配置
                                        （启用 ngram-mod）
```

### 草稿模型参数

```
--spec-draft-model, -md, --model-draft  FNAME
                                        投机解码用的草稿模型（默认：不使用）
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_MODEL）
--spec-draft-hf, -hfd, -hfrd, --hf-repo-draft  <user>/<model>[:quant]
                                        草稿模型的 HuggingFace 仓库
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_HF_REPO）
--spec-draft-n-max                      N
                                        投机解码起草的 token 数（默认：3）
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_N_MAX）
--spec-draft-n-min                      N
                                        投机解码使用的最少草稿 token 数（默认：0）
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_N_MIN）
--spec-draft-n-ubatch                   N
                                        草稿上下文的物理最大批大小，用更小的值以节省显存（默认：0——与 --n-ubatch 相同）
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_N_UBATCH）
--spec-draft-p-split, --draft-p-split   P
                                        投机解码切分概率（默认：0.10）
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_P_SPLIT）
--spec-draft-p-min, --draft-p-min       P
                                        投机解码最小概率（贪婪）（默认：0.00）
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_P_MIN）
--spec-draft-ngl, -ngld, --gpu-layers-draft, --n-gpu-layers-draft  N
                                        存入显存的草稿模型层数上限，可以是确切数字、'auto' 或 'all'（默认：auto）
                                        （环境变量：LLAMA_ARG_N_GPU_LAYERS_DRAFT）
--spec-draft-device, -devd, --device-draft  <dev1,dev2,..>
                                        用于卸载草稿模型的设备，逗号分隔的列表
                                        （用 --list-devices 查看可用设备）
```

### 草稿模型 CPU 调度参数

```
--spec-draft-threads, -td, --threads-draft  N
                                        生成期间使用的 CPU 线程数
--spec-draft-threads-batch, -tbd, --threads-batch-draft  N
                                        批处理与提示词处理期间使用的线程数（默认：与 --threads-draft 相同）
--spec-draft-cpu-mask, -Cd, --cpu-mask-draft  M
                                        草稿模型的 CPU 亲和性掩码。与 cpu-range-draft 互补
--spec-draft-cpu-range, -Crd, --cpu-range-draft  lo-hi
                                        用于亲和性的 CPU 范围。与 --cpu-mask-draft 互补
--spec-draft-cpu-strict, --cpu-strict-draft  <0|1>
                                        对草稿模型使用严格 CPU 放置（默认：与 --cpu-strict 相同）
--spec-draft-prio, --prio-draft  N
                                        设置草稿进程/线程优先级：0-normal、1-medium、2-high、3-realtime
--spec-draft-poll, --poll-draft  <0|1>
                                        用轮询等待草稿模型的工作（默认：与 --poll 相同）
--spec-draft-cpu-mask-batch, -Cbd, --cpu-mask-batch-draft  M
                                        批处理时草稿模型的 CPU 亲和性掩码。与 cpu-range-batch-draft 互补
--spec-draft-cpu-range-batch, -Crbd, --cpu-range-batch-draft  lo-hi
                                        批处理时用于亲和性的 CPU 范围。与 --cpu-mask-batch-draft 互补
--spec-draft-cpu-strict-batch, --cpu-strict-batch-draft  <0|1>
                                        对草稿模型批处理使用严格 CPU 放置（默认：--cpu-strict-draft）
--spec-draft-prio-batch, --prio-batch-draft  N
                                        设置批处理时草稿进程/线程优先级：0-normal、1-medium、2-high、3-realtime
--spec-draft-poll-batch, --poll-batch-draft  <0|1>
                                        批处理时用轮询等待草稿模型的工作（默认：--poll-draft）
```

### 草稿模型 KV 缓存与张量覆盖参数

```
--spec-draft-type-k, -ctkd, --cache-type-k-draft  TYPE
                                        草稿模型 K 的 KV 缓存数据类型
                                        允许的值：f32、f16、bf16、q8_0、q4_0、q4_1、iq4_nl、q5_0、q5_1
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K）
--spec-draft-type-v, -ctvd, --cache-type-v-draft  TYPE
                                        草稿模型 V 的 KV 缓存数据类型
                                        允许的值：f32、f16、bf16、q8_0、q4_0、q4_1、iq4_nl、q5_0、q5_1
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_V）
--spec-draft-override-tensor, -otd, --override-tensor-draft  <tensor name pattern>=<buffer type>,...
                                        覆盖草稿模型的张量缓冲区类型
--spec-draft-cpu-moe, -cmoed, --cpu-moe-draft
                                        让草稿模型的所有混合专家（MoE）权重留在 CPU 上
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_CPU_MOE）
--spec-draft-n-cpu-moe, --spec-draft-ncmoe, -ncmoed, --n-cpu-moe-draft  N
                                        让草稿模型前 N 层的 MoE 权重留在 CPU 上
                                        （环境变量：LLAMA_ARG_SPEC_DRAFT_N_CPU_MOE）
```

### n-gram Mod 参数

```
--spec-ngram-mod-n-match                N
                                        ngram-mod 查找长度（默认：24）
--spec-ngram-mod-n-min                  N
                                        基于 ngram 的投机解码使用的最少 ngram token 数（默认：48）
--spec-ngram-mod-n-max                  N
                                        基于 ngram 的投机解码使用的最多 ngram token 数（默认：64）
```

### n-gram Simple 参数

```
--spec-ngram-simple-size-n              N
                                        ngram-simple 投机解码的 ngram 大小 N，即查找 n-gram 的长度（默认：12）
--spec-ngram-simple-size-m              N
                                        ngram-simple 投机解码的 ngram 大小 M，即草稿 m-gram 的长度（默认：48）
--spec-ngram-simple-min-hits            N
                                        ngram-simple 投机解码的最小命中数（默认：1）
```

### n-gram 映射键参数

```
--spec-ngram-map-k-size-n               N
                                        ngram-map-k 投机解码的 ngram 大小 N，即查找 n-gram 的长度（默认：12）
--spec-ngram-map-k-size-m               N
                                        ngram-map-k 投机解码的 ngram 大小 M，即草稿 m-gram 的长度（默认：48）
--spec-ngram-map-k-min-hits             N
                                        ngram-map-k 投机解码的最小命中数（默认：1）
```

### n-gram 键-4-值映射参数

```
--spec-ngram-map-k4v-size-n             N
                                        ngram-map-k4v 投机解码的 ngram 大小 N，即查找 n-gram 的长度（默认：12）
--spec-ngram-map-k4v-size-m             N
                                        ngram-map-k4v 投机解码的 ngram 大小 M，即草稿 m-gram 的长度（默认：48）
--spec-ngram-map-k4v-min-hits           N
                                        ngram-map-k4v 投机解码的最小命中数（默认：1）
```

### `--spec-type TYPE`

指定要使用的投机解码类型的逗号分隔列表。

| 类型 | 说明 |
|------|-------------|
| `none` | 不做投机解码（默认） |
| `draft-simple` | 使用简单的草稿模型进行投机 |
| `draft-eagle3` | 使用读取目标隐藏状态的 EAGLE-3 草稿模型 |
| `draft-dflash` | 使用每步产出一块的 DFlash 块扩散草稿模型（也包括 DFlash2、DSpark 与 LiliCorr 草稿，从模型中解析） |
| `draft-dflash2` | 使用 DFlash2 草稿模型（DFlash + 局部卷积 + 候选选择器） |
| `draft-dspark` | 使用 DSpark 草稿模型（DFlash 骨干 + 半自回归 Markov 头） |
| `draft-lilicorr` | 使用 LiliCorr 草稿模型（DFlash + 以目标隐藏状态为条件的候选打分器） |
| `draft-mtp` | 使用主模型的多 token 预测（MTP）头 |
| `ngram-cache` | 使用 n-gram 缓存查找 |
| `ngram-simple` | 使用简单的 n-gram 模式匹配 |
| `ngram-map-k` | 使用带 n-gram 键的 n-gram 模式匹配 |
| `ngram-map-k4v` | 使用带 n-gram 键与至多四个 m-gram 值的 n-gram 模式匹配（实验性） |
| `ngram-mod` | 使用带共享池的基础 ngram 哈希器做投机解码 |

**示例：** 用于重构源代码的服务器实例。

```bash
./llama-server [...] --spec-type ngram-simple
```

**示例：** 多种投机实现。

```bash
./llama-server [...] --spec-type ngram-mod,ngram-map-k4v
```

### `--spec-ngram-*-size-n N`

设置基于 n-gram 映射的投机解码中查找 n-gram 的大小 N。
n-gram 大小 N 决定搜索匹配模式时连续回溯多少个 token。

每种 n-gram 实现都有自己的参数：

- `ngram-simple` 用 `--spec-ngram-simple-size-n`
- `ngram-map-k` 用 `--spec-ngram-map-k-size-n`
- `ngram-map-k4v` 用 `--spec-ngram-map-k4v-size-n`
- `ngram-mod` 用 `--spec-ngram-mod-n-match`

### `--spec-ngram-*-size-m M`

设置基于 n-gram 映射的投机解码中草稿 m-gram 的大小 M。
m-gram 大小决定找到匹配时起草多少个 token。
更大的值可以带来更高的加速，但可能降低接受率。

每种 n-gram 实现都有自己的参数：

- `ngram-simple` 用 `--spec-ngram-simple-size-m`
- `ngram-map-k` 用 `--spec-ngram-map-k-size-m`
- `ngram-map-k4v` 用 `--spec-ngram-map-k4v-size-m`

### `--spec-ngram-*-min-hits H`

这个选项定义一个键必须在 token 历史中出现多少次才能被用作草稿（默认为 1）。

每种 n-gram 实现都有自己的参数：

- `ngram-simple` 用 `--spec-ngram-simple-min-hits`
- `ngram-map-k` 用 `--spec-ngram-map-k-min-hits`
- `ngram-map-k4v` 用 `--spec-ngram-map-k4v-min-hits`

## 统计

每种投机解码实现都会打印统计信息。

```
draft acceptance rate = 0.57576 (  171 accepted /   297 generated)
statistics ngram_simple: #calls = 15, #gen drafts = 5, #acc drafts = 5, #gen tokens = 187, #acc tokens = 73
statistics draft: #calls = 10, #gen drafts = 10, #acc drafts = 10, #gen tokens = 110, #acc tokens = 98
```

```
draft acceptance rate = 0.70312 (   90 accepted /   128 generated)
statistics ngram_mod: #calls = 810, #gen drafts = 15, #acc drafts = 15, #gen tokens = 960, #acc tokens = 730, dur(b,g,a) = 0.149, 0.347, 0.005 ms
```

```
statistics ngram_map_k: #calls(b,g,a) = 6 1690 26, #gen drafts = 26, #acc drafts = 26, #gen tokens = 1248, #acc tokens = 968, dur(b,g,a) = 2.234, 1.427, 0.016 ms
```


- `#calls(b,g,a)`：此实现的开始（新提示词）、生成与累积的调用次数
- `#gen drafts`：此实现生成的草稿数
- `#acc drafts`：被主模型（部分）接受的草稿数
- `#gen tokens`：此实现生成的 token 数（包括被拒绝的 token）
- `#acc tokens`：被主模型接受的 token 数
- `dur(b,g,a)`：开始（新提示词）、生成与累积（处理接受）的耗时。

## 基准测试

要跨多种提示词测量投机解码的端到端效果（吞吐量、延迟与草稿接受率），参见 [tools/server/bench/speed-bench](../../tools/server/bench/speed-bench/README.md) 中的 SPEED-Bench 客户端。
它对运行中的 `llama-server` 发起测试，可以把基线运行与投机解码运行进行对比。