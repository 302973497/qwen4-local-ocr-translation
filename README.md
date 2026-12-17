# Qwen4 本地调试以及 OCR / 翻译配置：DSH + Basalt + Qwen4 + LunaTranslator

本仓库只记录一套实测过的本地配置：**Basalt 运行 Qwen4**。这里有两个用途不同的客户端：

- **DSH**：把 Qwen4 放进真实的 agent / 编程环境做模型评测。
- **[LunaTranslator](https://github.com/HIllya51/LunaTranslator)**：把同一个 Qwen4 用于日常的视觉 OCR 和翻译。

实测环境（2026-12-17）：Windows 11、RTX 5090 D 32GB、Basalt v0.8.0、LunaTranslator 12.1.4.10、DSH 桌面版。

## 目录

- [版本与链接](#版本与链接)
- [Basalt 配置](#basalt-配置)
- [DSH 评测用途](#dsh-评测用途)
- [DSH 连接配置](#dsh-连接配置)
- [LunaTranslator OCR](#lunatranslator-ocr)
- [LunaTranslator 翻译](#lunatranslator-翻译)
- [快速检查](#快速检查)
- [注意事项](#注意事项)
- [致谢](#致谢)

## 版本与链接

| 项目 | 版本 / 链接 |
|---|---|
| Basalt 引擎 | [v0.8.0](https://github.com/jesdga95/basalt/releases/tag/v0.8.0)（Windows x64：`basalt-v0.8.0-windows-x64.zip`） |
| Qwen4 模型 | [nokeepai/Qwen4-35B-A3B-Unbound-Basalt](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt) |
| 模型文件 | [Qwen4-35B-A3B-Unbound-NVFP4-PLE-Q8_0.basalt](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt/resolve/main/Qwen4-35B-A3B-Unbound-NVFP4-PLE-Q8_0.basalt)（约 44.6 GB / 41.6 GiB） |
| 模型镜像站 | [hf-mirror.com/nokeepai/Qwen4-35B-A3B-Unbound-Basalt](https://hf-mirror.com/nokeepai/Qwen4-35B-A3B-Unbound-Basalt) |
| LunaTranslator | [12.1.4.10](https://github.com/HIllya51/LunaTranslator)（[官方文档](https://docs.lunatranslator.org/zh/README.html)） |
| DSH | 桌面版，使用 `desktop` profile；用于 Qwen4 模型评测 |

完整链接（可直接复制）：

```text
Hugging Face 仓库：
https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt

Hugging Face 模型文件：
https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt/resolve/main/Qwen4-35B-A3B-Unbound-NVFP4-PLE-Q8_0.basalt

hf-mirror 镜像站：
https://hf-mirror.com/nokeepai/Qwen4-35B-A3B-Unbound-Basalt

hf-mirror 模型文件：
https://hf-mirror.com/nokeepai/Qwen4-35B-A3B-Unbound-Basalt/resolve/main/Qwen4-35B-A3B-Unbound-NVFP4-PLE-Q8_0.basalt
```

国内网络使用 Hugging Face 命令时，可以先设置镜像环境变量：

```powershell
$env:HF_ENDPOINT = "https://hf-mirror.com"
```

相关仓库：[Qwen3-TTS 原生 Windows 版 / Luna TTS 配置](https://github.com/302973497/qwen3-tts-native-win)

## Basalt 配置

配置文件：`C:\Basalt\basalt_config.json`

```json
{
  "version": 2,
  "models": [
    {
      "model": "models/Qwen4-35B-A3B-Unbound-NVFP4-PLE-Q8_0.basalt",
      "alias": "qwen4",
      "gpu": 0,
      "kv": "nvfp4",
      "max-context": 1048576,
      "ple-io": "ram",
      "vision": "dynamic"
    }
  ],
  "server": {
    "port": 8080
  }
}
```

关键参数：

- `alias: qwen4`：API 里使用的模型 ID，`/v1/models` 返回的也是这个。
- `kv: nvfp4`：KV cache 使用 NVFP4。
- `max-context: 1048576`：1M 上下文。
- `ple-io: ram`：PLE 放内存。
- `vision: dynamic`：开启图像输入，Luna 的视觉 OCR 依赖它。
- `server.port: 8080`：OpenAI 兼容接口的端口。

启动（或使用目录里的 `start-basalt.bat`）：

```powershell
cd C:\Basalt
bin\basalt.exe serve --config basalt_config.json
```

对外提供的接口：

```text
OpenAI-compatible base URL: http://127.0.0.1:8080/v1
Model ID: qwen4
```

Basalt 同时支持 OpenAI 和 Anthropic API；本页的 DSH 与 Luna 都使用 OpenAI 兼容的 `/v1` 接口。

## DSH 评测用途

这条 DSH 链路不是生产翻译链路，而是 Qwen4 的评测环境。DSH 能调用工具、读写文件、运行测试，比单纯 curl 对话更能暴露模型在真实 agent 工作流里的问题。主要检查四件事：

1. **是否真的无审查**
   - 用同一组平时容易触发拒绝或回避的测试提示，在 DSH 里做多轮对话，记录模型是直接回答、转移话题、机械说教，还是附加隐藏限制。
   - 不能只凭模型名里的 `Unbound` / `Uncensored` 下结论，要看实际回复行为。

2. **Token 速度**
   - 在 DSH 里跑实际对话和代码任务，观察首 token 延迟和持续输出速度。
   - Basalt 的 `/v1/chat/completions` 响应会返回 `timings`，可用于细看底层速度：`prompt_per_second`（输入处理）、`predicted_per_second`（输出解码）、`prompt_ms` / `predicted_ms`、`cache_n`（缓存 token）以及 `draft_n` / `draft_n_accepted`。
   - 记录速度时必须同时记上下文长度、`reasoning_effort` 档位、缓存命中情况和当时是否有 Luna 的并发请求，否则数字没有可比性。

3. **模型智力水准**
   - 用真实任务评估：需求理解、代码阅读、任务分解、工具调用、修改正确性、测试验证、多轮纠错和长上下文保持。
   - 重点看正确率、人工介入次数、工具调用是否稳定、是否编造不存在的文件/API，而不是只看一次回答的观感。
   - 可以分别测试 DSH 的 `off` / `low` / `high` / `xhigh` reasoning 档位，找出速度与质量的平衡点。

4. **能否担当编程主力**
   - 直接拿真实仓库给 DSH 做完整任务：修 bug、加功能、跨文件修改、跑测试、根据失败继续修、长会话续做。
   - 只有在真实工程任务里稳定完成、diff 可接受、复核成本低，才考虑让它当编程主力；否则更适合作为辅助、初审或第二意见模型。

这条链路的评估目标是：**Qwen4 是否真的无审查、快不快、够不够聪明，以及能否替代当前主力编程模型。**

## DSH 连接配置

配置文件：`%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml`

在现有的 `llm-pi-ai` provider 列表里加入 `basalt`：

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      basalt:
        displayName: Basalt
        api: openai-completions
        baseURL: http://127.0.0.1:8080/v1
        models:
          - id: Qwen4-35B-A3B-Uncensored-NVFP4
            name: 千问4NVFP4
            contextWindow: 1048576
            maxTokens: 65536
            input:
              - text
              - image
            reasoningEfforts:
              off: off
              low: low
              high: high
              xhigh: xhigh
        apiKeyEnv: BASALT_API_KEY
```

把 DSH 的默认模型指向它：

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: basalt
    model: Qwen4-35B-A3B-Uncensored-NVFP4
    reasoningEffort: xhigh
```

说明：

- DSH 端口连接参数：`baseURL = http://127.0.0.1:8080/v1`，API 类型为 `openai-completions`。
- Basalt 本身不校验 API Key，无 Authorization 头也能请求。DSH 配置引用了 `BASALT_API_KEY`；如果启动 DSH 的环境里没有这个变量，先设置一个非空值再重启 DSH，例如：
  ```powershell
  setx BASALT_API_KEY "basalt"
  ```
- 当前 DSH 配置里写的模型 id 是 `Qwen4-35B-A3B-Uncensored-NVFP4`；Basalt 的 `/v1/models` 返回的 id 是 `qwen4`。只加载一个模型时这个自定义名字也能被 Basalt 接受；如果以后同时加载多个模型，建议把 DSH 里的 model 统一改成 `qwen4`。

## LunaTranslator OCR

使用的 OCR 引擎：**大模型通用接口**（`chatgptlike`）。这条路径会把图片作为视觉输入发给 Basalt，所以 Basalt 配置里的 `vision` 必须开启。

| 字段 | 值 |
|---|---|
| API接口地址 | `http://127.0.0.1:8080/v1` |
| API Key | 留空 |
| model | `qwen4` |
| 使用自定义promt | 开 |
| Temperature | 0.1 |
| top_p | 0.8 |
| max_tokens | 4096 |
| reasoning_effort | none |

自定义 prompt（OCR 设置里的 `custom_prompt`）：

```text
请逐字转写图片中的{srclang}文字，按画面自然阅读顺序输出（横排按行，竖排从右到左）；
保留换行；不要翻译，不要解释，不要改动人物名、标点、语气词。
```

Luna 全局设置为源语言 `auto`、目标语言 `zh`；OCR 自动检测方式为 `analysis`；其他 OCR 引擎关闭。

对应配置文件（Luna 12.1.4.10）：`userconfig/ocrsetting.json` 里 `chatgptlike.args`。

## LunaTranslator 翻译

使用的翻译引擎：**大模型通用接口**（`chatgpt-3rd-party`）。

| 字段 | 值 |
|---|---|
| API接口地址 | `http://127.0.0.1:8080/v1` |
| API Key | 留空 |
| model | `qwen4` |
| 流式输出 | 开 |
| 附带上下文个数 | 2 |
| Temperature | 0.3 |
| top_p | 0.3 |
| max_tokens | 32768 |
| reasoning_effort | none |
| 使用自定义promt | 关（使用默认系统提示） |

Luna 全局设置为源语言 `auto`、目标语言 `zh`；其他翻译引擎关闭。

对应配置文件（Luna 12.1.4.10）：`userconfig/translatorsetting.json` 里 `chatgpt-3rd-party.args`。

> OCR 和翻译虽然都叫“大模型通用接口”，但它们是 Luna 里两套独立的配置：API 地址和模型相同，prompt、温度、max_tokens 等分别设置。

## 快速检查

Basalt 启动后，先确认模型已经在 8080 端口上：

```powershell
curl.exe http://127.0.0.1:8080/v1/models
```

返回结果中应能看到模型 id `qwen4`、`context_length: 1048576`。

## 注意事项

- Basalt 需要先启动；DSH 和 Luna 只负责向 `http://127.0.0.1:8080/v1` 发请求。
- 本机同时加载 Basalt Qwen4 时大约占用 23 GB 显存；1M 上下文模型还会使用系统内存。显存或内存不足时，先降低 `max-context` 或关闭其他模型。
- 以上配置使用本机 `gpu: 0`；多卡机器按实际情况改 `gpu`。
- 8080 端口默认只在本机使用，不要直接暴露到公网。
- 如果需要手动修改 Luna 的 `userconfig` 文件，先退出 LunaTranslator，避免退出时覆盖修改。
- Qwen4 Unbound NVFP4 是第三方量化模型，许可证和使用限制请以模型仓库为准。

## 致谢

- [Qwen](https://huggingface.co/Qwen/Qwen4-35B-A3B) — Qwen4-35B-A3B 官方模型。
- [nokeepai](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-Basalt) — Qwen4-35B-A3B-Unbound NVFP4 PLE Q8_0 Basalt 量化包。
- [Basalt](https://github.com/jesdga95/basalt) — 本地推理引擎。
- [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) — 开源 agent harness，本项目的模型评测客户端。
- [LunaTranslator](https://github.com/HIllya51/LunaTranslator) — 开源视觉小说翻译器，本项目 OCR / 翻译配置的目标客户端（[官方文档](https://docs.lunatranslator.org/zh/README.html)）。
