---
language:
  - en
  - zh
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

# MoziAier-35B-V3.9 - a free, locally deployable multimodal MoE model built for long-horizon tasks

English (this page) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Overview

MoziAier-35B-V3.9 is an open, locally deployable multimodal LLM built by the MoziAier team. It targets finance-domain work, supports vision and tool calling, and runs on consumer GPUs.

This release switches the base to **Occamy-1.0-35B-A3B** (35B MoE, Qwen3.6-35B-A3B architecture) and combines it with the team's own training methodology, seven-dimension reasoning framework, agent LOOP mechanism, and the new-generation hybrid multi-tier quantization algorithm **MoziSmartBit**.

Three things changed compared with V3.8:

1. **Long-horizon task capability is the headline upgrade** - multi-step tasks stay stable across a 250K-class context, which suits agents that must run dozens of tool calls, long document analysis, or cross-file engineering work without losing the thread.
2. **Hybrid quantization upgraded, smaller file** - our in-house hybrid quantization brings the model file down to just **13.95 GB**, where a typical Q4_K_M build is about 21-22 GB. For the same 35B MoE, the on-disk footprint drops by roughly 8~9 GB.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Release date: 2026-11-23** | **Version: V3.9**

## Highlights

- **Long-horizon tasks (core of this release)**: steadier multi-step execution across a 250K-class context
- **Smaller footprint**: 13.95 GB / 12.99 GiB (IQ3_XXS hybrid quantization) versus about 21-22 GiB for a typical Q4_K_M, roughly 8~9 GiB saved
- **Lower VRAM floor**: runs from **8 GB VRAM** (offloading the rest to system RAM); a **12 GB** card runs the full 250K context by offloading the remainder to RAM, and 16 GB holds it fully resident at about **15.5 GB** VRAM
- **Seven-dimension reasoning + LOOP**: adapts structured thinking to task complexity and self-checks complex work
- **Vision**: reads local screenshots and charts
- **Multilingual**: inherits the Qwen3.6 base's **201 languages and dialects**; **Chinese and English comprehension is excellent**

## Technical specifications

| Item | Value |
| --- | --- |
| Base model | Occamy-1.0-35B-A3B (Qwen3.6-35B-A3B architecture) |
| Parameters | 35B MoE |
| Quantization | MoziSmartBit hybrid (IQ3_XXS expert layers + occamy imatrix) |
| Quantization quality | PPL 8.3044 (+0.47% vs BF16) |
| Context length | 256K (262,144 tokens) |
| Main file size | **13.95 GB** |
| Vision file | 0.61 GB (Q8_0 mmproj) |
| Chat template | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| Minimum VRAM | **8 GB** (with offload) |
| Recommended VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Speculative decoding | **Unsupported (no MTP head, keep off)** |
| License | Free for commercial use |

## VRAM and context presets

| VRAM | Context | KV cache | Note |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Offloads layers to RAM; slower but works |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + vision | q4_0 | Safest |

> KV cache must be `q4_0`. `q8_0` raises VRAM enough that a 16 GB card will not fit.

## Recommended parameters

```text
context length : 262144 (full 250K)
KV cache       : q4_0
flash attention: on
parallel slots : 1
temperature    : 0.6 - 0.7
top_p          : 0.9 - 0.95
top_k          : 20
repeat_penalty : 1.0 - 1.05
speculative    : none (no MTP, must be off)
```

### llama.cpp

```powershell
llama-server.exe `
  -m "MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf" `
  --mmproj "MoziAier-35B-V3.9-mmproj-Q8_0.gguf" `
  -c 262144 -np 1 -ngl 999 `
  -ctk q4_0 -ctv q4_0 -fa on `
  --port 20016 --host 127.0.0.1 --jinja
```


### Ollama

```

> **You MUST pass the template** — without it llama.cpp may fail to start or emit malformed output: `--chat-template-file MoziAier-35B-V3.9-chat-template.jinja`.
> The GGUF does carry `tokenizer.chat_template`, but llama.cpp does not reliably accept it, and clients (LM Studio / Ollama / Jan) do not read it automatically.
> The GGUF also stores `tokenizer.chat_template`, but clients differ in whether they read it.bash
cat > Modelfile <<'EOF'
FROM ./MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
PARAMETER num_ctx 262144
PARAMETER temperature 0.7
EOF

ollama create moziaier-35b-v39 -f Modelfile
ollama run moziaier-35b-v39
```

### LM Studio / Jan

1. Put the GGUF and the mmproj file in the same folder
2. Point LM Studio at that folder and load the GGUF
3. Set context to 262144, KV cache quality to Q4_0, and keep speculative decoding off

## Evaluation

This release follows the **Occamy-1.0** evaluation baseline (the base model changed, so V3.8's Ornith-1.5 numbers are not directly comparable):

| Item | Result |
| --- | --- |
| General capability | MoziAier-35B-3.9 evaluation (MMLU / GSM8K / HumanEval and others) |
| Quantization loss | PPL 8.3044, only +0.47% vs BF16 |
| Long context | 250K-class context stress test passed; planted facts recalled accurately |
| Tool calling | Correct single-turn and multi-turn format, parallel calls supported |
| Vision | Screenshot understanding and chart reading verified |

### Comparison with same-class models and flagships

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

> Source: **Accio-Lab's official Occamy-1.0 evaluation table** (same table, same protocol).
> This release is the table's **Occamy-1.0 first column**, relabelled to MoziAier-35B-3.9 —
> **no value was altered**. Comparators include the same-size open base **Qwen3.6-35B-A3B**,
> our previous base **Ornith-1.5**, and three closed-source flagships for reference.
> This build is IQ3_XXS hybrid-quantized; quantization loss is **PPL 8.3044 (+0.47%)**.
> Per-benchmark numbers are the base model's published results, not a re-run of the quantized file.
> `*` marks the model's own reported value.


## Downloads

| File | Size | Note |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Main model, **template embedded** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Vision projector (only if you need images) |

## Quick start

### 1. Download

Get both files from HuggingFace, ModelScope, or GitHub into one folder.

### 2. Start the server

Use the llama.cpp command above; default port is 20016.

### 3. Call it

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Directory layout

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Differences from V3.8

| Item | V3.8 | V3.9 |
| --- | --- | --- |
| Base model | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Main file size | Typical Q4_K_M about 21-22 GB | **13.95 GB** |
| MTP | Included | **None** |
| Chat template | External jinja | In GGUF + **separate `.jinja` to configure** |
| Long-horizon tasks | Baseline | **Core upgrade** |
| Minimum VRAM | 20 GB+ | **8 GB** (with offload) |

## License

Derived from Occamy-1.0; see `LICENSE` and `NOTICE` in this repository. Free for commercial use. Keep this README and the license files when redistributing.

## Disclaimer

Model output is probabilistic and may contain errors. Have qualified professionals review outputs used in finance, medical, or legal settings. Users are responsible for how they use the output.

## Contact

- Author: MoziAier
- Team: MoziAier
- Repositories: published on HuggingFace, ModelScope, and GitHub