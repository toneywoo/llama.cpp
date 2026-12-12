> 译自 [docs/install.md](../../docs/install.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 安装预构建的 llama.cpp

| 安装途径 | Windows | Mac | Linux |
|-------------|---------|------|-------|
| conda-forge | ✅ | ✅ | ✅ |
| Winget | ✅ | | |
| Homebrew | | ✅ | ✅ |
| MacPorts | | ✅ | |
| Nix | | ✅ | ✅ |

## conda-forge（Windows、Mac 与 Linux）

conda-forge 提供以下构建：
 - CUDA（Windows 与 Linux）
 - Vulkan（Windows 与 Linux）
 - Apple Metal（macOS）

```sh
conda install -c conda-forge llama.cpp
```

```sh
mamba install -c conda-forge llama.cpp
```

```sh
# 项目内安装
pixi add llama.cpp

# 全局安装
pixi global install llama.cpp
```

这个发行版在 [`conda-forge/llama.cpp-feedstock`](https://github.com/conda-forge/llama.cpp-feedstock/) 上维护。

遇到任何问题，请在[它的 issue tracker](https://github.com/conda-forge/llama.cpp-feedstock/issues)上开一个 issue。

## Winget（Windows）

```sh
winget install llama.cpp
```

这个包随新的 `llama.cpp` 发行版自动更新。更多信息：https://github.com/ggml-org/llama.cpp/issues/8188

## Homebrew（Mac 与 Linux）

```sh
brew install llama.cpp
```

这个 formula 随新的 `llama.cpp` 发行版自动更新。更多信息：https://github.com/ggml-org/llama.cpp/discussions/7668

## MacPorts（Mac）

```sh
sudo port install llama.cpp
```

另见：https://ports.macports.org/port/llama.cpp/details/

## Nix（Mac 与 Linux）

```sh
nix profile install nixpkgs#llama-cpp
```

用于启用了 flake 的安装。

或者

```sh
nix-env --file '<nixpkgs>' --install --attr llama-cpp
```

用于未启用 flake 的安装。

这个表达式在 [nixpkgs 仓库](https://github.com/NixOS/nixpkgs/blob/nixos-24.05/pkgs/by-name/ll/llama-cpp/package.nix#L164)里自动更新。