---
language:
  - fr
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

# MoziAier-35B-V3.9 - un modèle MoE multimodal gratuit, déployable localement, conçu pour les tâches à long horizon

Français (cette page) | [English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Vue d'ensemble

MoziAier-35B-V3.9 est un LLM multimodal ouvert et déployable localement, développé par l'équipe de MoziAier. Il prend en charge la vision et l'appel d'outils, et fonctionne sur des GPU grand public.

Cette version remplace la base par **Occamy-1.0-35B-A3B** (MoE 35B, architecture Qwen3.6-35B-A3B) et la combine avec sa méthodologie d'entraînement, son cadre de raisonnement en sept dimensions, le mécanisme LOOP des agents et l'algorithme de quantification hybride multi-niveaux de nouvelle génération **MoziSmartBit**.

Trois changements par rapport à V3.8 :

1. **La capacité sur les tâches à long horizon est l'amélioration phare** - les tâches multi-étapes restent stables sur un contexte de classe 250K, ce qui convient aux agents qui doivent enchaîner des dizaines d'appels d'outils, analyser de longs documents ou mener un travail d'ingénierie multi-fichiers sans perdre le fil.
2. **Quantification hybride encore affinée, fichier plus compact** - après notre quantification hybride maison, le fichier du modèle ne pèse que **13.95 GB**, contre environ 21~22 GB pour un Q4_K_M standard ; pour un MoE de 35 milliards de paramètres identique, le volume embarqué diminue d'environ 8~9 GB.
3. **Template de chat intégré** - le template est écrit directement dans le fichier GGUF (9 654 caractères), mais **il ne faut pas se fier à la valeur intégrée** : téléchargez le `.jinja` fourni et passez explicitement `--chat-template-file`, sinon llama.cpp peut échouer au démarrage ou produire un format incorrect.

**Date de sortie : 2026-11-23** | **Version : V3.9**

## Points forts

- **Tâches à long horizon (cœur de cette version)** : exécution multi-étapes plus stable sur un contexte de classe 250K
- **Empreinte réduite** : 13.95 GB (quantification hybride IQ3_XXS), contre environ 21~22 GB pour un Q4_K_M standard, soit environ 8~9 GB de moins une fois déployé
- **Plancher de VRAM plus bas** : fonctionne à partir de **8 GB de VRAM** (le reste est déporté vers la RAM système) ; une carte de 16 GB peut activer le contexte complet de 250K, soit environ **15,5 GB** de VRAM mesurés
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.
- **Raisonnement en sept dimensions + LOOP** : adapte la réflexion structurée à la complexité de la tâche et autocontrôle les travaux complexes
- **Vision** : lit les captures d'écran et les graphiques locaux
- **Multilingue** : hérite des **201 langues et dialectes** de la base Qwen3.6 ; **excellente compréhension du chinois et de l'anglais**

## Spécifications techniques

| Élément | Valeur |
| --- | --- |
| Modèle de base | Occamy-1.0-35B-A3B (architecture Qwen3.6-35B-A3B) |
| Paramètres | MoE 35B |
| Quantification | Hybride MoziSmartBit (couches d'experts IQ3_XXS + imatrix occamy) |
| Qualité de quantification | PPL 8.3044 (+0.47% par rapport à BF16) |
| Longueur de contexte | 256K (262,144 tokens) |
| Taille du fichier principal | **13.95 GB** |
| Fichier vision | 0.61 GB (mmproj Q8_0) |
| Template de chat | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| VRAM minimale | **8 GB** (avec déport) |
| VRAM recommandée | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Décodification spéculative | **Non prise en charge (pas de tête MTP, à laisser désactivée)** |
| Licence | Utilisation commerciale gratuite |

## Préréglages VRAM et contexte

| VRAM | Contexte | Cache KV | Remarque |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Déporte des couches vers la RAM ; plus lent mais fonctionnel |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + vision | q4_0 | Le plus sûr |

> Le cache KV doit être `q4_0`. `q8_0` augmente suffisamment la VRAM pour qu'une carte de 16 GB ne suffise plus.

## Paramètres recommandés

```text
context length : 262144 (contexte complet 250K)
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

1. Placez le GGUF et le fichier mmproj dans le même dossier
2. Pointez LM Studio vers ce dossier et chargez le GGUF
3. Réglez le contexte sur 262144, la qualité du cache KV sur Q4_0 et laissez la décodification spéculative désactivée

## Évaluation

Cette version suit la base d'évaluation **Occamy-1.0** (le modèle de base a changé, les chiffres Ornith-1.5 de V3.8 ne sont donc pas directement comparables) :

| Élément | Résultat |
| --- | --- |
| Capacité générale | Résultats d'évaluation MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval et autres) |
| Perte de quantification | PPL 8.3044, seulement +0.47% par rapport à BF16 |
| Contexte long | Test de résistance sur contexte de classe 250K réussi ; faits plantés rappelés avec précision |
| Appel d'outils | Format mono-tour et multi-tours correct, appels parallèles pris en charge |
| Vision | Compréhension de captures d'écran et lecture de graphiques vérifiées |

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


## Téléchargements

| Fichier | Taille | Remarque |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Modèle principal, **template intégré** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Projecteur vision (uniquement si vous avez besoin d'images) |

## Démarrage rapide

### 1. Téléchargement

Récupérez les deux fichiers depuis HuggingFace, ModelScope ou GitHub dans un même dossier.

### 2. Lancer le serveur

Utilisez la commande llama.cpp ci-dessus ; le port par défaut est 20016.

### 3. L'appeler

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Arborescence

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Différences par rapport à V3.8

| Élément | V3.8 | V3.9 |
| --- | --- | --- |
| Modèle de base | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Taille du fichier principal | Environ 21~22 GB (Q4_K_M standard) | **13.95 GB** |
| MTP | Inclus | **Aucun** |
| Template de chat | jinja externe | In GGUF + **separate `.jinja` to configure** |
| Tâches à long horizon | Référence | **Amélioration majeure** |
| VRAM minimale | 20 GB+ | **8 GB** (avec déport) |

## Licence

Dérivé d'Occamy-1.0 ; voir `LICENSE` et `NOTICE` dans ce dépôt. Utilisation commerciale gratuite. Conservez ce README et les fichiers de licence lors de la redistribution.

## Avertissement

La sortie du modèle est probabiliste et peut contenir des erreurs. Faites relire par des professionnels qualifiés les sorties utilisées dans un contexte financier, médical ou juridique. Les utilisateurs sont responsables de l'usage qu'ils font de la sortie.

## Contact

- Auteur : MoziAier
- Équipe : MoziAier
- Dépôts : publiés sur HuggingFace, ModelScope et GitHub