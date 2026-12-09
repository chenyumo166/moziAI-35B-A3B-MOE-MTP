---
language:
  - zh-hant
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

# MoziAier-35B-V3.9 - 可免費本地部署、能跑長程任務的多模態 MoE 大模型

[English](README.en.md) | [简体中文](README.zh.md) | 繁體中文（台灣用語）（當前頁） | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## 模型簡介

MoziAier-35B-V3.9 是陳雨墨團隊打造的開放、可本地部署的多模態大模型。它支援視覺與工具呼叫，並可在消費級顯示卡上運行。

本版把底座更換為 **Occamy-1.0-35B-A3B**（35B MoE，Qwen3.6-35B-A3B 架構），並結合團隊自有的訓練方法、七維推理框架、Agent LOOP 機制，以及新一代混合多分級量化演算法 **MoziSmartBit**。

與 V3.8 相比，有三處變化：

1. **長程任務能力是本次最大升級** - 多步驟任務在 250K 級上下文中保持穩定，適合必須連續執行數十次工具呼叫、長文件分析或跨檔案工程工作的 Agent，而不會中途失去主線。
2. **混合量化升級，檔案更小** - 自研混合量化後模型檔案僅 **13.95 GB**，通常 Q4_K_M 約 21~22 GB；同樣是 350 億參數的 MoE，落地體積減少約 8~9 GB。
3. **對話範本須另行指定** - GGUF 內雖寫有 `tokenizer.chat_template`，但 llama.cpp 不保證接受，**必須下載 `MoziAier-35B-V3.9-chat-template.jinja` 並用 `--chat-template-file` 指定**，否則可能啟動失敗或輸出格式錯亂。

**發布日期：2026-11-23** | **版本：V3.9**

## 亮點

- **長程任務（本次核心）**：在 250K 級上下文中，多步驟執行更穩定
- **體積更小**：13.95 GB（IQ3_XXS 混合量化），一般 Q4_K_M 約 21~22 GB，落地體積減少約 8~9 GB
- **更低的 VRAM 門檻**：**8 GB VRAM** 即可運行（其餘卸載到系統記憶體）；**12 GB** 顯示卡可流暢跑滿 250K（需卸載約 3.5 GB 到記憶體，速度略降），16 GB 全量駐顯存約 **15.5 GB**
- **對話範本**：GGUF 內存有 `tokenizer.chat_template`，**另需下載 `MoziAier-35B-V3.9-chat-template.jinja` 並在客戶端設定**
- **七維推理 + LOOP**：讓結構化思考隨任務複雜度調整，並對複雜工作自我檢查
- **視覺**：可讀取本機截圖與圖表
- **多語言支援**：繼承 Qwen3.6 底座的 **201 種語言與方言**覆蓋；**中文與英文理解能力非常優秀**

## 技術規格

| 項目 | 值 |
| --- | --- |
| 底座模型 | Occamy-1.0-35B-A3B（Qwen3.6-35B-A3B 架構） |
| 參數量 | 35B MoE |
| 量化 | MoziSmartBit 混合（IQ3_XXS 專家層 + occamy imatrix） |
| 量化品質 | PPL 8.3044（相較 BF16 為 +0.47%） |
| 上下文長度 | 256K（262,144 tokens） |
| 主檔案大小 | **13.95 GB** |
| 視覺檔案 | 0.61 GB（Q8_0 mmproj） |
| 對話範本 | **內嵌於 GGUF**；不讀內嵌的客戶端用倉庫附帶 .jinja |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| 最低 VRAM | **8 GB**（含卸載） |
| 建議 VRAM | **12 GB**（满 250K，需卸载约 3.5 GB 到内存，速度略降）/ 16 GB（全量驻显存，约 15.5 GB）/ 24 GB+（250K + 视觉） |
| 投機解碼 | **不支援（無 MTP 頭，請保持關閉）** |
| 授權 | 可免費商用 |

## VRAM 與上下文預設

| VRAM | 上下文 | KV 快取 | 備註 |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | 部分層卸載到記憶體；較慢但可用 |
| 12 GB | **满 250K** | q4_0 | 推荐档，需卸载约 3.5 GB 到内存，速度略降 |
| 24 GB+ | 256K + 視覺 | q4_0 | 最安全 |

> KV 快取必須使用 `q4_0`。`q8_0` 會使 VRAM 佔用升高到 16 GB 顯示卡無法容納。

## 建議參數

```text
context length : 262144（250K 滿上下文）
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

> **必須顯式指定範本** —— 不指定時 llama.cpp 可能啟動失敗或輸出格式錯亂：`--chat-template-file MoziAier-35B-V3.9-chat-template.jinja`。
> GGUF 內雖存有 `tokenizer.chat_template`，但 llama.cpp 並不保證接受它，客戶端（LM Studio / Ollama / Jan）也不會自動讀取 ⇒ 不指定可能格式錯亂。

```bash
cat > Modelfile <<'EOF'
FROM ./MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
PARAMETER num_ctx 262144
PARAMETER temperature 0.7
EOF

ollama create moziaier-35b-v39 -f Modelfile
ollama run moziaier-35b-v39
```

### LM Studio / Jan

1. 把 GGUF 與 mmproj 檔案放在同一個資料夾
2. 在 LM Studio 指向該資料夾並載入 GGUF
3. 將上下文設為 262144，KV 快取品質設為 Q4_0，並保持投機解碼關閉

## 評測

本版本採用 **Occamy-1.0** 的評測基線（底座模型已更換，因此 V3.8 的 Ornith-1.5 數據不能直接比較）：

| 項目 | 結果 |
| --- | --- |
| 通用能力 | MoziAier-35B-3.9 官方結果（MMLU / GSM8K / HumanEval 等） |
| 量化損失 | PPL 8.3044，相較 BF16 僅 +0.47% |
| 長上下文 | 250K 級上下文壓力測試通過；埋點事實準確召回 |
| 工具呼叫 | 單輪與多輪格式正確，支援並行呼叫 |
| 視覺 | 截圖理解與圖表閱讀已驗證 |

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


## 下載

| 檔案 | 大小 | 備註 |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | 主模型，**範本已內嵌** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | 視覺投影器（僅在需要圖片時使用） |

## 快速開始

### 1. 下載

從 HuggingFace、ModelScope 或 GitHub 取得這兩個檔案，放進同一個資料夾。

### 2. 啟動服務

使用上方的 llama.cpp 指令；預設連接埠為 20016。

### 3. 呼叫

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### 目錄結構

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## 與 V3.8 的差異

| 項目 | V3.8 | V3.9 |
| --- | --- | --- |
| 底座模型 | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| 主檔案大小 | 一般 Q4_K_M 約 21~22 GB | **13.95 GB** |
| MTP | 包含 | **無** |
| 對話範本 | 外部 jinja | **內嵌於 GGUF + 另附 .jinja（須顯式指定）** |
| 長程任務 | 基線 | **核心升級** |
| 最低 VRAM | 20 GB+ | **8 GB**（含卸載） |

## 授權

衍生自 Occamy-1.0；請參閱本儲存庫中的 `LICENSE` 與 `NOTICE`。可免費商用。重新散布時請保留本 README 與授權檔案。

## 免責聲明

模型輸出具有機率性，可能包含錯誤。用於金融、醫療或法律場景的輸出，請交由合格專業人士審閱。使用者須自行負責其使用方式。

## 聯絡方式

- 作者：陳雨墨
- 團隊：MoziAier
- 儲存庫：發佈於 HuggingFace、ModelScope 與 GitHub