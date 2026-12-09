---
language:
  - nl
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

# MoziAier-35B-V3.9 - een gratis, lokaal implementeerbaar multimodaal MoE-model voor langlopende taken

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | Nederlands (deze pagina) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Overzicht

MoziAier-35B-V3.9 is een open, lokaal implementeerbaar multimodaal LLM van het team van MoziAier. Het ondersteunt vision en tool calling en draait op consumenten-GPU's.

Deze release stapt over op **Occamy-1.0-35B-A3B** (35B MoE, architectuur Qwen3.6-35B-A3B) en combineert die met de eigen trainingsmethodologie, het zeven-dimensies-redeneerframework, het agent-LOOP-mechanisme en het nieuwe generatie hybride multi-niveau kwantisatie-algoritme **MoziSmartBit**.

Drie dingen zijn veranderd ten opzichte van V3.8:

1. **Langlopende taken zijn de belangrijkste upgrade** - meerstaps taken blijven stabiel over een context van de 250K-klasse, wat geschikt is voor agents die tientallen tool calls, lange documentanalyses of bestandoverschrijdend engineeringwerk moeten uitvoeren zonder de draad kwijt te raken.
2. **Hybride kwantisatie verder verbeterd, kleiner bestand** - na de eigen hybride kwantisatie is het modelbestand slechts **13.95 GB**, terwijl gewone Q4_K_M ongeveer 21~22 GB is; voor dezelfde MoE met 35 miljard parameters is de landingsgrootte ongeveer 8~9 GB kleiner.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Releasedatum: 2026-11-23** | **Versie: V3.9**

## Hoogtepunten

- **Langlopende taken (kern van deze release)**: stabielere meerstaps uitvoering over een context van de 250K-klasse
- **Kleinere omvang**: 13.95 GB (hybride kwantisatie IQ3_XXS), terwijl gewone Q4_K_M ongeveer 21~22 GB is; de landingsgrootte is ongeveer 8~9 GB kleiner
- **Lagere VRAM-drempel**: draait vanaf **8 GB VRAM** (de rest wordt naar systeem-RAM geoffload); een kaart van 16 GB haalt een volledige context van 250K, gemeten ongeveer **15.5 GB** VRAM
- **Zeven-dimensies-redeneren + LOOP**: past gestructureerd denken aan op de taakcomplexiteit en controleert complex werk zelf
- **Vision**: leest lokale screenshots en grafieken
- **Meertalig**: erft de **201 talen en dialecten** van de Qwen3.6-basis; **zeer goed begrip van Chinees en Engels**

## Technische specificaties

| Item | Waarde |
| --- | --- |
| Basismodel | Occamy-1.0-35B-A3B (architectuur Qwen3.6-35B-A3B) |
| Parameters | 35B MoE |
| Kwantisatie | MoziSmartBit hybride (IQ3_XXS expertlagen + occamy imatrix) |
| Kwantisatiekwaliteit | PPL 8.3044 (+0.47% vs BF16) |
| Contextlengte | 256K (262,144 tokens) |
| Grootte hoofdbestand | **13.95 GB** |
| Vision-bestand | 0.61 GB (Q8_0 mmproj) |
| Chat-template | **Ingebouwd in GGUF** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| Minimale VRAM | **8 GB** (met offload) |
| Aanbevolen VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Speculatief decoderen | **Niet ondersteund (geen MTP-head, uitgeschakeld houden)** |
| Licentie | Gratis voor commercieel gebruik |

## VRAM- en contextpresets

| VRAM | Context | KV-cache | Opmerking |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Offloadt lagen naar RAM; langzamer maar werkt |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + vision | q4_0 | Veiligst |

> De KV-cache moet `q4_0` zijn. `q8_0` verhoogt het VRAM-gebruik zo sterk dat een kaart van 16 GB het niet haalt.

## Aanbevolen parameters

```text
context length : 262144 (250K volledige context)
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

1. Zet de GGUF en het mmproj-bestand in dezelfde map
2. Wijs LM Studio naar die map en laad de GGUF
3. Zet de context op 262144, de KV-cachekwaliteit op Q4_0 en houd speculatief decoderen uitgeschakeld

## Evaluatie

Deze release volgt de evaluatiebasislijn van **Occamy-1.0** (het basismodel is gewijzigd, dus de Ornith-1.5-cijfers van V3.8 zijn niet direct vergelijkbaar):

| Item | Resultaat |
| --- | --- |
| Algemene capaciteit | Officiële resultaten van MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval en andere) |
| Kwantisatieverlies | PPL 8.3044, slechts +0.47% vs BF16 |
| Lange context | Stresstest met context van de 250K-klasse geslaagd; geplante feiten correct teruggehaald |
| Tool calling | Correct formaat voor één en meerdere beurten, parallelle aanroepen ondersteund |
| Vision | Begrip van screenshots en lezen van grafieken geverifieerd |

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

| Bestand | Grootte | Opmerking |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Hoofdmodel, **template ingebouwd** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Vision-projector (alleen als je afbeeldingen nodig hebt) |

## Snel starten

### 1. Downloaden

Haal beide bestanden van HuggingFace, ModelScope of GitHub en zet ze in één map.

### 2. De server starten

Gebruik het llama.cpp-commando hierboven; de standaardpoort is 20016.

### 3. Aanroepen

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Mappenstructuur

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Verschillen met V3.8

| Item | V3.8 | V3.9 |
| --- | --- | --- |
| Basismodel | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Grootte hoofdbestand | Ongeveer 21~22 GB (gewone Q4_K_M) | **13.95 GB** |
| MTP | Inbegrepen | **Geen** |
| Chat-template | Extern jinja | **Ingebouwd in GGUF + aparte .jinja (expliciet opgeven)** |
| Langlopende taken | Basislijn | **Kernupgrade** |
| Minimale VRAM | 20 GB+ | **8 GB** (met offload) |

## Licentie

Afgeleid van Occamy-1.0; zie `LICENSE` en `NOTICE` in deze repository. Gratis voor commercieel gebruik. Behoud deze README en de licentiebestanden bij herdistributie.

## Disclaimer

De uitvoer van het model is probabilistisch en kan fouten bevatten. Laat uitvoer die gebruikt wordt in financiële, medische of juridische context beoordelen door gekwalificeerde professionals. Gebruikers zijn verantwoordelijk voor hoe zij de uitvoer gebruiken.

## Contact

- Auteur: MoziAier
- Team: MoziAier
- Repository's: gepubliceerd op HuggingFace, ModelScope en GitHub
