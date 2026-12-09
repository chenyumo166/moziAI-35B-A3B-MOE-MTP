---
language:
  - ar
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

# MoziAier-35B-V3.9 — نموذج MoE متعدد الوسائط مجاني وقابل للنشر محليًا، مصمم للمهام طويلة الأفق

العربية (هذه الصفحة) | [English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## نظرة عامة

MoziAier-35B-V3.9 هو نموذج لغوي كبير (LLM) متعدد الوسائط، مفتوح وقابل للنشر محليًا، من تطوير فريق MoziAier. يدعم الرؤية واستدعاء الأدوات، ويعمل على بطاقات الرسوميات الاستهلاكية.

يستبدل هذا الإصدار النموذج الأساسي بـ **Occamy-1.0-35B-A3B** (35B MoE بمعمارية Qwen3.6-35B-A3B)، ويدمجه مع منهجية التدريب، وإطار التفكير السباعي الأبعاد، وآلية LOOP للوكلاء، وخوارزمية التكميم الهجين متعدد المستويات من الجيل الجديد **MoziSmartBit**.

تغيّرت ثلاثة أمور مقارنةً بـ V3.8:

1. **قدرة المهام طويلة الأفق هي الترقية الأبرز** — تبقى المهام متعددة الخطوات مستقرة عبر سياق من فئة 250K، وهو ما يناسب الوكلاء الذين يجب أن ينفذوا عشرات من استدعاءات الأدوات، أو تحليل مستندات طويلة، أو أعمال هندسية عبر ملفات متعددة دون فقدان الخيط.
2. **ترقية التكميم الهجين مع ملف أصغر** — بعد التكميم الهجين المطوَّر داخليًا يصبح ملف النموذج **13.95 GB** فقط، بينما يبلغ Q4_K_M المعتاد نحو 21~22 GB؛ أي أن حجم النشر ينخفض بنحو 8~9 GB لنفس MoE البالغ 35 مليار معلمة.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**تاريخ الإصدار: 2026-11-23** | **الإصدار: V3.9**

## أبرز المزايا

- **المهام طويلة الأفق (جوهر هذا الإصدار)**: تنفيذ متعدد الخطوات أكثر استقرارًا عبر سياق من فئة 250K
- **بصمة أصغر**: 13.95 GB (تكميم هجين IQ3_XXS)، بينما يبلغ Q4_K_M المعتاد نحو 21~22 GB، أي انخفاض في حجم النشر بنحو 8~9 GB
- **حد أدنى أقل لذاكرة VRAM**: يعمل ابتداءً من **8 GB VRAM** (مع تفريغ الباقي إلى ذاكرة النظام)؛ وبطاقة 16 GB يمكنها تشغيل السياق الكامل 250K، ويقيس ذلك نحو **15.5 GB** من VRAM في الاختبار الفعلي
- **تفكير سباعي الأبعاد + LOOP**: يلائم التفكير المنظم مع تعقيد المهمة ويتحقق ذاتيًا من الأعمال المعقدة
- **الرؤية**: يقرأ لقطات الشاشة والرسوم البيانية المحلية
- **متعدد اللغات**: يرث تغطية **201 لغة ولهجة** من أساس Qwen3.6؛ **فهم ممتاز للصينية والإنجليزية**

## المواصفات الفنية

| البند | القيمة |
| --- | --- |
| النموذج الأساسي | Occamy-1.0-35B-A3B (معمارية Qwen3.6-35B-A3B) |
| المعلمات | 35B MoE |
| التكميم | MoziSmartBit هجين (طبقات الخبراء IQ3_XXS + occamy imatrix) |
| جودة التكميم | PPL 8.3044 (+0.47% مقارنةً بـ BF16) |
| طول السياق | 256K (262,144 رمزًا) |
| حجم الملف الرئيسي | **13.95 GB** |
| ملف الرؤية | 0.61 GB (Q8_0 mmproj) |
| قالب المحادثة | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| الحد الأدنى لذاكرة VRAM | **8 GB** (مع التفريغ) |
| VRAM الموصى بها | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| فك الترميز التخميني | **غير مدعوم (لا رأس MTP، أبقِه مغلقًا)** |
| الترخيص | مجاني للاستخدام التجاري |

## إعدادات VRAM والسياق المسبقة

| VRAM | السياق | ذاكرة KV | ملاحظة |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | يفرّغ الطبقات إلى RAM؛ أبطأ لكنه يعمل |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + الرؤية | q4_0 | الأكثر أمانًا |

> يجب أن تكون ذاكرة KV من نوع `q4_0`. رفع `q8_0` يزيد VRAM بما يكفي لأن لا تستوعبها بطاقة 16 GB.

## المعلمات الموصى بها

```text
context length : 262144 (250K سياق كامل)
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

1. ضع ملف GGUF وملف mmproj في المجلد نفسه
2. وجّه LM Studio إلى ذلك المجلد وحمّل ملف GGUF
3. اضبط السياق على 262144، وجودة ذاكرة KV على Q4_0، وأبقِ فك الترميز التخميني مغلقًا

## التقييم

يتبع هذا الإصدار خط أساس تقييم **Occamy-1.0** (تغيّر النموذج الأساسي، لذا أرقام Ornith-1.5 في V3.8 غير قابلة للمقارنة المباشرة):

| البند | النتيجة |
| --- | --- |
| القدرة العامة | نتائج MoziAier-35B-3.9 الرسمية (MMLU / GSM8K / HumanEval وغيرها) |
| خسارة التكميم | PPL 8.3044، بزيادة +0.47% فقط مقارنةً بـ BF16 |
| السياق الطويل | اجتاز اختبار ضغط سياق من فئة 250K؛ واستُرجعت الحقائق المزروعة بدقة |
| استدعاء الأدوات | تنسيق صحيح للدور الواحد والمتعدد، مع دعم الاستدعاءات المتوازية |
| الرؤية | تم التحقق من فهم لقطات الشاشة وقراءة الرسوم البيانية |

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


## التنزيلات

| الملف | الحجم | ملاحظة |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | النموذج الرئيسي، **القالب مضمّن** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | مُسقِط الرؤية (فقط إذا احتجت إلى الصور) |

## البدء السريع

### 1. التنزيل

نزّل الملفين من HuggingFace أو ModelScope أو GitHub إلى مجلد واحد.

### 2. تشغيل الخادم

استخدم أمر llama.cpp أعلاه؛ المنفذ الافتراضي هو 20016.

### 3. استدعاؤه

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### بنية المجلد

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## الفروق عن V3.8

| البند | V3.8 | V3.9 |
| --- | --- | --- |
| النموذج الأساسي | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| حجم الملف الرئيسي | Q4_K_M المعتاد نحو 21~22 GB | **13.95 GB** |
| MTP | مضمّن | **لا يوجد** |
| قالب المحادثة | jinja خارجي | In GGUF + **separate `.jinja` to configure** |
| المهام طويلة الأفق | خط الأساس | **ترقية جوهرية** |
| الحد الأدنى لذاكرة VRAM | 20 GB+ | **8 GB** (مع التفريغ) |

## الترخيص

مشتق من Occamy-1.0؛ راجع `LICENSE` و`NOTICE` في هذا المستودع. مجاني للاستخدام التجاري. احتفظ بهذا README وملفات الترخيص عند إعادة التوزيع.

## إخلاء المسؤولية

مخرجات النموذج احتمالية وقد تحتوي على أخطاء. اطلب من مختصين مؤهلين مراجعة المخرجات المستخدمة في السياقات المالية أو الطبية أو القانونية. المستخدمون مسؤولون عن طريقة استخدامهم للمخرجات.

## التواصل

- المؤلف: MoziAier
- الفريق: MoziAier
- المستودعات: منشورة على HuggingFace وModelScope وGitHub
