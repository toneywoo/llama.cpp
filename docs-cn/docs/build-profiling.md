> 译自 [docs/build-profiling.md](../../docs/build-profiling.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

## 构建性能分析

本页是一份工作文档，用于分析当前的构建过程，并设法找出缩短构建时间的办法。

### 前置要求

性能分析脚本要求用 clang 作为编译工具链，同时要求已安装 ClangBuildAnalyzer。

Mac：

```console
brew install clang-build-analyzer
```

Linux：

```console
git clone https://github.com/aras-p/ClangBuildAnalyzer.git
cd ClangBuildAnalyzer
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
sudo cp build/ClangBuildAnalyzer /usr/local/bin/
```

Windows：安装 LLVM/clang 与 Ninja（比如通过 [LLVM 发布页面](https://github.com/llvm/llvm-project/releases)和 `winget install Ninja-build.Ninja`），然后按与 Linux 相同的方式构建 ClangBuildAnalyzer：

```console
git clone https://github.com/aras-p/ClangBuildAnalyzer.git
cd ClangBuildAnalyzer
cmake -B build -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

然后把 `ClangBuildAnalyzer\build` 加进 `PATH`。

### 用法

Mac/Linux：

```console
$ ./scripts/build-profile.sh
```

Windows：

```console
> .\scripts\build-profile.ps1
```

两者都接受 `--full`/`-Full`（包含 Server、Tools 与 Tests）以及任务数覆盖（`-jN` / `-Jobs N`）。

注意：在 Windows 上，`cmake` 默认使用 Visual Studio 生成器，它会无视 `CMAKE_C_COMPILER`/`CMAKE_CXX_COMPILER`，悄悄退回 MSVC。`build-profile.ps1` 传入了 `-G Ninja`，这样 clang 才会真正被使用；在 ARM64 上是必需的。

### Linux（Ubuntu 24.04）

环境：

- Clang:     18.1.3 (Ubuntu clang version 18.1.3 (1ubuntu1))
- libstdc++: GCC 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.1)
- Target:    x86_64-pc-linux-gnu

```console
+------------------------+-----+------------+------------+------------+
| Build                  | TUs | Frontend   | Backend    | Total      |
+------------------------+-----+------------+------------+------------+
| Minimal, master        | 249 |   468.2 s  |   270.3 s  |   738.5 s  |
| Minimal, with PCH      | 253 |   177.1 s  |   265.8 s  |   442.9 s  |
| Full,    master        | 396 |   811.0 s  |   692.2 s  | 1,503.2 s  |
| Full,    with PCH      | 405 |   380.0 s  |   664.7 s  | 1,044.7 s  |
| Full,    with PCH + UB | 264 |   357.7 s  |   635.7 s  |   993.4 s  |
+------------------------+-----+------------+------------+------------+

PCH  = 预编译头文件（precompiled header）。
Full = 包含构建 Server、Tools 与 Tests。
UB   = 模型的 unity build（合并编译）
```

注意，使用预编译头文件时翻译单元（TU）的数量会增加——每个 PCH 目标都会为预编译步骤本身额外增加一个 TU。

### Mac（Apple M3）

环境：

- Clang:  Apple clang version 17.0.0 (clang-1700.3.19.1)
- libc++: 随 Apple clang 17.0.0（Xcode 工具链）一起提供
- Target: arm64-apple-macosx15.6

```console
+------------------------+-----+------------+------------+------------+
| Build                  | TUs | Frontend   | Backend    | Total      |
+------------------------+-----+------------+------------+------------+
| Minimal, master        | 256 |   154.5 s  |    94.8 s  |   249.3 s  |
| Minimal, with PCH      | 261 |    65.9 s  |    90.0 s  |   155.9 s  |
| Full,    master        | 407 |   265.7 s  |   209.7 s  |   475.4 s  |
| Full,    with PCH      | 414 |   154.6 s  |   197.5 s  |   352.1 s  |
| Full,    with PCH + UB | 274 |   143.0 s  |   192.2 s  |   335.2 s  |
+------------------------+-----+------------+------------+------------+

PCH = 预编译头文件（precompiled header）。
Full = 包含构建 Server、Tools 与 Tests。
UB   = 模型的 unity build（合并编译）
```

### Windows（ARM64）

环境：

- Clang:  clang version 22.1.8 (LLVM, `C:\Program Files\LLVM`)
- STL:    MSVC STL (Visual Studio 2022 Build Tools 14.44.35207)
- Target: aarch64-pc-windows-msvc

```console
+------------------------+-----+------------+------------+------------+
| Build                  | TUs | Frontend   | Backend    | Total      |
+------------------------+-----+------------+------------+------------+
| Minimal, master        | 249 |   159.4 s  |    82.2 s  |   241.6 s  |
| Full,    master        | 373 |   337.2 s  |   167.4 s  |   504.6 s  |
| Minimal, with PCH + UB | 113 |    62.3 s  |    82.4 s  |   144.7 s  |
| Full,    with PCH + UB | 240 |   233.0 s  |   185.1 s  |   418.1 s  |
+------------------------+-----+------------+------------+------------+

PCH = 预编译头文件（precompiled header）。
Full = 包含构建 Server、Tools 与 Tests。
UB   = 模型的 unity build（合并编译）
```