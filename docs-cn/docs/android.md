> 译自 [docs/android.md](../../docs/android.md)｜基线 commit `aa23e88`（2026-12-24 随上游 master 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Android

## 用 Android Studio 构建 GUI 绑定

把 `examples/llama.android` 目录导入 Android Studio，然后执行 Gradle 同步并构建项目。
![导入 Android Studio 后的项目](../../docs/android/imported-into-android-studio.jpg)

这个 Android 绑定支持 Android 与 ChromeOS 设备上 **Arm** CPU 最高到 `SME2`、**x86-64** CPU 到 `AMX` 的硬件加速。
它会自动探测宿主硬件以加载兼容的内核。因此，无论是最新的旗舰设备，还是可能缺少现代 CPU 特性或内存有限的旧设备，它都能无缝运行，无需任何手动配置。

随附了一个极简的 Android 应用前端，用于展示绑定的核心功能：

1.	**解析 GGUF 元数据**：通过 `GgufMetadataReader`，既可以读取共享存储中由 `ContentResolver` 提供的 `Uri`，也可以读取应用私有存储中的本地 `File`。
2.	**获取一个 `InferenceEngine`** 实例：通过 `AiChat` 门面获得，并用它的 app-private 文件路径加载你选好的模型。
3.	**发送原始用户提示词**：自动完成模板格式化、prefill 与批量解码。然后在 Kotlin `Flow` 中收集生成的 token。

如果想要一个能利用系统提示词、基准测试等高级特性，外加模型管理、Arm 特性可视化等友好 UI 功能的生产级体验，请到 Google Play 看看 [Arm AI Chat](https://play.google.com/store/apps/details?id=com.arm.aichat)。
这个项目是 Arm 的 **CT-ML**、**CE-ML** 与 **STE** 三个 groups 协作的成果：

| ![Home screen](https://naco-siren.github.io/ai-chat/policy/index/1-llm-starter-pack.png)  | ![System prompt](https://naco-siren.github.io/ai-chat/policy/index/5-system-prompt.png)  | !["Haiku"](https://naco-siren.github.io/ai-chat/policy/index/4-metrics.png)  |
|:------------------------------------------------------:|:----------------------------------------------------:|:--------------------------------------------------------:|
|                      主屏幕                       |                    系统提示词                     |                         "Haiku"                          |

## 在 Android 上用 Termux 构建 CLI

[Termux](https://termux.dev/en/) 是一个 Android 终端模拟器与 Linux 环境应用（无需 root）。截至撰写本文时，Termux 在 Google Play 商店上以实验形式提供；否则可以直接从项目仓库或 F-Droid 获取。

有了 Termux，你可以像在使用 Linux 环境一样安装并运行 `llama.cpp`。进入 Termux shell 后：

```
$ apt update && apt upgrade -y
$ apt install git cmake libandroid-spawn
```

然后，按照[构建设置说明](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)，具体是 CMake 部分来做。

二进制构建好之后，下载你选好的模型（比如从 Hugging Face）。为了获得最佳性能，建议把它放在 `~/` 目录下：

```
$ curl -L {model-url} -o ~/{model}.gguf
```

然后，如果你还不在仓库目录里，`cd` 进 `llama.cpp`，接着：

```
$ ./build/bin/llama-cli -m ~/{model}.gguf -c {context-size} -p "{your-prompt}"
```

这里我们展示的是 `llama-cli`，但理论上 `examples` 下的任何可执行文件都应该能用。务必把 `context-size` 设成一个合理的数字（比如 4096）起步；否则内存可能暴涨并把你的终端干掉。

想看看它在视觉上大概是什么样子，这里有一个在 Pixel 5 手机上运行的交互式会话的旧演示：

https://user-images.githubusercontent.com/271616/225014776-1d567049-ad71-4ef2-b050-55b0b3b9274c.mp4

## 用 Android NDK 交叉编译 CLI

也可以在宿主系统上通过 CMake 与 Android NDK 为 Android 构建 `llama.cpp`。如果你想走这条路，先确保你已经有为 Android 交叉编译程序准备好的环境（即安装 Android SDK/NDK，并把 `ANDROID_NDK` 设为 NDK 根目录）。注意，与桌面环境不同，Android 环境只自带一小部分原生库，因此用 Android NDK 构建时 CMake 只能用到这些库（参见：https://developer.android.com/ndk/guides/stable_apis.）

准备好并克隆好 `llama.cpp` 之后，在项目目录里调用以下命令：

```
$ cmake \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-28 \
  -DGGML_NATIVE=OFF \
  -DGGML_OPENMP=OFF \
  -DGGML_LLAMAFILE=OFF \
  -DLLAMA_OPENSSL=OFF \
  -B build-android
```

注意：

  - 交叉编译必须 `GGML_NATIVE=OFF`，因为构建主机 CPU 不是 Android 目标 CPU
  - 虽然较新版本的 Android NDK 自带 OpenMP，但它仍必须由 CMake 作为依赖来安装，而这目前不受支持
  - `llamafile` 似乎不支持 Android 设备（参见：https://github.com/mozilla-ai/llamafile/issues/325）
  - `LLAMA_OPENSSL=OFF` 避免依赖 OpenSSL，它不属于 Android NDK 稳定原生 API 集合

上面的命令配置的是一个可移植的 Android `arm64-v8a` 构建。除非你有意为每个编译的源文件抬高基线指令集，否则不要添加全局 `-march` flag。

关于 Android `arm64-v8a` 上可选的 KleidiAI 加速，参见 [build.md 中的 Arm KleidiAI 一节](./build.md#arm-kleidiai)。

你可以根据目标随意调整 Android ABI。项目配置好之后：

```
$ cmake --build build-android --config Release -j{n}
$ cmake --install build-android --prefix {install-dir} --config Release
```

安装之后，把你选好的模型下载到宿主系统上。然后：

```
$ adb shell "mkdir /data/local/tmp/llama.cpp"
$ adb push {install-dir} /data/local/tmp/llama.cpp/
$ adb push {model}.gguf /data/local/tmp/llama.cpp/
$ adb shell
```

在 `adb shell` 里：

```
$ cd /data/local/tmp/llama.cpp
$ LD_LIBRARY_PATH=lib ./bin/llama-simple -m {model}.gguf -c {context-size} -p "{your-prompt}"
```

就是这样！

注意 Android 不会自己找到 `lib` 这个库路径，所以我们必须指定 `LD_LIBRARY_PATH` 才能运行安装好的可执行文件。Android 在较新的 API 级别上支持 `RPATH`，所以未来这一点可能会变。关于 `context-size`（非常重要！）以及运行其他 `examples` 的信息，参见上一节。