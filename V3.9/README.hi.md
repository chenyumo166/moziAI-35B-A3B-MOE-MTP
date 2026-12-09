---
language:
  - hi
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

# MoziAier-35B-V3.9 - लंबी अवधि के कार्यों के लिए बनाया गया, मुफ़्त, स्थानीय रूप से तैनात करने योग्य मल्टीमॉडल MoE मॉडल

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | हिन्दी (यह पृष्ठ) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## अवलोकन

MoziAier-35B-V3.9 एक खुला, स्थानीय रूप से तैनात करने योग्य मल्टीमॉडल LLM है, जिसे चेन युमो की टीम ने बनाया है। यह विज़न और टूल कॉलिंग का समर्थन करता है, और उपभोक्ता GPU पर चलता है।

यह रिलीज़ बेस को **Occamy-1.0-35B-A3B** (35B MoE, Qwen3.6-35B-A3B आर्किटेक्चर) पर बदलती है और इसे टीम की अपनी प्रशिक्षण पद्धति, सात-आयाम तर्क ढाँचे, एजेंट LOOP तंत्र तथा नई पीढ़ी के हाइब्रिड बहु-स्तरीय क्वांटाइज़ेशन एल्गोरिदम **MoziSmartBit** के साथ जोड़ती है।

V3.8 की तुलना में तीन चीज़ें बदली हैं:

1. **लंबी अवधि की कार्य क्षमता मुख्य उन्नयन है** - 250K-श्रेणी के संदर्भ में बहु-चरणीय कार्य स्थिर रहते हैं, जो ऐसे एजेंटों के लिए उपयुक्त है जिन्हें दर्जनों टूल कॉल चलाने, लंबे दस्तावेज़ों का विश्लेषण करने या सूत्र खोए बिना क्रॉस-फ़ाइल इंजीनियरिंग कार्य करने होते हैं।
2. **हाइब्रिड क्वांटाइज़ेशन उन्नत, फ़ाइल छोटी** - स्वयं विकसित हाइब्रिड क्वांटाइज़ेशन के बाद मॉडल फ़ाइल केवल **13.95 GB** है, जबकि सामान्य Q4_K_M लगभग 21~22 GB होती है; समान 35 अरब पैरामीटर वाले MoE के लिए, तैनाती आकार लगभग 8~9 GB कम है।
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**रिलीज़ तिथि: 2026-11-23** | **संस्करण: V3.9**

## मुख्य विशेषताएँ

- **लंबी अवधि के कार्य (इस रिलीज़ का मुख्य भाग)**: 250K-श्रेणी के संदर्भ में अधिक स्थिर बहु-चरणीय निष्पादन
- **छोटा आकार**: 13.95 GB (IQ3_XXS हाइब्रिड क्वांटाइज़ेशन), सामान्य Q4_K_M लगभग 21~22 GB, तैनाती आकार लगभग 8~9 GB कम
- **कम VRAM न्यूनतम**: **8 GB VRAM** से चलता है (शेष सिस्टम RAM में ऑफ़लोड करके); 16 GB कार्ड पूरा 250K संदर्भ चला सकता है, लगभग **15.5 GB** VRAM मापा गया
- **सात-आयाम तर्क + LOOP**: कार्य की जटिलता के अनुसार संरचित सोच को अनुकूलित करता है और जटिल कार्यों की स्वतः जाँच करता है
- **विज़न**: स्थानीय स्क्रीनशॉट और चार्ट पढ़ता है
- **बहुभाषी**: Qwen3.6 आधार के **201 भाषाओं और बोलियों** को प्राप्त करता है; **चीनी और अंग्रेज़ी समझने की क्षमता उत्कृष्ट है**

## तकनीकी विशिष्टताएँ

| मद | मान |
| --- | --- |
| बेस मॉडल | Occamy-1.0-35B-A3B (Qwen3.6-35B-A3B आर्किटेक्चर) |
| पैरामीटर | 35B MoE |
| क्वांटाइज़ेशन | MoziSmartBit हाइब्रिड (IQ3_XXS एक्सपर्ट लेयर + occamy imatrix) |
| क्वांटाइज़ेशन गुणवत्ता | PPL 8.3044 (BF16 की तुलना में +0.47%) |
| संदर्भ लंबाई | 256K (262,144 टोकन) |
| मुख्य फ़ाइल आकार | **13.95 GB** |
| विज़न फ़ाइल | 0.61 GB (Q8_0 mmproj) |
| चैट टेम्पलेट | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| न्यूनतम VRAM | **8 GB** (ऑफ़लोड के साथ) |
| अनुशंसित VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| स्पेक्युलेटिव डिकोडिंग | **असमर्थित (MTP हेड नहीं, बंद रखें)** |
| लाइसेंस | व्यावसायिक उपयोग के लिए मुफ़्त |

## VRAM और संदर्भ प्रीसेट

| VRAM | संदर्भ | KV कैश | टिप्पणी |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | लेयर को RAM में ऑफ़लोड करता है; धीमा पर काम करता है |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + विज़न | q4_0 | सबसे सुरक्षित |

> KV कैश `q4_0` ही होना चाहिए। `q8_0` VRAM इतना बढ़ा देता है कि 16 GB कार्ड में नहीं समाएगा।

## अनुशंसित पैरामीटर

```text
context length : 262144 (250K पूरा संदर्भ)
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

> **You MUST pass the template** — without it llama.cpp may fail to start or emit malformed output: `--chat-template-file MoziAier-35B-V3.9-chat-template.jinja`.
> The GGUF does carry `tokenizer.chat_template`, but llama.cpp does not reliably accept it, and clients (LM Studio / Ollama / Jan) do not read it automatically.

### Ollama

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

1. GGUF और mmproj फ़ाइल को एक ही फ़ोल्डर में रखें
2. LM Studio को उस फ़ोल्डर की ओर इंगित करें और GGUF लोड करें
3. संदर्भ 262144 पर सेट करें, KV कैश गुणवत्ता Q4_0 रखें, और स्पेक्युलेटिव डिकोडिंग बंद रखें

## मूल्यांकन

यह रिलीज़ **Occamy-1.0** मूल्यांकन आधार का पालन करती है (बेस मॉडल बदल गया है, इसलिए V3.8 के Ornith-1.5 आँकड़े सीधे तुलनीय नहीं हैं):

| मद | परिणाम |
| --- | --- |
| सामान्य क्षमता | MoziAier-35B-3.9 आधिकारिक परिणाम (MMLU / GSM8K / HumanEval आदि) |
| क्वांटाइज़ेशन हानि | PPL 8.3044, BF16 की तुलना में केवल +0.47% |
| लंबा संदर्भ | 250K-श्रेणी संदर्भ स्ट्रेस टेस्ट पास; रखे गए तथ्य सटीक रूप से याद किए गए |
| टूल कॉलिंग | सही सिंगल-टर्न और मल्टी-टर्न प्रारूप, समानांतर कॉल समर्थित |
| विज़न | स्क्रीनशॉट समझ और चार्ट पठन सत्यापित |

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


## डाउनलोड

| फ़ाइल | आकार | टिप्पणी |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | मुख्य मॉडल, **टेम्पलेट अंतर्निहित** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | विज़न प्रोजेक्टर (केवल यदि आपको छवियाँ चाहिए) |

## त्वरित शुरुआत

### 1. डाउनलोड करें

दोनों फ़ाइलें HuggingFace, ModelScope या GitHub से एक ही फ़ोल्डर में प्राप्त करें।

### 2. सर्वर शुरू करें

ऊपर दिया गया llama.cpp कमांड उपयोग करें; डिफ़ॉल्ट पोर्ट 20016 है।

### 3. इसे कॉल करें

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### निर्देशिका लेआउट

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## V3.8 से अंतर

| मद | V3.8 | V3.9 |
| --- | --- | --- |
| बेस मॉडल | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| मुख्य फ़ाइल आकार | सामान्य Q4_K_M लगभग 21~22 GB | **13.95 GB** |
| MTP | शामिल | **कोई नहीं** |
| चैट टेम्पलेट | बाहरी jinja | In GGUF + **separate `.jinja` to configure** |
| लंबी अवधि के कार्य | आधार रेखा | **मुख्य उन्नयन** |
| न्यूनतम VRAM | 20 GB+ | **8 GB** (ऑफ़लोड के साथ) |

## लाइसेंस

Occamy-1.0 से व्युत्पन्न; इस रिपॉज़िटरी की `LICENSE` और `NOTICE` देखें। व्यावसायिक उपयोग के लिए मुफ़्त। पुनर्वितरण करते समय इस README और लाइसेंस फ़ाइलों को बनाए रखें।

## अस्वीकरण

मॉडल का आउटपुट प्रायिकतात्मक है और इसमें त्रुटियाँ हो सकती हैं। वित्त, चिकित्सा या कानूनी परिवेश में उपयोग किए जाने वाले आउटपुट की समीक्षा योग्य पेशेवरों से कराएँ। उपयोगकर्ता आउटपुट के अपने उपयोग के लिए स्वयं उत्तरदायी हैं।

## संपर्क

- लेखक: चेन युमो
- टीम: MoziAier
- रिपॉज़िटरी: HuggingFace, ModelScope और GitHub पर प्रकाशित
