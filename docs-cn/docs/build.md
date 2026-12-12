> 译自 [docs/build.md](../../docs/build.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 本地构建 llama.cpp

本项目的主产品是 `llama` 库。它的 C 风格接口在 [include/llama.h](../../include/llama.h) 里。

项目还包含许多使用 `llama` 库的示例程序与工具。示例从简单、最小的代码片段到复杂的子项目都有，比如一个 OpenAI 兼容的 HTTP 服务器。

**获取代码：**

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
```

下面几节描述如何用不同的后端与选项构建。

* [CPU 构建](#cpu-构建)
* [BLAS 构建](#blas-构建)
* [Metal 构建](#metal-构建)
* [SYCL](#sycl)
* [CUDA](#cuda)
* [MUSA](#musa)
* [HIP](#hip)
* [HRX](#hrx)
* [Vulkan](#vulkan)
* [CANN](#cann)
* [ZenDNN](#zendnn)
* [Arm® KleidiAI™](#arm-kleidiai)
* [OpenCL](#opencl)
* [Android](#android-1)
* [OpenVINO](#openvino)
* [Hexagon](#hexagon)
* [关于 GPU 加速后端的说明](#关于-gpu-加速后端的说明)

## CPU 构建

用 `CMake` 构建 llama.cpp：

```bash
cmake -B build
cmake --build build --config Release
```

**注意**：

- 想编译得快些，加 `-j` 参数并行跑多个作业，或者用自动这么做的生成器，比如 Ninja。例如 `cmake --build build --config Release -j 8` 会并行跑 8 个作业。
- 想让重复编译更快，安装 [ccache](https://ccache.dev/)
- 调试构建分两种情况：

    1. 单配置生成器（比如默认的 = `Unix Makefiles`；注意它们只是无视 `--config` flag）：

       ```bash
       cmake -B build -DCMAKE_BUILD_TYPE=Debug
       cmake --build build
       ```

    2. 多配置生成器（`-G` 参数设为 Visual Studio、XCode……）：

       ```bash
       cmake -B build -G "Xcode"
       cmake --build build --config Debug
       ```

    更多细节与支持的生产器列表，见 [CMake 文档](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html)。
- 静态构建加 `-DBUILD_SHARED_LIBS=OFF`：
  ```
  cmake -B build -DBUILD_SHARED_LIBS=OFF
  cmake --build build --config Release
  ```

- 用 MSVC 或 clang 作编译器为 Windows（x86、x64 与 arm64）构建：
    - 安装 Visual Studio 2022，比如经 [Community Edition](https://visualstudio.microsoft.com/vs/community/)。在安装器里，至少选择以下选项（这也会自动安装所需的附加工具，比如 CMake 等）：
    - 工作负载选项卡：带 C++ 的桌面开发
    - 组件选项卡（用搜索快速选择）：C++-_CMake_ 工具用于 Windows、_Git_ 用于 Windows、C++-_Clang_ 编译器用于 Windows、MS-Build Support for LLVM-Toolset (clang)
    - 请始终记得对 git、构建、测试使用 VS2022 的 Developer Command Prompt / PowerShell
    - 对 Windows on ARM（arm64，WoA），用以下命令构建：
      ```bash
      cmake --preset arm64-windows-llvm-release -D GGML_OPENMP_FETCH=ON
      cmake --build build-arm64-windows-llvm-release
      ```
      - 如果你在 ARM64 机器上构建，使用 `ARM64 Native Tools Command Prompt for VS 2022`。
      - `GGML_OPENMP_FETCH` 下载官方的 LLVM OpenMP 运行时，配置期间需要 Clang、7-Zip 与网络访问。CMake 按目标架构选运行时，所以从 x64 交叉编译到 WoA 也适用。解压出的头文件、导入库、DLL 与 OpenMP 许可证放在 `build/_deps` 下。构建把 `libomp.dll` 与 `LICENSE-LLVM-OpenMP` 拷进运行时输出目录并一起安装。省略这个选项则用 CMake 常规的 OpenMP 检测，或传 `-D GGML_OPENMP=OFF` 关掉 OpenMP。
    - 想用 ninja 生成器与 clang 编译器作默认：
      - 设置路径：
        ```
        set LIB=C:\Program Files (x86)\Windows Kits\10\Lib\10.0.22621.0\um\x64;C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.41.34120\lib\x64\uwp;C:\Program Files (x86)\Windows Kits\10\Lib\10.0.22621.0\ucrt\x64
        ```
      - 运行：
        ```bash
        cmake --preset x64-windows-llvm-release
        cmake --build build-x64-windows-llvm-release
        ```
- 想要 HTTPS/TLS 功能，可以安装 OpenSSL 开发库。不装的话，项目照样构建并运行，只是没有 SSL 支持。
  - **Debian / Ubuntu：**`sudo apt-get install libssl-dev`
  - **Fedora / RHEL / Rocky / Alma：**`sudo dnf install openssl-devel`
  - **Arch / Manjaro：**`sudo pacman -S openssl`

## BLAS 构建

带 BLAS 支持构建程序，可能在使用大于 32 的批大小（默认是 512）做提示词处理时带来一些性能提升。使用 BLAS 不影响生成性能。目前有几种不同的 BLAS 实现可供构建使用：

### Accelerate Framework

这只在 Mac 上可用，且默认启用。你按常规说明构建就行。

### OpenBLAS

它只用 CPU 提供 BLAS 加速。确保你的机器上装了 OpenBLAS。

- 在 Linux 上用 `CMake`：

    ```bash
    cmake -B build -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS
    cmake --build build --config Release
    ```

### BLIS

更多信息看 [BLIS.md](../../docs/backend/BLIS.md)。

### AMD AOCL-BLAS

对 AMD CPU 推理，推荐 [ZenDNN 后端](#zendnn)。AOCL-BLAS 也可作为通用 `GGML_BLAS` 后端的一个厂商选项。

从你的 AOCL 安装里 source `amd-libs.cfg`（默认是 MT 树），然后构建（`AOCL` / `AOCL_mt` 厂商推荐 CMake 3.27+）：

```bash
source /opt/aocl/<version>/aocc/MT/amd-libs.cfg   # 调整路径；ST 树用 .../ST/amd-libs.cfg
cmake -B build -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=AOCL_mt -DBLAS_INCLUDE_DIRS="${AOCL_ROOT}/include" -DGGML_NATIVE=ON
cmake --build build --config Release
```

完整步骤、线程注意事项与旧 CMake 的兜底：[AOCL.md](../../docs/backend/AOCL.md)。

### Intel oneMKL

经 oneAPI 编译器构建会让不支持 avx512 与 avx512_vnni 的 Intel 处理器也能用上 avx_vnni 指令集。
> 注意：这个构建配置**不支持 Intel GPU 与 NPU**。
>  - Intel GPU 支持请看 [OpenVINO](#openvino)、[SYCL](#sycl) 与 [Vulkan](#vulkan) 后端。
>  - Intel NPU 支持请看 [OpenVINO](#openvino) 后端。

- 用手动安装的 oneAPI：
  默认 `GGML_BLAS_VENDOR` 设为 `Generic`，所以如果你已经 source 了 Intel 环境脚本并在 cmake 里赋了 `-DGGML_BLAS=ON`，mkl 版本的 BLAS 会被自动选中。否则请安装 oneAPI 并按下面的步骤：
    ```bash
    source /opt/intel/oneapi/setvars.sh # 在 oneapi-basekit docker 镜像里可以跳过这一步，只有手动安装才需要
    cmake -B build -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=Intel10_64lp -DCMAKE_C_COMPILER=icx -DCMAKE_CXX_COMPILER=icpx -DGGML_NATIVE=ON
    cmake --build build --config Release
    ```

- 用 oneAPI docker 镜像：
  如果不想手动 source 环境变量并安装 oneAPI，也可以用 Intel 的 docker 容器构建代码：[oneAPI-basekit](https://hub.docker.com/r/intel/oneapi-basekit)。然后可以用上面给出的命令。

更多信息看 [Optimizing and Running LLaMA2 on Intel® CPU](https://builders.intel.com/solutionslibrary/optimizing-and-running-llama2-on-intel-cpu)。

### 其他 BLAS 库

任何别的 BLAS 库都可以通过设置 `GGML_BLAS_VENDOR` 选项来使用。支持的厂商列表见 [CMake 文档](https://cmake.org/cmake/help/latest/module/FindBLAS.html#blas-lapack-vendors)。

## Metal 构建

在 MacOS 上，Metal 默认启用。使用 Metal 让计算跑在 GPU 上。
要在编译时禁用 Metal 构建，用 `-DGGML_METAL=OFF` cmake 选项。

带 Metal 支持构建后，你可以用 `--n-gpu-layers 0` 命令行参数显式禁用 GPU 推理。

## SYCL

SYCL 是一个更高层的编程模型，用于在各种硬件加速器上提升编程生产力。

基于 SYCL 的 llama.cpp 用于**支持 Intel GPU**（Data Center Max 系列、Flex 系列、Arc 系列、内置 GPU 与 iGPU）。

详细情况请看 [llama.cpp for SYCL](../../docs/backend/SYCL.md)。

## CUDA

这用 NVIDIA GPU 提供 GPU 加速。确保已安装 [CUDA toolkit](https://developer.nvidia.com/cuda-toolkit)。

#### 直接从 NVIDIA 下载
你可以在这里找到官方下载：[NVIDIA 开发者网站](https://developer.nvidia.com/cuda-downloads)。


#### 在 Fedora Toolbox 容器里编译运行
我们还有一份[指南](./backend/CUDA-FEDORA.md)，讲怎么在 Fedora [toolbox 容器](https://containertoolbx.org/)里设置 CUDA toolkit。

**推荐给：**
- 对 [Atomic Desktops for Fedora](https://fedoraproject.org/atomic-desktops/) 的用户是***必需的***；比如：[Silverblue](https://fedoraproject.org/atomic-desktops/silverblue/) 与 [Kinoite](https://fedoraproject.org/atomic-desktops/kinoite/)。
  - （这些系统没有受支持的 CUDA 包）
- 对主机不是以下系统的用户是***必需的***：[受支持的 Nvidia CUDA 发行平台](https://developer.nvidia.com/cuda-downloads)。
  - （例如，你的主机操作系统可能是 [Fedora 42 Beta](https://fedoramagazine.org/announcing-fedora-linux-42-beta/)）
- 对运行 [Fedora Workstation](https://fedoraproject.org/workstation/) 或 [Fedora KDE Plasma Desktop](https://fedoraproject.org/spins/kde)、又想保持主机系统干净的人是***方便的***。
- *可选地*，toolbox 包也适用于：[Arch Linux](https://archlinux.org/)、[Red Hat Enterprise Linux >= 8.5](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) 或 [Ubuntu](https://ubuntu.com/download)


### 编译

务必先读 CPU 构建的注意事项，里面有加速编译等通用说明。

```bash
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release
```

想用特定的 CCCL 版本而不是已安装 CUDA Toolkit 自带的那个，加 `-DGGML_CUDA_CCCL_VERSION=vMAJOR.MINOR.PATCH`。CUB DeviceTopK 需要 CCCL 3.4.3 或更新；更老的版本用 sort 兜底。

注意这也默认构建了 CPU 后端。在 Windows on ARM 上，MSVC 对 CPU 后端所用 ARM NEON intrinsics 的支持可能不完整，所以完全用 MSVC 产出的 CUDA 构建可能带着一个更慢的 CPU 后端。如果 CPU 性能要紧，试试我们发布 workflow 里的拆分构建
([.github/workflows/release.yml](../../.github/workflows/release.yml))：CPU 后端用 clang 构建
（`cmake/arm64-windows-llvm.cmake`），CUDA 后端用 MSVC 构建
（`cmake/arm64-windows-msvc-cuda.cmake`），产物之后再合并。

### 非本机（Non-Native）构建

默认 llama.cpp 为当时连接在系统上的硬件构建。
要构建覆盖所有 CUDA GPU 的版本，关掉 `GGML_NATIVE`：

```bash
cmake -B build -DGGML_CUDA=ON -DGGML_NATIVE=OFF
```

产出的二进制应该能在所有 CUDA GPU 上以最优性能运行，尽管可能需要一些即时编译。

### 覆盖计算能力规格

如果 `nvcc` 检测不到你的 GPU，你可能得到这样的编译警告：
 ```text
nvcc warning : Cannot find valid GPU for '-arch=native', default arch is used
```

一个选择是做上面说的非本机构建。
不过这会产出一个很大的二进制、编译要花很长时间。
另一个选择是显式指定 CUDA 架构。
这对非本机构也可能有意义，为此应以 `ggml/src/ggml-cuda/CMakeLists.txt` 里的逻辑为起点。

要覆盖默认的 CUDA 架构：

#### 1. 记下你的 NVIDIA 设备的 `Compute Capability`：["CUDA: Your GPU Compute > Capability"](https://developer.nvidia.com/cuda-gpus)。

```text
GeForce RTX 4090      8.9
GeForce RTX 3080 Ti   8.6
GeForce RTX 3070      8.6
```

#### 2. 在 `CMAKE_CUDA_ARCHITECTURES` 列表里手动列出每个不同的 `Compute Capability`。

```bash
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="86;89"
```

### 覆盖 CUDA 版本

如果你系统上有多个 CUDA 安装、想为特定的一个编译 llama.cpp，比如装在 `/opt/cuda-11.7` 下的 CUDA 11.7：

```bash
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_COMPILER=/opt/cuda-11.7/bin/nvcc -DCMAKE_INSTALL_RPATH="/opt/cuda-11.7/lib64;\$ORIGIN" -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON
```

#### 修复旧 CUDA 与新 glibc 的兼容问题

如果你想把旧版 CUDA（比如 v11.7）与新 glibc 一起用，可能遇到这样的错误：

```
/usr/include/bits/mathcalls.h(83): error: exception specification is
  incompatible with that of previous function "cospi"


  /opt/cuda-11.7/bin/../targets/x86_64-linux/include/crt/math_functions.h(5545):
  here
```

看起来最不错的方案是给 CUDA 安装打补丁、声明正确的签名。
替换 `/path/to/your/cuda/installation/targets/x86_64-linux/include/crt/math_functions.h` 里的以下各行：

```C++
// 原始行
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ double                 cospi(double x);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ float                  cospif(float x);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ double                 sinpi(double x);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ float                  sinpif(float x);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ double                 rsqrt(double x);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ float                  rsqrtf(float x);

// 编辑后的行
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ double                 cospi(double x) noexcept (true);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ float                  cospif(float x) noexcept (true);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ double                 sinpi(double x) noexcept (true);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ float                  sinpif(float x) noexcept (true);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ double                 rsqrt(double x) noexcept (true);
extern __DEVICE_FUNCTIONS_DECL__ __device_builtin__ float                  rsqrtf(float x) noexcept (true);
```

### 运行时 CUDA 环境变量

你可以在运行时设置 [cuda 环境变量](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#env-vars)。

```bash
# 用 `CUDA_VISIBLE_DEVICES` 隐藏第一个计算设备。
CUDA_VISIBLE_DEVICES="-0" ./build/bin/llama-server --model /srv/models/llama.gguf
```

#### CUDA_SCALE_LAUNCH_QUEUES

环境变量 [`CUDA_SCALE_LAUNCH_QUEUES`](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html#cuda-scale-launch-queues) 控制 CUDA 命令缓冲区的大小，它决定 CPU 必须等 GPU 追赶之前能排队多少个 GPU 操作。更大的缓冲区减少 CPU 侧的停顿，允许在 GPU 上排队更多工作。

考虑设 `CUDA_SCALE_LAUNCH_QUEUES=4x`，把 CUDA 命令缓冲区增加到默认大小的 4 倍。这个优化对**带流水线并行的多 GPU 布置**特别有益，它让更多操作能跨 GPU 入队、显著提升提示词处理吞吐量。

#### GGML_CUDA_CUBLAS_COMPUTE_TYPE

覆盖 cuBLAS 矩阵乘法默认的、速度优化的计算类型。
合法值：`auto`、`f16`、`fp16`、`bf16`、`f32`、`fp32`。

#### GGML_CUDA_MMQ_PREC

覆盖模型为 NVFP4 与 MXFP4 矩阵乘法请求的激活精度。
目前支持的值：`auto`、`q8`、`q4`。

标为 W4A16 的 NVFP4 与 MXFP4 层请求 8 位激活，所以在 Blackwell 上那些层走 W4A8 路径而不是原生 W4A4 路径。设 `q4` 保留原生 W4A4 路径、以更慢的精度换更快的提示词处理，或设 `q8` 让每一层都用 W4A8 路径，`auto` 使用逐张量的精度元数据（与不设这个环境变量时的行为相同）。

对计算能力 12.x（RTX 50xx、RTX PRO Blackwell、DGX Spark）的 Blackwell GPU 上、批次至多 24 个 token 的稠密 NVFP4 层，少行 MMQ 路径在每个批大小都用 W4A8，这样一个 decode 批的精度不取决于它带多少个序列或草稿 token。带 `q4` 时它从 6 个 token 起用 W4A4（DGX Spark：8 个）。MoE 专家与少行 MMQ 路径不支持的稠密层在至多 8 个 token 时保留 MMVQ（W4A8），以上用 MMQ。

### 统一内存

环境变量 `GGML_CUDA_ENABLE_UNIFIED_MEMORY=1` 可用于在 Linux 上启用统一内存。这允许 GPU VRAM 耗尽时换页到系统 RAM，而不是崩溃。在 Windows 上这个设置在 NVIDIA 控制面板里叫 `System Memory Fallback`。

### 对等访问（Peer Access）

环境变量 `GGML_CUDA_P2P` 可以设为启用多 GPU 之间的点对点访问，允许它们直接传输数据，而不经过系统内存。
需要驱动支持（通常限于工作站/数据中心 GPU）。
对某些主板与 BIOS 设置（比如 IOMMU）可能导致崩溃或输出损坏。

### 性能调优

下面这些编译选项也可用来调整性能：

| 选项 | 合法值 | 默认 | 说明 |
|-------------------------------|------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GGML_CUDA_FORCE_MMQ | 布尔 | false | 即使没有可用的 int8 tensor core 实现，也强制对量化模型使用自定义矩阵乘法内核、而不是 FP16 cuBLAS（影响 V100、CDNA 与 RDNA3+）。MMQ 内核在支持 int8 tensor core 的 GPU 上默认启用。强制启用 MMQ 后，大 batch size 的速度会变差，但 VRAM 消耗更低。 |
| GGML_CUDA_FORCE_CUBLAS | 布尔 | false | 强制对量化模型使用 FP16 cuBLAS、而不是自定义矩阵乘法内核。可能有数值溢出问题（V100、CDNA 与 RDNA4 除外，它们默认用 FP32 计算类型），且内存占用更高。在较新的数据中心 GPU 上提示词处理可能更快（自定义内核主要为 RTX 3000/4000 调过优）。 |
| GGML_CUDA_FA_QUANTS | `all` 或 `type_K-type_V` 列表 | q4_0-q4_0;q8_0-q8_0;f16-f16;bf16-bf16 | 选择为哪些 K/V 类型组合编译 FlashAttention CUDA 内核。`all` 编译每个组合，但编译花的时间长得多。否则用 `;` 分隔的 `type_K-type_V` 对列表；f16-f16 总是被编译。没有编译的组合带着一条警告回落到 f16-f16 内核。合法类型：f16、bf16、q4_0、q4_1、q5_0、q5_1、q8_0。 |
| GGML_CUDA_FA_ALL_QUANTS | 布尔 | false | `GGML_CUDA_FA_QUANTS=all` 的已废弃别名。 |

## MUSA

这用 Moore Threads GPU 提供 GPU 加速。确保已安装 [MUSA SDK](https://developer.mthreads.com/musa/musa-sdk)。

#### 直接从 Moore Threads 下载

你可以在这里找到官方下载：[Moore Threads 开发者网站](https://developer.mthreads.com/sdk/download/musa)。

### 编译

```bash
cmake -B build -DGGML_MUSA=ON
cmake --build build --config Release
```

#### 覆盖计算能力规格

默认启用计算能力 `2.2`（MTT S4000）与 `3.1`（MTT S5000），计算能力 `2.1`（MTT S70、MTT S80、MTT S3000）已废弃、必须显式启用。想自定义这个行为，可以在 CMake 命令里指定 `MUSA_ARCHITECTURES` 选项：

```bash
cmake -B build -DGGML_MUSA=ON -DMUSA_ARCHITECTURES="31"
cmake --build build --config Release
```

这个配置在编译期间只启用计算能力 `3.1`（MTT S5000），有助于缩短编译时间。

#### 编译选项

CUDA 可用的大多数编译选项对 MUSA 应该也可用，尽管还没经过彻底测试。

- 静态构建加 `-DBUILD_SHARED_LIBS=OFF` 与 `-DCMAKE_POSITION_INDEPENDENT_CODE=ON`：
  ```
  cmake -B build -DGGML_MUSA=ON \
    -DBUILD_SHARED_LIBS=OFF -DCMAKE_POSITION_INDEPENDENT_CODE=ON
  cmake --build build --config Release
  ```

### 运行时 MUSA 环境变量

你可以在运行时设置 [musa 环境变量](https://docs.mthreads.com/musa-sdk/musa-sdk-doc-online/programming_guide/Z%E9%99%84%E5%BD%95/)。

```bash
# 用 `MUSA_VISIBLE_DEVICES` 隐藏第一个计算设备。
MUSA_VISIBLE_DEVICES="-0" ./build/bin/llama-server --model /srv/models/llama.gguf
```

### 统一内存

环境变量 `GGML_CUDA_ENABLE_UNIFIED_MEMORY=1` 可用于在 Linux 上启用统一内存。这允许 GPU VRAM 耗尽时换页到系统 RAM，而不是崩溃。

## HIP

这在 HIP 支持的 AMD GPU 上提供 GPU 加速。
确保已安装 ROCm。
你可以从你的 Linux 发行版包管理器下载，或从这里：[ROCm Quick Start (Linux)](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/tutorial/quick-start.html#rocm-install-quick)。

- 在 Linux 上用 `CMake`（假设一块 gfx1030 兼容的 AMD GPU）：
  ```bash
  HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -R)" \
      cmake -S . -B build -DGGML_HIP=ON -DGPU_TARGETS=gfx1030 -DCMAKE_BUILD_TYPE=Release \
      && cmake --build build --config Release -- -j 16
  ```

  注意：`GPU_TARGETS` 是可选的，省略它会为当前系统里的所有 GPU 构建代码。

  注意如果你遇到以下错误：
  ```
  clang: error: cannot find ROCm device library; provide its path via '--rocm-path' or '--rocm-device-lib-path', or pass '-nogpulib' to build without ROCm device library
  ```
  试着在 `HIP_PATH` 下搜索包含文件
  `oclc_abi_version_400.bc` 的目录。然后，把下面这段加到
  命令开头：`HIP_DEVICE_LIB_PATH=<directory-you-just-found>`，于是像：
  ```bash
  HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -p)" \
  HIP_DEVICE_LIB_PATH=<directory-you-just-found> \
      cmake -S . -B build -DGGML_HIP=ON -DGPU_TARGETS=gfx1030 -DCMAKE_BUILD_TYPE=Release \
      && cmake --build build -- -j 16
  ```

- 在 Windows 上用 `CMake`（用 x64 Native Tools Command Prompt for VS，假设一块 gfx1100 兼容的 AMD GPU）：
  ```bash
  set PATH=%HIP_PATH%\bin;%PATH%
  cmake -S . -B build -G Ninja -DGPU_TARGETS=gfx1100 -DGGML_HIP=ON -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Release
  cmake --build build
  ```
  必要时把 `GPU_TARGETS` 改成你想编译的 GPU 架构。上面的例子用 `gfx1100`，对应 Radeon RX 7900XTX/XT/GRE。目标列表可以在[这里](https://llvm.org/docs/AMDGPUUsage.html#processors)找到。
  用 `rocminfo | grep gfx | head -1 | awk '{print $2}'` 输出的最重要版本信息与处理器列表对照，找到你的 GPU 版本字符串，比如 `gfx1035` 映射到 `gfx1030`。


环境变量 [`HIP_VISIBLE_DEVICES`](https://rocm.docs.amd.com/en/latest/understand/gpu_isolation.html#hip-visible-devices) 可用于指定用哪块（些）GPU。
如果你的 GPU 没有官方支持，你可以把环境变量 [`HSA_OVERRIDE_GFX_VERSION`] 设为一个相近的 GPU，比如 RDNA2（gfx1030、gfx1031 或 gfx1035）上用 10.3.0，RDNA3 上用 11.0.0。注意 [`HSA_OVERRIDE_GFX_VERSION`] [在 Windows 上不受支持](https://github.com/ROCm/ROCm/issues/2654)。

### 统一内存

在 Linux 上，可以通过设环境变量 `GGML_CUDA_ENABLE_UNIFIED_MEMORY=1` 使用统一内存架构（UMA），在 CPU 与核显之间共享主存。不过这对非核显会损害性能（但让核显能用）。

## HRX

这经 HRX 运行时在 AMD RDNA3、RDNA3.5 与 RDNA4 GPU（gfx1100、gfx1101、gfx1102、gfx1103、gfx1150、gfx1151、gfx1152、gfx1200、gfx1201）上提供 GPU 加速。这个后端是实验性的。内核用 Loom 写成、在首次使用时为 GPU 编译，所以不需要 ROCm。

从 [hrx-system release](https://github.com/ROCm/hrx-system/releases/tag/v0.2.0) 源码构建并安装 HRX SDK v0.2.0：

```bash
curl -L https://github.com/ROCm/hrx-system/archive/refs/tags/v0.2.0.tar.gz | tar xz
cd hrx-system-0.2.0
python3 dev.py cmake setup
source .venv/bin/activate
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo -DBUILD_SHARED_LIBS=OFF -DIREE_ENABLE_WERROR_FLAG=OFF \
      -DLIBHRX_BUILD=ON -DLIBHRX_BUILD_HIP_BINDING=OFF -DLIBHRX_BUILD_PASSTHROUGH=OFF -DLIBHRX_BUILD_CTS=OFF
cmake --build build --target hrx hrx-info loomc_shared loom-link
cmake --install build --prefix /path/to/hrx-sdk --component HrxPublicDist
cmake --install build --prefix /path/to/hrx-sdk --component IREETool-loom-link
```

HRX 构建用 `loom-link` 把 Loom 内核转成 `.loomb` 文件。它在 SDK 的 `bin` 目录里找 `loom-link`。设 `GGML_HRX_LOOM_LINK` 可以用别的路径。

然后构建 llama.cpp：

```bash
cmake -B build -DGGML_HRX=ON -DCMAKE_PREFIX_PATH=/path/to/hrx-sdk
cmake --build build --config Release
```

设备命名为 `HRX0`、`HRX1`……。用 `--list-devices` 显示它们，用 `--device HRX0` 选一个。

这个版本的后端以 TinyStories-15M 为目标（`stories15M-q4_0.gguf`，llama.cpp 测试用的模型）。它只支持这些 op：

* `MUL_MAT`，Q4_0 权重与 F32 激活
* `SET_ROWS`、`CPY`、`DUP` 与 `CONT`（F32 到 F32 或 F16）以及 `FILL`（F32 与 F16）。llama.cpp 就地（in place）在 GPU 内存里的 KV 缓存与循环状态上运行这些 op。CPU 不能在那里运行它们。

所有其他 op 与类型跑在 CPU 上。

## Vulkan

### 给 Windows 用户：
**w64devkit**

下载并解压 [`w64devkit`](https://github.com/skeeto/w64devkit/releases)。

下载并用默认设置安装 [`Vulkan SDK`](https://vulkan.lunarg.com/sdk/home#windows)。

启动 `w64devkit.exe` 并运行以下命令来拷贝 Vulkan 依赖：
```sh
SDK_VERSION=1.3.283.0
cp /VulkanSDK/$SDK_VERSION/Bin/glslc.exe $W64DEVKIT_HOME/bin/
cp /VulkanSDK/$SDK_VERSION/Lib/vulkan-1.lib $W64DEVKIT_HOME/lib/
cp -r /VulkanSDK/$SDK_VERSION/Include/* $W64DEVKIT_HOME/include/
cat > $W64DEVKIT_HOME/lib/pkgconfig/vulkan.pc <<EOF
Name: Vulkan-Loader
Description: Vulkan Loader
Version: $SDK_VERSION
Libs: -lvulkan-1
EOF

```

切进 `llama.cpp` 目录并用 CMake 构建。
```sh
cmake -B build -DGGML_VULKAN=ON
cmake --build build --config Release
```

**Git Bash MINGW64**

下载并用默认设置安装 [`Git-SCM`](https://git-scm.com/downloads/win)

下载并安装 [`Visual Studio Community Edition`](https://visualstudio.microsoft.com/)，确保你选了 `C++`

下载并用默认设置安装 [`CMake`](https://cmake.org/download/)

下载并用默认设置安装 [`Vulkan SDK`](https://vulkan.lunarg.com/sdk/home#windows)。

进入你的 `llama.cpp` 目录，右键，选 `Open Git Bash Here`，然后运行以下命令

```
cmake -B build -DGGML_VULKAN=ON
cmake --build build --config Release
```

现在你可以用 `Vulkan` 在对话模式里加载模型了

```sh
build/bin/Release/llama-cli -m "[PATH TO MODEL]" -ngl 100 -c 16384 -t 10 -n -2
```

**MSYS2**

安装 [MSYS2](https://www.msys2.org/)，然后在 UCRT 终端里运行以下命令安装依赖。
```sh
pacman -S git \
    mingw-w64-ucrt-x86_64-gcc \
    mingw-w64-ucrt-x86_64-cmake \
    mingw-w64-ucrt-x86_64-vulkan-devel \
    mingw-w64-ucrt-x86_64-shaderc \
    mingw-w64-ucrt-x86_64-spirv-headers
```

切进 `llama.cpp` 目录并用 CMake 构建。
```sh
cmake -B build -DGGML_VULKAN=ON
cmake --build build --config Release
```

### 给 Docker 用户：

你不需要安装 Vulkan SDK。它会装在容器里。

```sh
# 构建镜像
docker build -t llama-cpp-vulkan --target light -f .devops/vulkan.Dockerfile .

# 然后使用它：
docker run -it --rm -v "$(pwd):/app:Z" --device /dev/dri/renderD128:/dev/dri/renderD128 --device /dev/dri/card1:/dev/dri/card1 llama-cpp-vulkan -m "/app/models/YOUR_MODEL_FILE" -p "Building a website can be done in 10 simple steps:" -n 400 -e -ngl 33
```

### 给 Linux 用户：

#### 用 LunarG Vulkan SDK

首先，按官方 LunarG 说明在 [Getting Started with the Linux Tarball Vulkan SDK](https://vulkan.lunarg.com/doc/sdk/latest/linux/getting_started.html) 指南里安装与设置 Vulkan SDK。

> [!IMPORTANT]
> 完成第一步后，确保你在当前终端会话里对 Vulkan SDK 内的 `setup_env.sh` 文件用了 `source` 命令。否则构建不会工作。另外，如果你关掉了终端，打算再构建就必须重做这一步。不过有办法让它持久化。相关信息见第一步里链接的 Vulkan SDK 指南。

#### 用系统包

在 Debian / Ubuntu 上，你可以用以下命令安装所需依赖：
```sh
sudo apt-get install libvulkan-dev glslc spirv-headers
```

SPIRV-Headers（`spirv/unified1/spirv.hpp`）是 Vulkan 后端所需的，而且**并不**总是随 Vulkan loader 开发包一起拉进来。其他发行版用诸如 `spirv-headers`（Ubuntu / Debian / Arch）或 `spirv-headers-devel`（Fedora / openSUSE）的名字。在 Windows 上，LunarG Vulkan SDK 的 `Include` 目录已经包含这些头文件。

#### 通用步骤

其次，确认你已按顺序走完所有 SDK 安装/设置步骤后，用这条命令在继续之前确认：
```bash
vulkaninfo
```

然后，假设你已经 `cd` 进了 llama.cpp 文件夹、且 `vulkaninfo` 运行没有错误，你就可以用下面的 CMake 命令继续构建 llama.cpp：
```bash
cmake -B build -DGGML_VULKAN=1
cmake --build build --config Release
```

最后，构建完成后，你应该能做出这样的事：
```bash
# 测试输出二进制
# "-ngl 99" 对大多数（如果不是全部）模型应把全部层 offload 到 GPU。
./build/bin/llama-cli -m "PATH_TO_MODEL" -p "Hi you how are you" -ngl 99

# 你应该在输出里看到 ggml_vulkan 检测到了你的 GPU。例如：
# ggml_vulkan: Using Intel(R) Graphics (ADL GT2) | uma: 1 | fp16: 1 | warp size: 32
```

### 给 Mac 用户：

一般地，按 LunarG 的 [Getting Started with the MacOS Vulkan SDK](https://vulkan.lunarg.com/doc/sdk/latest/mac/getting_started.html) 指南安装与设置 Vulkan SDK。macOS 上有两种 Vulkan 驱动，都实现了把 Vulkan 映射到 Metal 的翻译层。把 `VK_ICD_FILENAMES` 环境变量指向各自的 ICD JSON 文件就可以热切换。

LunarG Vulkan SDK 安装期间勾选 "KosmicKrisp"。

安装后为 LunarG Vulkan SDK 设置环境变量（也可以加进你的 shell profile 以求持久）：
```bash
source /path/to/vulkan-sdk/setup-env.sh
```

#### 用 MoltenVK

MoltenVK 是 macOS 上随 LunarG Vulkan SDK 安装的默认 Vulkan 驱动，所以你可以照用上面的环境变量设置。

#### 用 KosmicKrisp

为 KosmicKrisp 覆盖环境变量：
```bash
export VK_ICD_FILENAMES=$VULKAN_SDK/share/vulkan/icd.d/libkosmickrisp_icd.json
export VK_DRIVER_FILES=$VULKAN_SDK/share/vulkan/icd.d/libkosmickrisp_icd.json
```

#### 构建

这是与[上面](#通用步骤)说明唯一不同的一步。
```bash
cmake -B build -DGGML_VULKAN=1 -DGGML_METAL=OFF
cmake --build build --config Release
```

## CANN
这用你 Ascend NPU 的 AI 核心提供 NPU 加速。而 [CANN](https://www.hiascend.com/en/software/cann) 是一组分层的 API，帮你基于 Ascend NPU 快速构建 AI 应用与服务。

关于 Ascend NPU 的更多信息在 [Ascend Community](https://www.hiascend.com/en/)。

确保已安装 CANN toolkit。你可以从这里下载：[CANN Toolkit](https://www.hiascend.com/developer/download/community/result?module=cann)

进入 `llama.cpp` 目录并用 CMake 构建。
```bash
cmake -B build -DGGML_CANN=on -DCMAKE_BUILD_TYPE=release
cmake --build build --config release
```

你可以用以下命令测试：

```bash
./build/bin/llama-cli -m PATH_TO_MODEL -p "Building a website can be done in 10 steps:" -ngl 32
```

如果屏幕上输出以下信息，你正在用带 CANN 后端的 `llama.cpp`：
```bash
llm_load_tensors:       CANN model buffer size = 13313.00 MiB
llama_init_from_model:       CANN compute buffer size =  1260.81 MiB
```

详细信息，比如模型/设备支持、CANN 安装，请看 [llama.cpp for CANN](../../docs/backend/CANN.md)。

## ZenDNN

ZenDNN 为 AMD EPYC™ CPU 提供优化的深度学习原语。它加速推理工作负载的矩阵乘法操作。

### 编译

- 在 Linux 上用 `CMake`（自动构建）：

    ```bash
    cmake -B build -DGGML_ZENDNN=ON
    cmake --build build --config Release
    ```

    第一次构建会自动下载并构建 ZenDNN，可能花 5-10 分钟。之后的构建会快得多。

- 在 `CMake` 上配自定义的 ZenDNN 安装：

    ```bash
    cmake -B build -DGGML_ZENDNN=ON -DZENDNN_ROOT=/path/to/zendnn/install
    cmake --build build --config Release
    ```

### 测试

你可以用以下命令测试：

```bash
./build/bin/llama-cli -m PATH_TO_MODEL -p "Building a website can be done in 10 steps:" -n 50
```

硬件支持、设置说明与性能优化的详细信息，请看 [llama.cpp for ZenDNN](../../docs/backend/ZenDNN.md)。

## Arm® KleidiAI™
KleidiAI 提供 ggml CPU 后端使用的优化 Arm CPU 微内核。构建时启用它让这些内核可用；它不强迫每个操作都用 KleidiAI。运行时，llama.cpp 从检测到的 CPU 特性、张量类型、操作形状与活跃后端优先级里选出最佳兼容的 CPU 内核。

支持的目标：

| 平台 | 支持的 ABI / 架构 | 备注 |
| --- | --- | --- |
| Linux | AArch64 / arm64 | 运行时 CPU 特性检测是自动的。 |
| Android | `arm64-v8a` | 用下面的 Android NDK 命令做可移植构建。 |
| Apple | arm64 | 运行时 CPU 特性检测是自动的。非流式 SVE 向量长度被当作不可用。 |
| Windows | arm64 | 运行时 CPU 特性检测是自动的。SMCU 计数在被验证出检测路径之前被当作未知。 |

`GGML_CPU_KLEIDIAI=ON` 只对 AArch64/arm64 构建有效。不要为 x86、32 位 Arm 或 `arm64-v8a` 之外的 Android ABI 启用它。

### 原生 AArch64/arm64 构建

从 llama.cpp 源码目录：

```bash
cmake -S . -B build -DGGML_CPU_KLEIDIAI=ON
cmake --build build --config Release
```

### Android arm64-v8a NDK 构建

把 `ANDROID_NDK` 设为 Android NDK 根目录，然后从 llama.cpp 源码目录运行以下命令。这条命令配置一个启用了 KleidiAI 的可移植 Android `arm64-v8a` 构建，并避开不属于 NDK 稳定原生 API 集合的 Android 依赖。

```bash
cmake -S . -B build-android \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE="$ANDROID_NDK/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-28 \
  -DGGML_CPU_KLEIDIAI=ON \
  -DGGML_NATIVE=OFF \
  -DGGML_OPENMP=OFF \
  -DGGML_LLAMAFILE=OFF \
  -DLLAMA_OPENSSL=OFF
cmake --build build-android --config Release --parallel
cmake --install build-android --prefix {install-dir} --config Release
```

重要的 Android 选项：

- `GGML_CPU_KLEIDIAI=ON` 为 Android `arm64-v8a` 启用 KleidiAI。
- 交叉编译必须 `GGML_NATIVE=OFF`，因为构建主机 CPU 不是 Android 目标 CPU。
- `GGML_OPENMP=OFF` 避免给这个 NDK 命令行构建添加 OpenMP 运行时依赖。
- `GGML_LLAMAFILE=OFF` 避开 llamafile 后端，它在 Android 上不受支持。
- `LLAMA_OPENSSL=OFF` 避免依赖 OpenSSL，它不属于 Android NDK 稳定原生 API 集合。

`examples/llama.android` 下的 Android Studio 项目为 `arm64-v8a` 自动启用 KleidiAI。Android 上命令行的 `arm64-v8a` CMake 构建要显式传 `-DGGML_CPU_KLEIDIAI=ON`。

诸如 `-march=armv8.7a` 这样的全局 -march flag 对可移植的 Android `arm64-v8a` 构建不是必需的。全局 `-march` flag 抬高通用代码的基线指令集。不需要手动做架构特定的源码选择；llama.cpp 在运行时选兼容的 KleidiAI 内核。KleidiAI 库内部的 CMake 为每个特定内核处理 -march flag。

### 验证构建

运行一个已安装的或树内的二进制：

```bash
./build/bin/llama-cli -m PATH_TO_MODEL -p "What is a car?"
```

如果 KleidiAI 启用了，输出包含类似这样的一行：

```
load_tensors: CPU_KLEIDIAI model buffer size =  3474.00 MiB
```

这确认模型有张量是通过 KleidiAI CPU 缓冲区分配的。它不能证明每个操作、或任何特定的 SME 家族操作用了 KleidiAI 微内核。运行时的 CPU 特性、张量类型、操作形状与后端优先级仍然控制分派。

取决于构建目标，另一个后端可能比 CPU 后端优先级更高。想让某次运行强制用 CPU，就在构建时关掉更高优先级的后端，比如 `-DGGML_METAL=OFF`，或在受支持的地方用运行时设备选项比如 `--device none`。

### 运行时 dispatch

KleidiAI 微内核使用 Arm CPU 特性，比如 dotprod、i8mm、SVE 与 SME/SME2。构建时配置让内核可用。运行时 dispatch 为检测到的 CPU 与操作选出兼容的内核。更老或低特性的 CPU 自动回落到兼容内核。

KleidiAI 为 F32 与常见量化格式加速选定的 `GGML_OP_MUL_MAT` 路径。确切覆盖取决于打包的 KleidiAI 版本与 llama.cpp 运行时选择器，所以不支持的张量类型、不支持的操作形状、或更高优先级的后端可能绕过 KleidiAI——即使 CPU 支持所需的 Arm 特性。这也是为什么模型可能在具备 SME 能力的硬件上不使用 SME 家族内核。

当前 llama.cpp 的 KleidiAI SVE 选择器只在运行时 SVE 向量长度确知为 QK8_0 字节（目前是 32 字节）时才启用 SVE 内核。Linux 与 Android 在运行时查询这一点。Apple 把 SVE 能力与用户态非流式 SVE 可用性分开报告，所以 llama.cpp 在那里把 SVE 向量长度当作未知。Windows 暴露 SVE 特性是否存在、但不暴露这个选择器用的运行时 SVE 向量长度，所以那个值也被当作未知。Windows arm64 还把 SMCU 计数当作未知，直到一个检测机制被验证。

可用的 SME 家族内核集合取决于打包的 KleidiAI 版本与检测到的 CPU 能力。生产配置不需要任何 KleidiAI 运行时环境变量。

### 诊断与调试覆盖

KleidiAI 运行时环境变量是诊断/调试覆盖，不是生产配置。正常使用时让它们保持未设置。

`GGML_KLEIDIAI_SME` 控制 SME 家族内核选择，并覆盖分配给选定量化 SME 家族内核的最大线程数：

- 未设置：用自动运行时检测。
- `0`：禁用 SME 家族内核。
- `<n> > 0`：启用兼容的 SME 家族内核，并允许量化 SME 家族内核至多 `<n>` 个线程。

在 Windows arm64 上，在自动 SMCU 计数检测被验证之前，用 `GGML_KLEIDIAI_SME=<n>` 作为 SME 线程数校准的临时诊断/调试覆盖。

如果 CPU 不支持某个打包内核所需的 SME 家族能力，那个内核被禁用，无论环境变量如何。

## OpenCL

这经 OpenCL 在较新的 Adreno GPU 上提供 GPU 加速。
OpenCL 后端的更多信息可以在 [OPENCL.md](../../docs/backend/OPENCL.md) 里找到。

### Android

假设 NDK 在 `$ANDROID_NDK` 里可用。首先，如果没有 OpenCL 头文件与 ICD loader 库，先安装它们，

```sh
mkdir -p ~/dev/llm
cd ~/dev/llm

git clone https://github.com/KhronosGroup/OpenCL-Headers && \
cd OpenCL-Headers && \
cp -r CL $ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/include

cd ~/dev/llm

git clone https://github.com/KhronosGroup/OpenCL-ICD-Loader && \
cd OpenCL-ICD-Loader && \
mkdir build_ndk && cd build_ndk && \
cmake .. -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DOPENCL_ICD_LOADER_HEADERS_DIR=$ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/include \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=24 \
  -DANDROID_STL=c++_shared && \
ninja && \
cp libOpenCL.so $ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64/sysroot/usr/lib/aarch64-linux-android
```

然后构建启用了 OpenCL 的 llama.cpp，

```sh
cd ~/dev/llm

git clone https://github.com/ggml-org/llama.cpp && \
cd llama.cpp && \
mkdir build-android && cd build-android

cmake .. -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-28 \
  -DBUILD_SHARED_LIBS=OFF \
  -DGGML_OPENCL=ON

ninja
```

### Windows Arm64

首先，如果没有 OpenCL 头文件与 ICD loader 库，先安装它们，

```powershell
mkdir -p ~/dev/llm

cd ~/dev/llm
git clone https://github.com/KhronosGroup/OpenCL-Headers && cd OpenCL-Headers
mkdir build && cd build
cmake .. -G Ninja `
  -DBUILD_TESTING=OFF `
  -DOPENCL_HEADERS_BUILD_TESTING=OFF `
  -DOPENCL_HEADERS_BUILD_CXX_TESTS=OFF `
  -DCMAKE_INSTALL_PREFIX="$HOME/dev/llm/opencl"
cmake --build . --target install

cd ~/dev/llm
git clone https://github.com/KhronosGroup/OpenCL-ICD-Loader && cd OpenCL-ICD-Loader
mkdir build && cd build
cmake .. -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_PREFIX_PATH="$HOME/dev/llm/opencl" `
  -DCMAKE_INSTALL_PREFIX="$HOME/dev/llm/opencl"
cmake --build . --target install
```

然后构建启用了 OpenCL 的 llama.cpp，

```powershell
cmake .. -G Ninja `
  -DCMAKE_TOOLCHAIN_FILE="$HOME/dev/llm/llama.cpp/cmake/arm64-windows-llvm.cmake" `
  -DCMAKE_BUILD_TYPE=Release `
  -DCMAKE_PREFIX_PATH="$HOME/dev/llm/opencl" `
  -DBUILD_SHARED_LIBS=OFF `
  -DGGML_OPENCL=ON
ninja
```

## Android

要阅读如何在 Android 上构建的文档，[点这里](../../docs/android.md)

## WebGPU

WebGPU 后端依赖 [Dawn](https://dawn.googlesource.com/dawn)。按[这里](https://dawn.googlesource.com/dawn/+/refs/heads/main/docs/quickstart-cmake.md)的说明在本地安装 Dawn，好让 llama.cpp 能用 CMake 找到它。当前实现与 Dawn commit `94c3c9c` 保持同步。

在 llama.cpp 目录里，用 CMake 构建：

```
cmake -B build -DGGML_WEBGPU=ON
cmake --build build --config Release
```

### 浏览器支持

WebGPU 允许从受支持的浏览器跨平台访问 GPU。我们利用 [Emscripten](https://emscripten.org/) 把 ggml 的 WebGPU 后端编译成 WebAssembly。Emscripten 还不正式支持 WebGPU 绑定，但 Dawn 目前维护着自己的 WebGPU 绑定，叫 emdawnwebgpu。

按[这里](https://dawn.googlesource.com/dawn/+/refs/heads/main/src/emdawnwebgpu/)的说明下载或构建 emdawnwebgpu 包（注意在本地构建 emdawnwebgpu 包可能更安全，这样它能与你上面安装的 Dawn 版本保持同步）。用 CMake 构建时，需要用 `EMDAWNWEBGPU_DIR` flag 设置 emdawnwebgpu 移植文件的路径。

## WASI

需要设置了 `WASI_SDK_PATH` 的 [wasi-sdk](https://github.com/WebAssembly/wasi-sdk) 34+。只有库能构建（`llama-common` 还不支持 WASI），所以把你的程序链接到它们上：

```bash
FLAGS="-msimd128 -D_WASI_EMULATED_SIGNAL -fwasm-exceptions -mllvm -wasm-use-legacy-eh=false"
cmake -B build-wasi -DCMAKE_TOOLCHAIN_FILE=$WASI_SDK_PATH/share/cmake/wasi-sdk-p2.cmake \
    -DCMAKE_C_FLAGS="$FLAGS" -DCMAKE_CXX_FLAGS="$FLAGS" -DCMAKE_HAVE_LIBC_PTHREAD=1 \
    -DBUILD_SHARED_LIBS=OFF -DGGML_NATIVE=OFF -DGGML_OPENMP=OFF -DLLAMA_BUILD_COMMON=OFF
cmake --build build-wasi --target llama

$WASI_SDK_PATH/bin/clang++ --target=wasm32-wasip3 -O3 $FLAGS -I include -I ggml/include examples/simple/simple.cpp \
    build-wasi/src/libllama.a build-wasi/ggml/src/libggml*.a -lunwind -ldl -Wl,-z,stack-size=8388608 -o llama-simple.wasm
wasmtime run -W exceptions=y --dir models llama-simple.wasm -m models/model.gguf "Hello"
```

### wasi:webgpu

WebGPU 后端可以经 [wasi-webgpu-headers](https://github.com/wasi-gfx/wasi-webgpu-headers)（连同其子模块）与 Dawn 的 `dawn-headers` release 面向 [wasi:webgpu](https://github.com/WebAssembly/wasi-webgpu)。把 `Dawn_DIR` 指向一个目录，它含有 `DawnConfig.cmake`、且两者在它旁边：

```cmake
set(_wasi_webgpu "${CMAKE_CURRENT_LIST_DIR}/wasi-webgpu-headers")
add_library(dawn::webgpu_dawn INTERFACE IMPORTED)
set_target_properties(dawn::webgpu_dawn PROPERTIES
    INTERFACE_SOURCES "${_wasi_webgpu}/webgpu.c;${_wasi_webgpu}/async_futures.c;${_wasi_webgpu}/imports.c;${_wasi_webgpu}/imports_component_type.o"
    INTERFACE_INCLUDE_DIRECTORIES "${CMAKE_CURRENT_LIST_DIR}/dawn-headers/include/webgpu_upstream;${_wasi_webgpu}")
```

然后像上面那样构建，但配置时用 `wasi-sdk-p3.cmake` / `--target=wasm32-wasip3`、`-DGGML_WEBGPU=ON -DDawn_DIR=...`，链接时加上 `build-wasi/ggml/src/ggml-webgpu/libggml-webgpu.a`。更完整的例子见 `.github/workflows/build-wasi.yml`。

## IBM Z 与 LinuxONE

要阅读如何在 IBM Z 与 LinuxONE 上构建的文档，[点这里](../../docs/build-s390x.md)

## OpenVINO

[OpenVINO](https://docs.openvino.ai/) 是一个用于优化与部署高性能 AI 推理的开源工具包，专为 Intel 硬件（CPU、GPU 与 NPU）设计。

在你想做以下事情时使用这个后端：

- 用一个运行时跨 Intel CPU、GPU 与 NPU 加速执行，运行时在运行期间用 `GGML_OPENVINO_DEVICE` 选择。OpenVINO 是唯一支持 Intel NPU 的后端。
- 让运行时重打包权重：GGUF 量化权重会被重打包、或在需要时重新量化，以匹配 OpenVINO 优化的低位宽内核。

构建说明与使用例子请看 [OPENVINO.md](../../docs/backend/OPENVINO.md)。

## Hexagon

目标特定的构建与运行信息看 [README.md](../../docs/backend/snapdragon/README.md)。

---
## 关于 GPU 加速后端的说明

即使用 `-ngl 0` 选项，GPU 仍可能被用来加速计算的一部分。你可以用 `--device none` 完全禁用 GPU 加速。

多数情况下，可能同时构建并使用多个后端。例如，你可以用 CMake 的 `-DGGML_CUDA=ON -DGGML_VULKAN=ON` 选项构建同时支持 CUDA 与 Vulkan 的 llama.cpp。运行时，你可以用 `--device` 选项指定用哪些后端设备。想看可用设备的列表，用 `--list-devices` 选项。

后端可以构建成动态库、在运行时动态加载。这允许你在带不同 GPU 的不同机器上使用同一个 llama.cpp 二进制。要启用这个特性，构建时使用 `GGML_BACKEND_DL` 选项。