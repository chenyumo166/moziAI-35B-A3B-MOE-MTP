---
language:
  - de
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

# MoziAier-35B-V3.9 – ein freies, lokal einsetzbares multimodales MoE-Modell für langfristige Aufgaben (Long-Horizon)

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | Deutsch (diese Seite) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Überblick

MoziAier-35B-V3.9 ist ein offenes, lokal einsetzbares multimodales LLM aus dem Team von MoziAier. Es unterstützt Vision und Tool-Calling und läuft auf Consumer-GPUs.

Dieses Release wechselt die Basis auf **Occamy-1.0-35B-A3B** (35B MoE, Architektur Qwen3.6-35B-A3B) und kombiniert sie mit der eigenen Trainingsmethodik des Teams, dem Reasoning-Framework mit sieben Dimensionen, dem Agent-LOOP-Mechanismus und dem neuartigen hybriden Mehrstufen-Quantisierungsalgorithmus **MoziSmartBit**.

Drei Dinge haben sich gegenüber V3.8 geändert:

1. **Die Fähigkeit für langfristige Aufgaben ist das zentrale Upgrade** – mehrstufige Aufgaben bleiben über einen Kontext der 250K-Klasse hinweg stabil; das passt zu Agents, die dutzende Tool-Aufrufe, lange Dokumentanalysen oder dateiübergreifende Engineering-Arbeit erledigen müssen, ohne den Faden zu verlieren.
2. **Hybrid-Quantisierung verbessert, kleinere Datei** – nach der eigenen Hybrid-Quantisierung ist die Modelldatei nur **13.95 GB** groß, während Q4_K_M üblicherweise etwa 21–22 GB belegt; bei gleichem 35B-MoE sinkt die Auslieferungsgröße um rund 8–9 GB.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Veröffentlichungsdatum: 2026-11-23** | **Version: V3.9**

## Highlights

- **Langfristige Aufgaben (Kern dieses Releases)**: gleichmäßigere mehrstufige Ausführung über einen Kontext der 250K-Klasse
- **Geringerer Platzbedarf**: **13.95 GB** (IQ3_XXS-Hybrid-Quantisierung), während reguläres Q4_K_M etwa 21–22 GB belegt; die Auslieferungsgröße sinkt um rund 8–9 GB
- **Niedrigere VRAM-Untergrenze**: läuft ab **8 GB VRAM** (der Rest wird in den System-RAM ausgelagert); eine 16-GB-Karte schafft den vollen 250K-Kontext, gemessen etwa **15.5 GB** VRAM
- **Reasoning mit sieben Dimensionen + LOOP**: passt strukturiertes Denken an die Aufgabenkomplexität an und prüft komplexe Arbeit selbst nach
- **Vision**: liest lokale Screenshots und Diagramme
- **Mehrsprachig**: erbt die **201 Sprachen und Dialekte** der Qwen3.6-Basis; **sehr gutes Verständnis von Chinesisch und Englisch**

## Technische Spezifikationen

| Punkt | Wert |
| --- | --- |
| Basismodell | Occamy-1.0-35B-A3B (Architektur Qwen3.6-35B-A3B) |
| Parameter | 35B MoE |
| Quantisierung | MoziSmartBit hybrid (IQ3_XXS-Expert-Layer + occamy imatrix) |
| Quantisierungsqualität | PPL 8.3044 (+0.47% gegenüber BF16) |
| Kontextlänge | 256K (262,144 Tokens) |
| Größe der Hauptdatei | **13.95 GB** |
| Vision-Datei | 0.61 GB (Q8_0 mmproj) |
| Chat-Template | **in GGUF eingebettet** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| Minimaler VRAM | **8 GB** (mit Offload) |
| Empfohlener VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Speculative Decoding | **nicht unterstützt (kein MTP-Head, ausgeschaltet lassen)** |
| Lizenz | kostenlos für kommerzielle Nutzung |

## VRAM- und Kontext-Presets

| VRAM | Kontext | KV-Cache | Hinweis |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Lagert Layer in den RAM aus; langsamer, funktioniert aber |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + Vision | q4_0 | Am sichersten |

> Der KV-Cache muss `q4_0` sein. `q8_0` erhöht den VRAM so weit, dass es auf eine 16-GB-Karte nicht mehr passt.

## Empfohlene Parameter

```text
context length : 262144 (250K voller Kontext)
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

1. Legen Sie die GGUF und die mmproj-Datei im selben Ordner ab
2. Richten Sie LM Studio auf diesen Ordner und laden Sie die GGUF
3. Stellen Sie den Kontext auf 262144, die KV-Cache-Qualität auf Q4_0 und lassen Sie Speculative Decoding aus

## Evaluation

Dieses Release folgt der Evaluationsbasis von **Occamy-1.0** (das Basismodell hat sich geändert, daher sind die Ornith-1.5-Werte von V3.8 nicht direkt vergleichbar):

| Punkt | Ergebnis |
| --- | --- |
| Allgemeine Fähigkeiten | MoziAier-35B-3.9-Evaluationsbasis (MMLU / GSM8K / HumanEval und weitere) |
| Quantisierungsverlust | PPL 8.3044, nur +0.47% gegenüber BF16 |
| Langkontext | Stresstest mit Kontext der 250K-Klasse bestanden; eingepflanzte Fakten präzise erinnert |
| Tool-Calling | Korrektes Format für Einzel- und Mehrfachrunden, parallele Aufrufe unterstützt |
| Vision | Verständnis von Screenshots und Lesen von Diagrammen verifiziert |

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

| Datei | Größe | Hinweis |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Hauptmodell, **Template eingebettet** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Vision-Projektor (nur wenn Sie Bilder benötigen) |

## Schnellstart

### 1. Herunterladen

Holen Sie beide Dateien von HuggingFace, ModelScope oder GitHub in einen Ordner.

### 2. Server starten

Verwenden Sie den oben genannten llama.cpp-Befehl; der Standardport ist 20016.

### 3. Aufrufen

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Verzeichnisstruktur

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Unterschiede zu V3.8

| Punkt | V3.8 | V3.9 |
| --- | --- | --- |
| Basismodell | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Größe der Hauptdatei | reguläres Q4_K_M ca. 21–22 GB | **13.95 GB** |
| MTP | enthalten | **kein** |
| Chat-Template | externes jinja | **in GGUF eingebettet + separate .jinja (explizit anzugeben)** |
| Langfristige Aufgaben | Referenz | **zentrales Upgrade** |
| Minimaler VRAM | 20 GB+ | **8 GB** (mit Offload) |

## Lizenz

Abgeleitet von Occamy-1.0; siehe `LICENSE` und `NOTICE` in diesem Repository. Kostenlos für kommerzielle Nutzung. Behalten Sie diese README und die Lizenzdateien bei der Weitergabe bei.

## Haftungsausschluss

Die Ausgabe des Modells ist probabilistisch und kann Fehler enthalten. Lassen Sie Ergebnisse, die in Finanz-, Medizin- oder Rechtskontexten verwendet werden, von qualifizierten Fachleuten prüfen. Die Nutzer sind dafür verantwortlich, wie sie die Ausgabe verwenden.

## Kontakt

- Autor: MoziAier
- Team: MoziAier
- Repositories: veröffentlicht auf HuggingFace, ModelScope und GitHub