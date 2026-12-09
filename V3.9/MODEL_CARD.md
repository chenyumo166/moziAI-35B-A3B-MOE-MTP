---
language:
  - en
  - zh
license: other
tags:
  - gguf
  - MoE
  - financial-llm
  - MoziSmartBit
  - occamy
  - MoziAier
  - tool-calling
  - uncensored
  - vision
  - long-context
  - long-horizon
library_name: llama-cpp
pipeline_tag: text-generation
---

# MoziAier-35B-V3.9 — a free, locally deployable multimodal MoE model built for long-horizon tasks

English (this page) | [简体中文](MODEL_CARD.zh.md)

## Overview

MoziAier-35B-V3.9 is built by the MoziAier team on the open base model **Occamy-1.0-35B-A3B** (35B MoE, Qwen3.6-35B-A3B architecture), combined with the team's financial data, training methodology, seven-dimension reasoning framework, agent LOOP mechanism, and the new-generation hybrid quantization algorithm MoziSmartBit.

Main file is **13.95 GB** (a typical Q4_K_M build is about 21-22 GB, roughly 8~9 GB saved). The chat template is **embedded in the GGUF**, so it works right after download; a standalone `.jinja` is also shipped in this repo for clients that need to specify it explicitly.

**Release date: 2026-11-23** | **Version: V3.9**

## Highlights

- **Long-horizon tasks (core upgrade)**: steadier multi-step execution across a 250K-class context
- **Upgraded hybrid quantization**: IQ3_XXS expert layers + occamy imatrix, PPL 8.3044 (+0.47% vs BF16)
- **Low VRAM floor**: runs from **8 GB** (remaining layers offloaded to system RAM); a **12 GB** card runs the full **250K** context smoothly by offloading the remainder, and **16 GB** holds it fully resident at about 15.5 GB
- **Chat template**: stored in GGUF `tokenizer.chat_template`, **and shipped as `MoziAier-35B-V3.9-chat-template.jinja`** — you MUST pass `--chat-template-file`; without it llama.cpp may fail to start
- **Finance depth**: financial Q&A, quant strategy coding, tool calling
- **Seven-dimension reasoning + LOOP**
- **Vision**: reads local screenshots
- **Multilingual**: inherits the Qwen3.6 base's **201 languages and dialects**; **Chinese and English comprehension is excellent**

## Technical specifications

| Item | Value |
| --- | --- |
| Base model | Occamy-1.0-35B-A3B (Qwen3.6-35B-A3B architecture) |
| Parameters | 35B MoE |
| Quantization | MoziSmartBit hybrid (IQ3_XXS + occamy imatrix) |
| Quantization quality | PPL 8.3044 (+0.47% vs BF16) |
| Context length | 256K (262,144 tokens) |
| Model size | 13.95 GB main + 0.61 GB mmproj (Q8_0) |
| Chat template | Embedded in GGUF (**9,654 chars**, includes the default identity block — a user `system` persona overrides it; sha256 `6c6ad299…`) |
| Minimum VRAM | 8 GB (with offload) |
| Recommended VRAM | **12 GB** (full 250K, remainder offloaded to RAM) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision, safest) |
| Speculative decoding | Unsupported (no MTP head) |
| License | Free for commercial use |

## VRAM presets

| VRAM | Context | KV | Note |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Minimum; offloads layers, slower |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 16 GB | full 250K | q4_0 | Fully resident, about 15.5 GB measured |
| 24 GB+ | 256K + vision | q4_0 | Safest |

## Recommended parameters

```text
context length : 196608 (16G) / 262144 (24G+)
KV cache       : q4_0
flash attention: on
parallel slots : 1
temperature    : 0.6 - 0.7
top_p          : 0.9 - 0.95
top_k          : 20
speculative    : none (must be off)
```

## Evaluation

Follows the **Occamy-1.0** baseline (the base model changed, so V3.8's Ornith-1.5 numbers are not comparable): general capability takes Occamy-1.0 official results; quantization loss +0.47% PPL; 250K context stress test passed with planted facts recalled; tool calling and vision verified.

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


## Use and limitations

- **Good for**: local financial analysis, quant strategy work, long document analysis, long-horizon agent runs, general coding
- **Limits**: the embedded chat template carries a **default** identity block, so the model answers "who are you" with `MoziAier-35B` rather than the base model name (verified 4/4 on 2026-11-26), while a persona supplied in the `system` message takes precedence; specialist output needs human review; quantized models can repeat or drift at extreme context lengths

## License and disclaimer

Derived from Occamy-1.0; see `LICENSE` and `NOTICE`. Free for commercial use. Output is probabilistic and may be wrong; have professionals review finance, medical, or legal use, and use it at your own responsibility.
