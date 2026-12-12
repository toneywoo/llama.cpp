> 译自 [docs/docker.md](../../docs/docker.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Docker

## 先决条件

- 你的系统上必须已安装并运行 Docker。
- 创建一个文件夹用来存放较大的模型与中间文件（例如 /llama/models）。

## 镜像

本项目有三个 Docker 镜像可用：

1. `ghcr.io/ggml-org/llama.cpp:full`：这个镜像既包含 `llama-cli` 与 `llama-completion` 可执行文件，也包含把 LLaMA 模型转换成 ggml、再转换成 4-bit 量化的工具。（平台：`linux/amd64`、`linux/arm64`、`linux/s390x`）
2. `ghcr.io/ggml-org/llama.cpp:light`：这个镜像只包含 `llama-cli` 与 `llama-completion` 可执行文件。（平台：`linux/amd64`、`linux/arm64`、`linux/s390x`）
3. `ghcr.io/ggml-org/llama.cpp:server`：这个镜像只包含 `llama-server` 可执行文件。（平台：`linux/amd64`、`linux/arm64`、`linux/s390x`）

此外还有与上面类似的以下镜像：

- `ghcr.io/ggml-org/llama.cpp:full-cuda`：与 `full` 相同，但用 CUDA 12 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:full-cuda13`：与 `full` 相同，但用 CUDA 13 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:light-cuda`：与 `light` 相同，但用 CUDA 12 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:light-cuda13`：与 `light` 相同，但用 CUDA 13 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:server-cuda`：与 `server` 相同，但用 CUDA 12 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:server-cuda13`：与 `server` 相同，但用 CUDA 13 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:full-rocm`：与 `full` 相同，但用 ROCm 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:light-rocm`：与 `light` 相同，但用 ROCm 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:server-rocm`：与 `server` 相同，但用 ROCm 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:full-musa`：与 `full` 相同，但用 MUSA 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:light-musa`：与 `light` 相同，但用 MUSA 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:server-musa`：与 `server` 相同，但用 MUSA 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:full-intel`：与 `full` 相同，但用 SYCL 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:light-intel`：与 `light` 相同，但用 SYCL 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:server-intel`：与 `server` 相同，但用 SYCL 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:full-vulkan`：与 `full` 相同，但用 Vulkan 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:light-vulkan`：与 `light` 相同，但用 Vulkan 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:server-vulkan`：与 `server` 相同，但用 Vulkan 支持编译。（平台：`linux/amd64`、`linux/arm64`）
- `ghcr.io/ggml-org/llama.cpp:full-openvino`：与 `full` 相同，但用 OpenVino 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:light-openvino`：与 `light` 相同，但用 OpenVino 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:server-openvino`：与 `server` 相同，但用 OpenVino 支持编译。（平台：`linux/amd64`）
- `ghcr.io/ggml-org/llama.cpp:full-s390x`：与 `full` 完全相同，是 `s390x` 平台的别名。（平台：`linux/s390x`）
- `ghcr.io/ggml-org/llama.cpp:light-s390x`：与 `light` 完全相同，是 `s390x` 平台的别名。（平台：`linux/s390x`）
- `ghcr.io/ggml-org/llama.cpp:server-s390x`：与 `server` 完全相同，是 `s390x` 平台的别名。（平台：`linux/s390x`）

这些启用 GPU 的镜像目前除构建之外并未经过 CI 测试。它们的构建与 [.devops/](../../.devops/) 中定义的 Dockerfile 以及 [.github/workflows/docker.yml](../../.github/workflows/docker.yml) 中定义的 GitHub Action 没有任何变体。如果你需要不同的设置（比如不同的 CUDA、ROCm 或 MUSA 库），目前只能自己在本地构建镜像。

## 用法

下载模型、把它们转换成 ggml 并做优化，最省事的办法是使用包含 full 镜像的 --all-in-one 命令。

把下面的 `/path/to/models` 替换为你实际下载模型的路径。

```bash
docker run -v /path/to/models:/models ghcr.io/ggml-org/llama.cpp:full --all-in-one "/models/" 7B
```

完成后，你就可以开始玩了！

```bash
docker run -v /path/to/models:/models ghcr.io/ggml-org/llama.cpp:full --run -m /models/7B/ggml-model-q4_0.gguf
docker run -v /path/to/models:/models ghcr.io/ggml-org/llama.cpp:full --run-legacy -m /models/32B/ggml-model-q8_0.gguf -no-cnv -p "Building a mobile app can be done in 15 steps:" -n 512
```

或者用 light 镜像：

```bash
docker run -v /path/to/models:/models --entrypoint /app/llama-cli ghcr.io/ggml-org/llama.cpp:light -m /models/7B/ggml-model-q4_0.gguf
docker run -v /path/to/models:/models --entrypoint /app/llama-completion ghcr.io/ggml-org/llama.cpp:light -m /models/32B/ggml-model-q8_0.gguf -no-cnv -p "Building a mobile app can be done in 15 steps:" -n 512
```

或者用 server 镜像：

```bash
docker run -v /path/to/models:/models -p 8080:8080 ghcr.io/ggml-org/llama.cpp:server -m /models/7B/ggml-model-q4_0.gguf --port 8080 --host 0.0.0.0 -n 512
```

在上面的例子里，`--entrypoint /app/llama-cli` 只是为了写清楚而指定的，你可以放心省略，因为它就是容器里的默认入口点。

## 带 CUDA 的 Docker

假定你已在 Linux 上正确安装了 [nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-container-toolkit)，或者正在使用启用 GPU 的云服务，那么 `cuBLAS` 应该能在容器内访问到。

## 在本地构建 Docker

```bash
docker build -t local/llama.cpp:full-cuda --target full -f .devops/cuda.Dockerfile .
docker build -t local/llama.cpp:light-cuda --target light -f .devops/cuda.Dockerfile .
docker build -t local/llama.cpp:server-cuda --target server -f .devops/cuda.Dockerfile .
```

根据容器宿主机支持的 CUDA 环境以及 GPU 架构，你可能想传入一些不同的 `ARGS`。

默认值是：

- `CUDA_VERSION` 设为 `12.8.1`
- `CUDA_DOCKER_ARCH` 设为 cmake 构建默认值，包含所有受支持的架构

构建出来的镜像与非 CUDA 的镜像基本相同：

1. `local/llama.cpp:full-cuda`：这个镜像既包含 `llama-cli` 与 `llama-completion` 可执行文件，也包含把 LLaMA 模型转换成 ggml、再转换成 4-bit 量化的工具。
2. `local/llama.cpp:light-cuda`：这个镜像只包含 `llama-cli` 与 `llama-completion` 可执行文件。
3. `local/llama.cpp:server-cuda`：这个镜像只包含 `llama-server` 可执行文件。

## 用法

本地构建之后，用法与非 CUDA 的例子类似，但你需要加上 `--gpus` 参数。你大概还想使用 `--n-gpu-layers` 参数。

```bash
docker run --gpus all -v /path/to/models:/models local/llama.cpp:full-cuda --run -m /models/7B/ggml-model-q4_0.gguf -p "Building a website can be done in 10 simple steps:" -n 512 --n-gpu-layers 1
docker run --gpus all -v /path/to/models:/models local/llama.cpp:light-cuda -m /models/7B/ggml-model-q4_0.gguf -p "Building a website can be done in 10 simple steps:" -n 512 --n-gpu-layers 1
docker run --gpus all -v /path/to/models:/models local/llama.cpp:server-cuda -m /models/7B/ggml-model-q4_0.gguf --port 8080 --host 0.0.0.0 -n 512 --n-gpu-layers 1
```

## 带 MUSA 的 Docker

假定你已在 Linux 上正确安装了 [mt-container-toolkit](https://developer.mthreads.com/musa/native)，那么 `muBLAS` 应该能在容器内访问到。

## 在本地构建 Docker

```bash
docker build -t local/llama.cpp:full-musa --target full -f .devops/musa.Dockerfile .
docker build -t local/llama.cpp:light-musa --target light -f .devops/musa.Dockerfile .
docker build -t local/llama.cpp:server-musa --target server -f .devops/musa.Dockerfile .
```

根据容器宿主机支持的 MUSA 环境以及 GPU 架构，你可能想传入一些不同的 `ARGS`。

默认值是：

- 基础镜像是 Moore Threads 镜像仓库的 MUSA 5.2.0 镜像

构建出来的镜像与非 MUSA 的镜像基本相同：

1. `local/llama.cpp:full-musa`：这个镜像既包含 `llama-cli` 与 `llama-completion` 可执行文件，也包含把 LLaMA 模型转换成 ggml、再转换成 4-bit 量化的工具。
2. `local/llama.cpp:light-musa`：这个镜像只包含 `llama-cli` 与 `llama-completion` 可执行文件。
3. `local/llama.cpp:server-musa`：这个镜像只包含 `llama-server` 可执行文件。

## 用法

本地构建之后，用法与非 MUSA 的例子类似，但你需要把 `mthreads` 设为默认的 Docker 运行时。可以在宿主机上执行 `(cd /usr/bin/musa && sudo ./docker setup $PWD)` 来做到，并通过执行 `docker info | grep mthreads` 验证更改。你大概还想使用 `--n-gpu-layers` 参数。

```bash
docker run -v /path/to/models:/models local/llama.cpp:full-musa --run -m /models/7B/ggml-model-q4_0.gguf -p "Building a website can be done in 10 simple steps:" -n 512 --n-gpu-layers 1
docker run -v /path/to/models:/models local/llama.cpp:light-musa -m /models/7B/ggml-model-q4_0.gguf -p "Building a website can be done in 10 simple steps:" -n 512 --n-gpu-layers 1
docker run -v /path/to/models:/models local/llama.cpp:server-musa -m /models/7B/ggml-model-q4_0.gguf --port 8080 --host 0.0.0.0 -n 512 --n-gpu-layers 1
```

## 带 SYCL 的 Docker

## 在本地构建 Docker

```bash
docker build -t local/llama.cpp:full-intel --target full -f .devops/intel.Dockerfile .
docker build -t local/llama.cpp:light-intel --target light -f .devops/intel.Dockerfile .
docker build -t local/llama.cpp:server-intel --target server -f .devops/intel.Dockerfile .
```

根据容器宿主机支持的 SYCL 环境以及 GPU 架构，你可能想传入一些不同的 `ARGS`。
可用的 `ARGS` 及其默认值参见 [.devops/intel.Dockerfile](../../.devops/intel.Dockerfile)。

构建出来的镜像与非 SYCL 的镜像基本相同：

1. `local/llama.cpp:full-intel`：这个镜像既包含 `llama-cli` 与 `llama-completion` 可执行文件，也包含把 LLaMA 模型转换成 ggml、再转换成 4-bit 量化的工具。
2. `local/llama.cpp:light-intel`：这个镜像只包含 `llama-cli` 与 `llama-completion` 可执行文件。
3. `local/llama.cpp:server-intel`：这个镜像只包含 `llama-server` 可执行文件。

## 用法

本地构建之后，用法与非 SYCL 的例子类似，但你需要加上 `--device` 参数。

```bash
# 首先，列出所有 DRI 显卡
ls -la /dev/dri
# 然后，挑选你要用的卡（这里例如 /dev/dri/card0）。
docker run --device /dev/dri/renderD128:/dev/dri/renderD128 --device /dev/dri/card0:/dev/dri/card0 -v /path/to/models:/models local/llama.cpp:full-intel -m /models/7B/ggml-model-q4_0.gguf -p "Building a website can be done in 10 simple steps:" -n 512 --n-gpu-layers 99
docker run --device /dev/dri/renderD128:/dev/dri/renderD128 --device /dev/dri/card0:/dev/dri/card0 -v /path/to/models:/models local/llama.cpp:light-intel -m /models/7B/ggml-model-q4_0.gguf -p "Building a website can be done in 10 simple steps:" -n 512 --n-gpu-layers 99
docker run --device /dev/dri/renderD128:/dev/dri/renderD128 --device /dev/dri/card0:/dev/dri/card0 -v /path/to/models:/models local/llama.cpp:server-intel -m /models/7B/ggml-model-q4_0.gguf --port 8080 --host 0.0.0.0 -n 512 --n-gpu-layers 99
```

*注意：*

- Docker 已在原生 Linux 上测试成功。WSL 支持尚未验证。
- 你可能需要在**宿主**机器上安装 Intel GPU 驱动（*详细信息请参考 [Linux 配置](../../docs/backend/SYCL.md#linux)*）。