# llama.cpp 文档中文译本：索引与约定

本目录（`docs-cn/`）是仓库文档（根 README 与 `docs/`）的中文翻译镜像，供中文读者快速上手与查阅。
译文基线：fork `toneywoo/llama.cpp` 分支 `cn`，上游基线 commit `c27251e0b`（跟踪 ggml-org/llama.cpp，2027-01-02 第十七次同步，50 个提交，重译 3 篇、头注基线更新：moe-cache.md——图内查找段扩到 Vulkan 后端（"在 CUDA 或 Vulkan 后端、且主存专家加载进锁页内存时"）、CPU 份额的设备查找交接加"且用 CUDA 后端"限定、新增"带 CPU 份额且用 Vulkan 后端时，查找留在主存上"句（随 Vulkan MoE 缓存着色器 cache_assign/cache_book/cache_fill/cache_lru 与 sum.comp 内核）；ops.md——SUM 行 Vulkan 列（第 12 列）🟡→✅（数据行逐字，随 Vulkan sum.comp 新内核）；speculative.md——HY4 Flash DFly2 节删"用文本提示词与未量化的目标 KV 缓存。"一句。ops/Vulkan.csv 属数据文件不入镜像。其余提交均为代码变动（CUDA mmq-moe 内核、Vulkan internal-ops、jinja 运行时重构、server 与测试等），不在镜像范围。此前 `12994e6f6`，2026-12-31 第十六次同步，35 个提交，重译 3 篇、头注基线更新：moe-cache.md——`--load-mode` 行尾加集成 GPU 的 `mmap` 挑选条件（主存权重再加 4 GiB 放不进可用 RAM、或加载后剩不下 512 MiB、或剩给缓存的不足给定的 `--moe-cache-mib`）、`--moe-cache-mib` 行加集成 GPU 计入规则（还减主存权重与缓冲、但不减留在未锁定映射（`mmap`）里的专家——页缓存可能把它们丢掉、CUDA 后端按其中 4 GiB 计入，随 #36149）；ops.md——HRX 列四行刷新（MUL_MAT_HADAMARD 与 MUL_MAT_PREC_SRC1_BF16 ❌→🟡、MUL_MAT_PREC_SRC1_BF16_SRC0 与 MUL_MAT_PREC_SRC1_F32 ❌→✅，数据行逐字，随 ggml-hrx MUL_MAT F32/F16/BF16 权重 #34823）；speculative.md——新增"HY4 Flash DFly2（`draft-dfly`）"节（HY4 Flash 目标与 AngelSlim DFly2 边车配对（schema 1 `hy_v4_next_dfly`、HY4.1 Flash 用 DFly2.1 schema 2 校正 logits 而非隐藏状态）、导出命令、归一化隐藏状态/锚点/因果掩码槽、llama-server 示例、默认五个提议、八位置 GGUF 至多七个提议、贪心提议且不与其他 speculator 组合，两个代码块逐字保留，随原生 DFly2 drafting #35929）。backend/SYCL.md 属跳过清单、ops/HRX.csv 属数据文件不入镜像。其余三十一提交均为代码变动，不在镜像范围。此前 `f72d445ad`，2026-12-30 第十五次同步，7 个提交，文档变动仅 backend/OPENVINO.md（随 openvino 修复与性能改进提交 #36281），属跳过清单，无篇目需重译，头注基线保留原值。其余六提交（metal 张量 metallib 构建修复 #35433、sycl block_q4_0 进 fg_reorder_layout #35569、HIP gfx1011 归类 RDNA1 #36072、vulkan Intel Xe2 Mesa 多列 K-quant MMVQ 用两行 #35836、requirements 为 sentencepiece 0.2.3 要求 protobuf 7.36.1 #36224、dflash 草稿图切片输出行修复 reserve 缓冲膨胀 #33537）均为代码变动，不在镜像范围。此前 `533fce6`，2026-12-30 第十四次同步，7 个提交，文档改动一篇已重译：build.md——HRX 节构建要求改写（需要 Python 3 与 C++20 编译器，Windows 主机需要 CMake 4.2 或更新、其他主机需要 CMake 3.26 或更新）。其余六提交（OpenCL f16 MUL_MAT 单列修复 #36201、mtmd mobilenetv5 direct depthwise conv #36115、server /apply-template 用 /completion media marker #36133、磁盘提示词缓存文件 0600 权限 #35700、ggml-hrx Windows CI #35735、HIP wmma mmq-few 内核与 CDNA mfma 移植 #33411、jinja loop.changed #36206）均为代码变动，不在镜像范围）。此前 `756c589`，2026-12-30 第十三次同步，83 个提交，文档改动三篇已重译：moe-cache.md——参数表新增 `--moe-cache-host-mib N` 行与其后 LRU 主机层级长段（512 MiB 块、锁页失败退可换页、层级命中的 miss 免读模型文件、RAM 取自页缓存、大批次不替换其他专家）、直接 I/O 表 iOS 行改"macOS 与 iOS"、挑参数表新增 `--moe-cache-host-mib` 行（自有显存 GPU、未锁页 mmap、剩余不足 4 GiB 时才挑，扣除提示词缓存上限）、环境变量表 DIRECT_IO 默认值说明加"与主机层级剩下的 RAM"；ops.md——算子支持矩阵 GATED_DELTA_NET 行第 2 列 ❌→✅、TOP_K_MASK 行第 13 列 ❌→🟡（数据行逐字）；preset.md——两处 ini 代码块 `mmap = 1` 改 `load-mode = mmap`（逐字）。multimodal/minicpmo5.5.md 为新增模型专页、随 minicpmo 各小页在跳过清单；autoparser.md 属跳过清单；backend/SYCL.md 与 ZenDNN.md 属跳过清单、ops CSV 属数据文件。此前 `9835ebd`，2026-12-26 第十二次同步，22 个提交，文档改动两篇已重译：build.md——CPU 构建章节新增 Haiku（x86_64）构建条目（默认 CMake 构建开箱即用、CPU 后端受支持、RPC 后端用 `-DGGML_RPC=ON` 启用，附构建命令两行）；ops.md——算子支持矩阵 POOL_1D 与 POOL_2D 行 OpenCL 列（第 10 列）❌→🟡（上游 OpenCL 新增 F32 POOL_1D/POOL_2D 与 subgroups 最大池化支持）。backend/OPENCL.md、backend/SYCL.md 与 multimodal/tts.md 属跳过清单，ops/OpenCL.csv 属数据文件不入镜像。此前 `aa23e88`，2026-12-24 第十一次同步，85 个提交，文档改动四篇已重译：README.md——致谢清单更新（cpp-httplib 改"单头文件 HTTP 服务器与客户端，`llama-server`、`llama-cli` 与模型下载使用"、miniaudio 许可补 MIT-0、subprocess.h 补 `llama service` 与多模态子系统使用者），新增五条（Cyan4973/xxHash、clibs/sha1、jb55/sha256.c、jb55/rotate-bits.h、google/shaderc）；android.md——llamafile issue 链接由 Mozilla-Ocho 改 mozilla-ai（死链修复）；build.md——三处死链修复（ROCm GPU isolation 文档 URL、`HSA_OVERRIDE_GFX_VERSION` 在 Windows 不受支持的 issue 移至 ROCm/legacy-rocm-build #2654、hiascend CANN `/en/software/cann`→`/eng/cann`；Fedora KDE 链接镜像前版已是 `/kde/`，上游本区间同改、译文无需动）；ops.md——算子支持矩阵 COL2IM_1D 行第 10 列 ❌→🟡、PAD_REFLECT_1D 行第 10 列 ❌→✅。backend/ZenDNN.md 与 backend/OPENVINO.md 属跳过清单，ops/OpenCL.csv 属数据文件不入镜像。此前 `de66854b3`，2026-12-22 第十次同步，41 个提交，文档改动三篇已重译：moe-cache.md——参数选择表的 `--ubatch-size`/`--batch-size` 行末新增 draft/MTP 上下文 ubatch 不随主上下文增长一句（无 MoE 缓存、大计算缓冲会占主上下文缓存内存，除非给 `--spec-draft-n-ubatch`）；ops.md——算子支持矩阵 LEAKY_RELU 行第 10 列 ❌→🟡；preset.md——系统级与用户级配置路径由 `llama.cpp` 文件夹改为 `llama`（`/etc/llama/config.ini` 等），旧文件夹仍在新路径之前被读取、用户级旧配置在工具首次启动时移入新文件夹。backend/OPENCL.md 与 ops/OpenCL.csv 不在镜像范围/属数据文件。此前 `7a4bee930`，2026-12-21 第九次同步，73 个提交，文档改动一篇已重译：moe-cache.md——新增"环境变量"节四行表（`LLAMA_MOE_CACHE_WARMUP`/`LLAMA_MOE_CACHE_IN_GRAPH`/`LLAMA_MOE_CACHE_DIRECT_IO`/`LLAMA_MOE_CACHE_TRACE`）；backend/OPENCL.md 与 backend/snapdragon/* 变动不在镜像范围。此前 `f35cbcac1`，2026-12-19 第八次同步，41 个提交，收录文档零变动（backend/SYCL.md 与 development/HOWTO-add-model.md 属跳过清单，tools/server/README.md 不在镜像范围，ops CSV 属数据文件），零重译、头注基线保留原值。2026-12-18 第七次同步，26 个提交，文档改动四篇已重译：README.md——维护者 PR 名单 URL 追加 5 位作者（AaronStGeorge、anavp-nvidia、Geramy、tboinovski1、wanghqc）；build.md——HRX 段重写（后端静态链接 HRX 运行时与 Loom 编译器，运行时不需 libhrx.so/libloomc.so/已安装 HRX SDK，CMake 3.26+ 用 FetchContent 下载 HRX v0.2.0 并校验 SHA-256，`GGML_HRX_SOURCE_DIR` 用本地副本，构建从同一源码编译 loom-link 嵌入 .loomb 数据）；moe-cache.md——参数表新增 `--moe-cache-fit` 行，挑参数节新增 `--moe-cache-fit` 段（选择记入日志块并附同效命令行、六行参数选择表：主存专家/ubatch与batch/加载模式/CPU份额/线程/缓存大小，CPU 份额加载时不测量的说明）；ops.md——算子支持矩阵六行刷新（CONV_3D 第 10 列 ❌→✅；GET_ROWS、RMS_NORM、ROPE、SOFT_MAX 第 6 列 ❌→🟡；L2_NORM 第 6 列 ❌→✅）。SYCL.md 属跳过清单，ops/HRX.csv 与 ops/OpenCL.csv 属数据文件不入镜像，tools/server/README.md 不在镜像范围。另：build.md 的 `#common-steps` 锚点系上游自身断裂（无对应标题），译文如实继承。2026-12-17 第六次同步，59 个提交，文档改动两篇已重译：moe-cache.md——图内查找段新增带 CPU 份额的行为（设备从图内把留给 CPU 的 miss 交给主存、CPU 与设备并行计算、要求被缓存的层在一个设备上且线程至少留 2 个 CPU、其他程序用满 CPU 时显著更慢）；ops.md——算子支持矩阵 RWKV_WKV7 行第 14 列 ❌→✅。OPENCL.md 不在镜像范围（backend 只译 CUDA-FEDORA.md），SYCL.md 属跳过清单，ops/WebGPU.csv 属数据文件不入镜像。2026-12-16 第五次同步，18 个提交，文档变动仅 backend/SYCL.md，属跳过清单（非 NVIDIA 后端），零重译、头注基线保留原值；tools/server/README.md 不在镜像范围。2026-12-16 第四次同步，23 个提交，文档改动仅 ops.md——算子支持矩阵 MUL_MAT_ID 行第 12 列 ✅→🟡，已重译；ops/Vulkan.csv 等属数据文件不入镜像。2026-12-15 第三次同步，43 个提交，文档改动仅 ops.md——算子支持矩阵 HRX 列等 15 行刷新，已重译；ops/HRX.csv 与 ops/SYCL.csv 属数据文件不入镜像。2026-12-14 两次同步：先至 `d9494f9`，仅 build.md 的 Vulkan/Windows 构建说明变动，已重译；再至 `0980447e5`，20 个提交，文档改动仅 moe-cache.md——新增"专家可在非主存的 CPU 缓冲"一段，已重译。multimodal/tts.md 新增 Reverb-TTS 一节，该篇在跳过清单、暂不收录）。

## 组织约定

- **镜像树**：与 llama-swap 译本相同，镜像**仓库根**的文档树：
  `README.md` ↔ `docs-cn/README.md`，`docs/<路径>` ↔ `docs-cn/docs/<路径>`
  （llama.cpp 没有 `docs/README.md`，不存在撞名问题，但保持同一约定导航可预期）。
- **原文不动**：`docs/` 与根 README 保持上游原样。译文只增不改原文，将来 `cn` 分支合并上游时冲突面最小
  （上游永远不碰 `docs-cn/`）。
- **每篇译文头部**带一行元信息：原文路径、基线 commit、翻译日期，便于上游前进后判断是否过期。
  元信息行放在文件最顶（llama.cpp 文档无 YAML frontmatter）。
- **互链规则**：文内链接若目标已有中文译本则指向译本（镜像树内的相对路径），否则指回原文英文版
  （`../docs/<file>.md` 或按层级），锚点随译文标题改写。
- **图片资源不镜像**：远程图片 URL 原样保留；本地资源引用加前缀指回仓库原路径。
- **保留英文**：代码标识符、flag（`-ngl`、`--ctx-size`）、配置键、文件名、产品名
  （llama.cpp、llama-server、llama-cli、ggml、Hugging Face、Docker、conda、
  Homebrew、Nix）、格式名（GGUF、GBNF、LoRA、GGML）、后端名（CUDA、Vulkan、Metal、SYCL、
  OpenVINO、CANN、ZenDNN）与 CLI 子命令（`llama cli`、`llama serve`）不译；
  术语对照见 `glossary.md`，全书统一。

## 收录范围

llama.cpp 的 `docs/` 共 56 篇 / 约 605KB，多数与本地用户的 NVIDIA CUDA 知识域无关。
**收录约 17 篇核心篇目**；其余跳过，理由如下：

- **跳过——非 NVIDIA 后端与小众平台**：`backend/SYCL.md`、`backend/OPENVINO.md`、
  `backend/CANN.md`、`backend/OPENCL.md`、`backend/ZenDNN.md`、`backend/AOCL.md`、
  `backend/BLIS.md`、`backend/zDNN.md`、`backend/ET.md`、`backend/snapdragon/*`（4 篇）、
  `backend/VirtGPU*`（3 篇）、`build-s390x.md`、`build-riscv64-spacemit.md`、`xcframework.md`
- **跳过——开发者文档与元文档**：`development/*`（4 篇）、`release.md`、`autoparser.md`
  （数据集自动解析工具）、`tts-norm-patterns.md`（TTS 音系模式，随 tts.md 一并跳过）
- **跳过——模型专页**：`multimodal/MobileVLM.md` 及 minicpmv/minicpmo/granitevision/
  glmedge/gemma3/llava 各小页（主文档 `multimodal.md` 收录）；`multimodal/tts.md`（31KB）
  暂不收录，需要时后补

## 批次与进度

| 批次 | 范围 | 规模 | 状态 |
| --- | --- | --- | --- |
| 第一批（入口与小篇） | README、install、preset、moe-cache、models、completions、llguidance | 7 篇 / 约 25KB | **完成**（2026-12-13） |
| 第二批（构建） | build、backend/CUDA-FEDORA、build-profiling | 3 篇 / 约 64KB | **完成**（2026-12-13） |
| 第三批（运行） | docker、multi-gpu、ops、android | 4 篇 / 约 46KB | **完成**（2026-12-13） |
| 第四批（特性） | speculative、function-calling、multimodal | 3 篇 / 约 53KB | **完成**（2026-12-13） |

## 翻译约定

- 语气：技术文档直译为主，不添油加醋；原文的警告/提醒句式（`> [!TIP]`、`> [!NOTE]`、
  `> [!IMPORTANT]`、`> [!WARNING]`、加粗的"必须/绝不"）保留强调语气，GitHub .alerts 语法原样保留。
- 长句可拆分为中文短句，但不得增删技术事实。
- 表格、代码块、命令行示例保留命令原文，仅译表头、说明文字与代码块内注释。
- 统一入口的子命令风格（`llama cli`、`llama serve`）与各工具二进制名（`llama-cli`、
  `llama-server`）都按原文保留，不互换。

## 同步约定

- 本地克隆为浅克隆（`--depth 1 --filter=blob:none --sparse`，只检出 `docs/**/*.md`、根 README 与 `docs-cn/`）。
- llama.cpp 上游每日推送、文档流动快，同步用**移植法**：拉最新 main → 把 `docs-cn/` 整目录恢复到
  新基线 → 对照上游 docs/ 改动重译受影响篇目、更新各篇头注基线。浅历史先加深（如 `git fetch --depth 80`）即可正常 merge，找不到公共祖先时才退回纯移植。
- 每次同步后按本表核对进度；收录范围有变时先改本文件再动译文。