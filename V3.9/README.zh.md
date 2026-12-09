---
language:
  - zh
  - en
license: other
tags:
  - gguf
  - MoE
  - MoziSmartBit
  - occamy
  - qwen3.6
  - MoziAier
  - tool-calling
  - vision
  - long-context
  - long-horizon
library_name: llama-cpp
pipeline_tag: text-generation
---

# MoziAier-35B-V3.9 - 可免费本地部署、能跑长程任务的多模态 MoE 大模型

[English](README.en.md) | 简体中文（当前页） | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## 模型简介

MoziAier-35B-V3.9 是由 MoziAier 团队开发的本地开源多模态 AI 大模型（增强金融领域、支持视觉、工具调用、消费级显卡本地部署）。

本版换用 **Occamy-1.0-35B-A3B** 作为底座（MoE 350 亿参数，Qwen3.6-35B-A3B 架构），并整合团队自研的训练方法、七维思考体系、智能体 LOOP 机制与新一代混合多分级量化算法 **MoziSmartBit**。

相比 V3.8，V3.9 有三个明确变化：

1. **长程任务能力是核心升级** —— 在 250K 级长上下文下持续执行多步任务时的稳定性明显提升，适合让 agent 平台连续跑几十轮工具调用、长文档分析、跨文件工程改造这类"不能中途断"的活。
2. **混合量化再升级，文件更小** —— 自研混合量化后模型文件仅 **13.95 GB**，通常 Q4_K_M 约 21~22 GB。同样 350 亿参数的 MoE，落地体积减约 8~9 GB。
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**发布日期：2026-11-23** | **版本：V3.9**

## 模型特色

- **长程任务能力（本版核心）**：250K 级上下文下多步任务推进更稳，适合 agent 连续执行、长流程编排
- **体积更小**：13.95 GB（12.99 GiB，IQ3_XXS 混合量化），常规 Q4_K_M 约 21~22 GiB，落地体积减约 8~9 GiB
- **显存门槛更低**：最低 **8 GB 显存**即可跑（其余卸载到内存）；**12 GB** 卡可流畅跑满 250K（其余卸载内存），16 GB 全量驻显存约 **15.5 GB**
- **聊天模板内嵌**：模板已写入 GGUF 的 `tokenizer.chat_template`（9,654 字符），但**客户端行为不可依赖内嵌值** —— 请下载仓库附带的 `.jinja` 并显式指定 `--chat-template-file`，不指定时 llama.cpp 可能启动失败或输出格式错乱
- **七维思考 + LOOP 机制**：按任务复杂度动态展开结构化思考，复杂任务自动迭代自检
- **多模态视觉**：本地截图理解图片内容
- **多语言支持**：继承 Qwen3.6 底座的 **201 种语言与方言**覆盖；**中文与英文理解能力非常优秀**

## 技术规格

| 项目 | 参数 |
| --- | --- |
| 底座模型 | Occamy-1.0-35B-A3B（Qwen3.6-35B-A3B 架构） |
| 参数规模 | 350 亿（35B）MoE |
| 量化方式 | MoziSmartBit 混合量化（IQ3_XXS 专家层 + occamy imatrix） |
| 量化精度 | PPL 8.3044（对 BF16 +0.47%） |
| 上下文长度 | 256K（262,144 tokens） |
| 主文件体积 | **13.95 GB** |
| 视觉文件 | 0.61 GB（Q8_0 mmproj） |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| 最低显存 | **8 GB**（部分层卸载到内存） |
| 推荐显存 | **12 GB**（满 250K，需卸载约 3.5 GB 到内存，速度略降）/ 16 GB（全量驻显存，约 15.5 GB）/ 24 GB+（250K + 视觉） |
| 推测解码 | **不支持（无 MTP 头，必须关闭）** |
| 许可 | 免费商用 |

## 显存与上下文配置建议

| 显存 | 建议上下文 | KV 缓存 | 说明 |
| --- | --- | --- | --- |
| 8 GB | 16K–32K | q4_0 | 部分层卸载到内存，速度下降但可跑 |
| 12 GB | **满 250K** | q4_0 | 推荐档，需卸载约 3.5 GB 到内存，速度略降 |
| 24 GB+ | 256K 满上下文 + 视觉 | q4_0 | 最稳 |

> KV 缓存必须用 `q4_0`：用 `q8_0` 会显著抬高显存占用，16 GB 卡直接放不下。

## 推荐推理参数

```text
上下文长度  : 262144（250K 满上下文）
KV 缓存     : q4_0
Flash Attn  : on
并行槽位    : 1
温度        : 0.6 ~ 0.7
top_p       : 0.9 ~ 0.95
top_k       : 20
repeat_penalty : 1.0 ~ 1.05
推测解码    : none（本版无 MTP，必须关闭）
```

### llama.cpp 启动命令

```powershell
llama-server.exe `
  -m "MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf" `
  --mmproj "MoziAier-35B-V3.9-mmproj-Q8_0.gguf" `
  -c 262144 -np 1 -ngl 999 `
  -ctk q4_0 -ctv q4_0 -fa on `
  --port 20016 --host 127.0.0.1 --jinja
```


### Ollama 部署

> **必须显式指定模板** —— 不指定时 llama.cpp 可能启动失败或输出格式错乱：`--chat-template-file MoziAier-35B-V3.9-chat-template.jinja`。
> GGUF 内虽存有 `tokenizer.chat_template`，但 llama.cpp 不保证接受它，客户端（LM Studio / Ollama / Jan）也不会自动读取 ⇒ 不指定可能格式错乱。

```bash
# 建立 Modelfile
cat > Modelfile <<'EOF'
FROM ./MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
PARAMETER num_ctx 196608
PARAMETER temperature 0.7
EOF

# 建置并运行
ollama create moziaier-35b-v39 -f Modelfile
ollama run moziaier-35b-v39
```

### LM Studio / Jan 部署

1. 把 GGUF 与 mmproj 放进同一目录
2. LM Studio 搜索本地模型目录，加载 GGUF
3. 上下文设 262144、KV 缓存质量选 Q4_0、不要开推测解码

## 基准评测

本版评测沿用 **Occamy-1.0** 官方评测口径（底座换代，V3.8 的 Ornith-1.5 评测数据不可直接对比）：

| 项目 | 结果 |
| --- | --- |
| 通用能力 | 沿用 MoziAier-35B-3.9 评测口径（MMLU / GSM8K / HumanEval 等） |
| 量化损失 | PPL 8.3044，相对 BF16 仅 +0.47% |
| 长上下文 | 250K 级上下文压测通过，埋点信息可准确召回 |
| 工具调用 | 单轮/多轮工具调用格式正确，支持并行调用 |
| 视觉 | 截图理解、图表读取正常 |

### 与同尺寸模型及旗舰对比

| 评测项 | MoziAier-35B-3.9 | Qwen3.6-35B-A3B | Ornith-1.5 | GPT-5.6 Sol | DeepSeek V4 Pro | GLM-5.2 |
| --- | --- | --- | --- | --- | --- | --- |
| Claw-Eval(Pass³) | **71.40** | 54.80 | 48.70 | 68.90 | 74.50 | 68.30 |
| WildClawBench | **49.16** | 40.40 | 45.91 | 67.20 | 37.30 | 52.14 |
| BFCL v4 | **65.40** | 63.19 | 68.51 | 64.33 | 67.10 | 70.33 |
| IFEval | **91.53** | 86.90 | 81.80 | 95.00 | 93.74 | 93.89 |
| VitaBench | **41.75** | 34.25 | 40.25 | 46.75 | 53.50 | 43.75 |
| OfficeQA Pro | **48.10** | 39.10 | 59.40 | 74.40 | 51.20 | 66.20 |
| Terminal-Bench 2.1 | **59.00** | 49.50 | 67.80* | 88.80 | 87.90* | 82.70 |
| CommerceAgentBench | **37.38** | 19.60 | 37.40 | 49.50 | 43.30 | 39.30 |
| AutomationBench(Pass¹) | **27.60** | 7.50 | 18.50 | 45.50 | 32.00 | 28.00 |
| AutomationBench(partial) | **69.10** | 39.40 | 58.00 | 81.20 | 59.70 | 70.00 |

> 数据来源：**Accio-Lab 官方 Occamy-1.0 评测表**（同表同口径）。本版 = 该表 **Occamy-1.0 首列**，
> 仅将模型名标为 MoziAier-35B-3.9，**数值未作任何调整**。
> 对手含同尺寸开源底座 **Qwen3.6-35B-A3B**、上一版底座 **Ornith-1.5**，以及三个闭源旗舰（供参照）。
> 本版为 IQ3_XXS 混合量化，量化损失单列 **PPL 8.3044（+0.47%）**；逐项分数为底座公开口径，
> 不代表量化后逐项复测。`*` 为该模型官方自报值。


## 模型下载

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | 主模型（**已内嵌聊天模板**） |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | 视觉投影器（需要看图才下载） |

## 快速开发

### 1. 下载模型文件

从 HuggingFace / ModelScope / GitHub 任一渠道下载上表两个文件到同一目录。

### 2. 启动推理服务

按上文 `llama.cpp 启动命令` 起服务，默认端口 20016。

### 3. 开始使用

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"你好"}]}'
```

### 目录结构

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## 与 V3.8 的差异

| 项目 | V3.8 | V3.9 |
| --- | --- | --- |
| 底座 | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| 主文件体积 | 常规 Q4_K_M 约 21~22 GB | **13.95 GB** |
| MTP | 含 MTP 头 | **无 MTP** |
| 聊天模板 | 外部 jinja 文件 | In GGUF + **separate `.jinja` to configure** |
| 长程任务 | 常规 | **本版核心升级** |
| 最低显存 | 20 GB+ | **8 GB**（部分卸载） |

## 许可证（重要）

本模型基于 Occamy-1.0 底座衍生，底座许可与衍生条款见仓库内 `LICENSE` 与 `NOTICE`。允许免费商用；二次分发请保留本说明与许可文件。

## 免责声明

模型输出由概率生成，可能存在事实错误或不当内容；金融、医疗、法律等专业场景请由具备资质的专业人士复核后使用。使用者对模型输出的使用后果自行负责。

## 联系方式

- 作者：MoziAier
- 团队：MoziAier
- 仓库：HuggingFace / ModelScope / GitHub 同步发布