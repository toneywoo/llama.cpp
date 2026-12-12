> 译自 [docs/llguidance.md](../../docs/llguidance.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# llama.cpp 中的 LLGuidance 支持

[LLGuidance](https://github.com/guidance-ai/llguidance) 是一个面向大语言模型（LLM）的受限解码库（也叫受限采样或结构化输出）。它最初作为 [Guidance](https://github.com/guidance-ai/guidance) 库的后端开发，也可以独立使用。

LLGuidance 支持 JSON Schema 与用 [Lark 语法](https://github.com/guidance-ai/llguidance/blob/main/docs/syntax.md)的变体书写的任意上下文无关文法（CFG）。它[非常快](https://github.com/guidance-ai/jsonschemabench/tree/main/maskbench)，JSON Schema 覆盖[出色](https://github.com/guidance-ai/llguidance/blob/main/docs/json_schema.md)，但需要 Rust 编译器，这让 llama.cpp 的构建过程变复杂。

## 构建

要启用 LLGuidance 支持，用 `LLAMA_LLGUIDANCE` 选项构建 llama.cpp：

```sh
cmake -B build -DLLAMA_LLGUIDANCE=ON
make -C build -j
```

Windows 上改用 `cmake --build build --config Release` 代替 `make`。

这需要 Rust 编译器与 `cargo` 工具[已安装](https://www.rust-lang.org/tools/install)。

## 接口

没有新的命令行参数，也不修改 `common_params`。启用后，以 `%llguidance` 开头的语法被传给 LLGuidance，而不是[当前的](../../grammars/README.md) llama.cpp 语法。此外，JSON Schema 请求（比如 `llama-cli` 里的 `-j` 参数）也传给 LLGuidance。

对你现有的 GBNF 语法，可以用 [gbnf_to_lark.py 脚本](https://github.com/guidance-ai/llguidance/blob/main/python/llguidance/gbnf_to_lark.py)把它们转换成 LLGuidance 的类 Lark 格式。

## 性能

为一个 128k token 的 llama3 分词器计算"token 掩码"（即允许的 token 集合），在 [JSON Schema Bench](https://github.com/guidance-ai/jsonschemabench) 上平均花 50μs 单核 CPU 时间。p99 时间是 0.5ms，p100 是 20ms。这些结果归功于词法/语法分析器的拆分与若干[优化](https://github.com/guidance-ai/llguidance/blob/main/docs/optimizations.md)。

## JSON Schema

LLGuidance 紧贴 JSON Schema 规范。例如：

- `additionalProperties` 默认为 `true`，与当前语法不同，不过需要时你可以设 `"additionalProperties": false`。
- 任意空白都允许。
- `"properties": {}` 对象里的定义顺序被保持，无论属性是否 required（当前语法总是把 required 属性放前面）。

不支持的 schema 会产生一条错误消息——没有关键字被悄悄无视。

## 为什么不复用 GBNF 格式？

GBNF 缺少词法器的概念。

大多数编程语言，包括 JSON，都用两步过程：词法器（用正则表达式构建）把字节流转成词素（lexeme），再交给 CFG 语法分析器处理。这个做法更快，因为词法器求值便宜，而且词素比字节少约 10 倍。
LLM 的 token 常与词素对齐，所以语法分析器参与的 token 不到 0.5%，其余由词法器处理。

不过，用户得提供词素与 CFG 符号之间的区分。在 [Lark](https://github.com/lark-parser/lark) 里，词素名是大写的，CFG 符号是小写的。
[gbnf_to_lark.py 脚本](https://github.com/guidance-ai/llguidance/blob/main/scripts/gbnf_to_lark.py)通常能自动处理这件事。
更多细节见 [LLGuidance 语法文档](https://github.com/guidance-ai/llguidance/blob/main/docs/syntax.md#terminals-vs-rules)。

## 错误处理

错误目前打印到 `stderr`，生成继续。未来可能会加入改进的错误处理。