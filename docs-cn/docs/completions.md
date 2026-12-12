> 译自 [docs/completions.md](../../docs/completions.md)｜基线 commit `65c49a2`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 命令行补全

某些环境有命令行补全。

## Bash 补全

```bash
$ build/bin/llama-cli --completion-bash > ~/.llama-completion.bash
$ source ~/.llama-completion.bash
```

可以选择把它加进你的 `.bashrc` 或 `.bash_profile`，让它自动加载。例如：

```console
$ echo "source ~/.llama-completion.bash" >> ~/.bashrc
```