# dsh-wsl-clock

> **DSH 0.4.1-alpha.2：** 已适配 DeepSeek Harness `0.4.1-alpha.2`（`engines.dsh: ^0.4.1-alpha.2`）。

## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-clock` **0.2.0** |
| **最低 dsh** | ≥ **0.4.1-alpha.2**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.1-alpha.2`**）— 套件唯一真源 |
| **套件档位** | `llm` / `full`（也可单独装） |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

> **套件：** [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)

**`clock_doctor`**：WSL 与 Windows UTC 偏差（ok/warn/fail）。休眠后 skew 大会搞挂 TLS / GitHub App JWT。

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-clock
npm test
```

MIT

## 在套件里的位置

对比 WSL 与 Windows 的 UTC，避免 TLS 或 GitHub App JWT 因时钟偏差失败。

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["clock_doctor"] --> clocks["WSL 时钟对比 Windows UTC"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.2.0**（full，也在 llm）。不要把那份总表抄进本 README。
