---
language:
  - it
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

# MoziAier-35B-V3.9 – un modello MoE multimodale gratuito e distribuibile in locale, progettato per attività a lungo orizzonte

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | Italiano (pagina corrente) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Panoramica

MoziAier-35B-V3.9 è un LLM multimodale aperto e distribuibile in locale, sviluppato dal team di MoziAier. Supporta la visione e il tool calling e gira su GPU consumer.

Questa release passa la base a **Occamy-1.0-35B-A3B** (MoE da 35B, architettura Qwen3.6-35B-A3B) e la combina con la metodologia di addestramento proprietaria del team, il framework di ragionamento a sette dimensioni, il meccanismo LOOP per agent e il nuovo algoritmo di quantizzazione ibrida multi-livello **MoziSmartBit**.

Rispetto a V3.8 sono cambiate tre cose:

1. **La capacità di gestire attività a lungo orizzonte è l'aggiornamento principale** – le attività multi-step restano stabili su un contesto di classe 250K, il che si adatta ad agent che devono eseguire decine di chiamate di tool, analizzare documenti lunghi o lavorare su più file senza perdere il filo.
2. **Quantizzazione ibrida migliorata, file più piccolo** – con la quantizzazione ibrida proprietaria il file del modello occupa solo **13.95 GB**, mentre un Q4_K_M normale arriva a circa 21~22 GB; per lo stesso MoE da 35 miliardi di parametri il peso su disco scende di circa 8~9 GB.
3. **Chat template già incorporato** – il template è scritto direttamente nel file GGUF (9 654 caratteri), ma **il comportamento del client non può fare affidamento sul valore incorporato**: scarica il `.jinja` fornito e passa esplicitamente `--chat-template-file`, altrimenti llama.cpp potrebbe non avviarsi o produrre un formato errato.

**Data di rilascio: 2026-11-23** | **Versione: V3.9**

## Punti salienti

- **Attività a lungo orizzonte (nucleo di questa release)**: esecuzione multi-step più stabile su un contesto di classe 250K
- **Ingombro ridotto**: 13.95 GB (quantizzazione ibrida IQ3_XXS), circa 21~22 GB per un Q4_K_M normale, circa 8~9 GB in meno su disco
- **Soglia VRAM più bassa**: parte da **8 GB di VRAM** (il resto viene spostato nella RAM di sistema); una scheda da 16 GB può gestire il contesto completo da 250K, con circa **15.5 GB** di VRAM misurati
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.
- **Ragionamento a sette dimensioni + LOOP**: adatta il pensiero strutturato alla complessità del compito e verifica autonomamente il lavoro complesso
- **Visione**: legge screenshot e grafici locali
- **Multilingue**: eredita le **201 lingue e dialetti** della base Qwen3.6; **ottima comprensione di cinese e inglese**

## Specifiche tecniche

| Voce | Valore |
| --- | --- |
| Modello base | Occamy-1.0-35B-A3B (architettura Qwen3.6-35B-A3B) |
| Parametri | MoE da 35B |
| Quantizzazione | Ibrida MoziSmartBit (livelli expert IQ3_XXS + imatrix occamy) |
| Qualità della quantizzazione | PPL 8.3044 (+0.47% rispetto a BF16) |
| Lunghezza del contesto | 256K (262,144 token) |
| Dimensione del file principale | **13.95 GB** |
| File di visione | 0.61 GB (mmproj Q8_0) |
| Chat template | **Incorporato nel GGUF** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| VRAM minima | **8 GB** (con offload) |
| VRAM consigliata | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Speculative decoding | **Non supportato (nessun head MTP, tenere disattivato)** |
| Licenza | Gratuito per uso commerciale |

## Preset di VRAM e contesto

| VRAM | Contesto | KV cache | Nota |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Sposta i livelli nella RAM; più lento ma funziona |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + visione | q4_0 | La soluzione più sicura |

> La KV cache deve essere `q4_0`. `q8_0` aumenta la VRAM a tal punto che una scheda da 16 GB non ce la fa.

## Parametri consigliati

```text
context length : 262144 (250K contesto completo)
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

1. Metti il GGUF e il file mmproj nella stessa cartella
2. Indica quella cartella a LM Studio e carica il GGUF
3. Imposta il contesto a 262144, la qualità della KV cache a Q4_0 e lascia disattivato lo speculative decoding

## Valutazione

Questa release segue la baseline di valutazione **Occamy-1.0** (il modello base è cambiato, quindi i numeri Ornith-1.5 di V3.8 non sono direttamente confrontabili):

| Voce | Risultato |
| --- | --- |
| Capacità generale | Risultati ufficiali di MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval e altri) |
| Perdita di quantizzazione | PPL 8.3044, solo +0.47% rispetto a BF16 |
| Contesto lungo | Stress test su contesto di classe 250K superato; fatti inseriti richiamati con precisione |
| Tool calling | Formato corretto a turno singolo e a più turni, chiamate parallele supportate |
| Visione | Comprensione degli screenshot e lettura dei grafici verificate |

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


## Download

| File | Dimensione | Nota |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Modello principale, **template incorporato** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Proiettore di visione (solo se servono immagini) |

## Avvio rapido

### 1. Scarica

Scarica entrambi i file da HuggingFace, ModelScope o GitHub in un'unica cartella.

### 2. Avvia il server

Usa il comando llama.cpp qui sopra; la porta predefinita è 20016.

### 3. Chiamalo

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Struttura delle directory

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Differenze rispetto a V3.8

| Voce | V3.8 | V3.9 |
| --- | --- | --- |
| Modello base | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Dimensione del file principale | Q4_K_M normale circa 21~22 GB | **13.95 GB** |
| MTP | Incluso | **Nessuno** |
| Chat template | jinja esterno | **Incorporato nel GGUF + .jinja separato (da specificare esplicitamente)** |
| Attività a lungo orizzonte | Baseline | **Aggiornamento principale** |
| VRAM minima | 20 GB+ | **8 GB** (con offload) |

## Licenza

Derivato da Occamy-1.0; vedi `LICENSE` e `NOTICE` in questo repository. Gratuito per uso commerciale. Conserva questo README e i file di licenza quando ridistribuisci.

## Disclaimer

L'output del modello è probabilistico e può contenere errori. Fai rivedere da professionisti qualificati gli output usati in ambito finanziario, medico o legale. Gli utenti sono responsabili del modo in cui usano l'output.

## Contatti

- Autore: MoziAier
- Team: MoziAier
- Repository: pubblicati su HuggingFace, ModelScope e GitHub