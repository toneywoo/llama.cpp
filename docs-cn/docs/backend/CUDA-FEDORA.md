> 译自 [docs/backend/CUDA-FEDORA.md](../../../docs/backend/CUDA-FEDORA.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 在 Fedora 上设置 CUDA

本指南在 toolbox 容器中设置 [Nvidia CUDA](https://docs.nvidia.com/cuda/)。适用于：

- [Fedora Workstation](https://fedoraproject.org/workstation/)
- [Atomic Desktops for Fedora](https://fedoraproject.org/atomic-desktops/)
- [Fedora Spins](https://fedoraproject.org/spins)
- [其他发行版](https://containertoolbx.org/distros/)，包括 `Red Hat Enterprise Linux >= 8.5`、`Arch Linux` 与 `Ubuntu`。

## 目录

- [先决条件](#先决条件)
- [使用 Fedora 41 CUDA 仓库](#使用-fedora-41-cuda-仓库)
- [创建 Fedora Toolbox 环境](#创建-fedora-toolbox-环境)
- [安装必要的开发工具](#安装必要的开发工具)
- [添加 CUDA 仓库](#添加-cuda-仓库)
- [安装 Nvidia 驱动库](#安装-nvidia-驱动库)
- [安装 CUDA 元包](#安装-cuda-元包)
- [配置环境](#配置环境)
- [验证安装](#验证安装)
- [结语](#结语)
- [故障排除](#故障排除)
- [补充说明](#补充说明)
- [参考资料](#参考资料)

## 先决条件

- **宿主机已安装 Toolbox** `Fedora Silverblue` 与 `Fedora Workstation` 都默认带有 toolbox，其他发行版可能需要安装 [toolbox 包](https://containertoolbx.org/install/)。
- **宿主机已安装 NVIDIA 驱动与显卡（推荐）** 要运行 CUDA 程序（比如 `llama.cpp`），宿主机需要配置好以访问你的 NVIDIA 硬件。Fedora 宿主机可以使用 [RPM Fusion 仓库](https://rpmfusion.org/Howto/NVIDIA)。
- **互联网连接**，用于下载软件包。

### 使用 Fedora 41 CUDA 仓库

最新的发行版本是 41。

- [Fedora 41 CUDA 仓库](https://developer.download.nvidia.com/compute/cuda/repos/fedora41/x86_64/)

**注意：** 我们推荐使用 toolbox 环境，以避免与系统产生冲突。

## 创建 Fedora Toolbox 环境

本指南以 Fedora 宿主机为主，但稍作调整也适用于其他宿主机。使用 Fedora Toolbox 让我们能在不影响宿主系统的情况下安装必要的软件包。

**注意：** Toolbox 也可用于其他系统；即使没有 Toolbox，也可以用 Podman 或 Docker。

1. **创建 Fedora 41 Toolbox：**

   ```bash
   toolbox create --image registry.fedoraproject.org/fedora-toolbox:41 --container fedora-toolbox-41-cuda
   ```

2. **进入 Toolbox：**

   ```bash
   toolbox enter --container fedora-toolbox-41-cuda
   ```

   在 toolbox 内部，你拥有 root 权限，可以在不影响宿主系统的情况下安装软件包。

## 安装必要的开发工具

1. **同步 DNF 包管理器：**

   ```bash
   sudo dnf distro-sync
   ```

2. **安装默认文本编辑器 Vim（可选）：**

   ```bash
   sudo dnf install vim-default-editor --allowerasing
   ```

   `--allowerasing` 参数允许移除有冲突的 `nano-default-editor` 包。

3. **安装开发工具与库：**

   ```bash
   sudo dnf install @c-development @development-tools cmake
   ```

   这会安装编译软件所需的必要包，包括 `gcc`、`make` 与其他开发头文件。

## 添加 CUDA 仓库

把 NVIDIA CUDA 仓库添加到你的 DNF 配置：

```bash
sudo dnf config-manager addrepo --from-repofile=https://developer.download.nvidia.com/compute/cuda/repos/fedora41/x86_64/cuda-fedora41.repo
```

添加仓库后，再次同步包管理器：

```bash
sudo dnf distro-sync
```

## 安装 Nvidia 驱动库

首先，需要检测宿主机是否把 [NVIDIA 驱动库提供进了 toolbox](https://github.com/containers/toolbox/blob/main/src/pkg/nvidia/nvidia.go)：

```bash
ls -la /usr/lib64/libcuda.so.1
```

### 如果 *`libcuda.so.1`* 缺失：

```
ls: cannot access '/usr/lib64/libcuda.so.1': No such file or directory
```

**说明：**
宿主机没有提供 CUDA 驱动，**现在就安装它们：**

#### 在客户容器（Guest）里安装 Nvidia 驱动库：

```bash
sudo dnf install nvidia-driver-cuda nvidia-driver-libs nvidia-driver-cuda-libs nvidia-persistenced
```

### 如果 *`libcuda.so.1`* 存在：

```
lrwxrwxrwx. 1 root root 21 Mar 24 11:26 /usr/lib64/libcuda.so.1 -> libcuda.so.570.133.07
```

**说明：**
宿主机正在提供 CUDA 驱动，**我们需要相应地更新客户容器的 RPM 数据库：**

#### 更新 Toolbox 的 RPM 数据库以纳入宿主机提供的库：

注意：我们并不会真正安装这些库，只是更新数据库，让客户系统知道它们由宿主机提供。

##### 1. 下载宿主机 RPM 提供的 `nvidia-` 组件（连同依赖）

```bash
sudo dnf download --destdir=/tmp/nvidia-driver-libs --resolve --arch x86_64 nvidia-driver-cuda nvidia-driver-libs nvidia-driver-cuda-libs nvidia-persistenced
```

##### 2. 更新 RPM 数据库，假装这些包已被安装。

```bash
sudo rpm --install --verbose --hash --justdb /tmp/nvidia-driver-libs/*
```

**注意：**

- `--justdb` 选项只更新 RPM 数据库，不会改动文件系统的其他部分。

##### 检查 RPM 数据库是否已正确更新：

**注意：** 这与 *`libcuda.so.1`* 缺失时*"在客户容器（Guest）里安装 Nvidia 驱动库"*用的是同一条命令。

```bash
sudo dnf install nvidia-driver-cuda nvidia-driver-libs nvidia-driver-cuda-libs nvidia-persistenced
```

*（这一次它什么都不会安装，因为数据库认为这些包已经装好了）*

```
Updating and loading repositories:
Repositories loaded.
Package "nvidia-driver-cuda-3:570.124.06-1.fc41.x86_64" is already installed.
Package "nvidia-driver-libs-3:570.124.06-1.fc41.x86_64" is already installed.
Package "nvidia-driver-cuda-libs-3:570.124.06-1.fc41.x86_64" is already installed.
Package "nvidia-persistenced-3:570.124.06-1.fc41.x86_64" is already installed.

Nothing to do.
```

## 安装 CUDA 元包

驱动库装好之后，接着安装 CUDA：

```bash
sudo dnf install cuda
```

这会安装 CUDA 工具包及其相关包。

## 配置环境

要使用 CUDA，把它的二进制目录加进系统的 `PATH`。

1. **创建 profile 脚本：**

   ```bash
   sudo sh -c 'echo "export PATH=\$PATH:/usr/local/cuda/bin" >> /etc/profile.d/cuda.sh'
   ```

   **说明：**

   - 我们把它加到 `/etc/profile.d/`，因为 `/etc/` 目录是这个容器独有的，不与其他容器或宿主系统共享。
   - `$PATH` 前面的反斜杠 `\` 确保变量能正确写入脚本。

2. **让脚本可执行：**

   ```bash
   sudo chmod +x /etc/profile.d/cuda.sh
   ```

3. **加载脚本以更新你的环境：**

   ```bash
   source /etc/profile.d/cuda.sh
   ```

   **注意：** 这条命令用新的 `PATH` 更新你当前的 shell 会话。`/etc/profile.d/cuda.sh` 脚本则确保 CUDA 二进制在之后的所有会话中都位于 `PATH` 里。

## 验证安装

要确认 CUDA 已正确安装与配置，检查 NVIDIA CUDA 编译器（`nvcc`）的版本：

```bash
nvcc --version
```

你应该看到类似这样的输出：

```
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2025 NVIDIA Corporation
Built on Fri_Feb_21_20:23:50_PST_2025
Cuda compilation tools, release 12.8, V12.8.93
Build cuda_12.8.r12.8/compiler.35583870_0
```

这段输出确认 CUDA 编译器可以访问，并显示已安装的版本。

## 结语

你已经成功地在 Fedora 的 toolbox 环境里、借助 Fedora 41 CUDA 仓库设置好了 CUDA。通过手动更新 RPM 数据库并配置环境，你可以在不影响宿主系统的情况下开发 CUDA 应用。

## 故障排除

- **安装失败：**

  - 如果安装过程中遇到报错，仔细阅读错误消息。它们往往指向冲突文件或缺失的依赖。
  - 手动安装 RPM 时，可以用 `rpm` 的 `--excludepath` 选项排除冲突文件。

- **重启容器：**

  - 有时 NVIDIA 驱动宿主直通可能出 bug（比如缺了某个共享库）。重启容器也许能解决这个问题：

  ```bash
  # 在宿主系统上
  podman container restart --all
  ```

- **环境变量未设置：**
  - 如果安装后找不到 `nvcc`，确认 `/usr/local/cuda/bin` 在你的 `PATH` 里。
  - 运行 `echo $PATH` 检查该路径是否包含在内。
  - 重新加载 profile 脚本，或开一个新的终端会话。

## 补充说明

- **日后更新 CUDA：**

  - 留意 NVIDIA 官方仓库中对应你的 Fedora 版本的更新。
  - 当有更新的仓库可用时，相应调整你的 `dnf` 配置。

- **构建 `llama.cpp`：**

  - CUDA 装好后，你可以按照这份 [llama.cpp 构建设置说明](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)用 CUDA 支持编译它。
  - 确保构建配置里正确设置了所有 CUDA 特定的构建 flag 或路径。

- **使用 Toolbox 环境：**
  - toolbox 环境与宿主系统隔离，有助于避免冲突。
  - 记住 toolbox 内的系统文件与配置和宿主是分开的。默认情况下，用户的 home 目录在宿主与 toolbox 之间共享。

---

**免责声明：** 手动安装与修改系统包可能导致容器不稳定。以上步骤仅作指引，可能需要根据你的具体系统配置调整。在做重大系统变更之前务必备份重要数据，尤其是你的 home 文件夹是可写的、且与 toolbox 共享。

**致谢：** 特别感谢 Fedora 社区与 NVIDIA 文档提供了帮助编写本指南的资源。

## 参考资料

- [Fedora Toolbox 文档](https://docs.fedoraproject.org/en-US/fedora-silverblue/toolbox/)
- [NVIDIA CUDA 安装指南](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
- [Podman 文档](https://podman.io/get-started)

---