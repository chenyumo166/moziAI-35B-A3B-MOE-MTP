---
language:
  - ja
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

# MoziAier-35B-V3.9 — 長時間タスク向けに作られた、無料でローカル配備できるマルチモーダル MoE モデル

日本語（現在のページ） | [English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## 概要

MoziAier-35B-V3.9 は、MoziAier のチームが構築した、オープンかつローカル配備可能なマルチモーダル LLM です。ビジョンとツール呼び出しをサポートし、コンシューマー向け GPU で動作します。

本リリースではベースモデルを **Occamy-1.0-35B-A3B**（35B MoE、Qwen3.6-35B-A3B アーキテクチャ）に切り替え、チーム独自の学習手法、七次元推論フレームワーク、エージェント LOOP メカニズム、そして新世代のハイブリッド多段階量子化アルゴリズム **MoziSmartBit** を組み合わせています。

V3.8 と比べて変わった点は 3 つです：

1. **長時間タスク能力が最大のアップグレード** — 250K クラスのコンテキストにわたって多段階タスクが安定して動作し、数十回のツール呼び出し、長文書の分析、ファイルをまたぐエンジニアリング作業を文脈から外れずに実行する必要があるエージェントに適しています。
2. **ハイブリッド量子化を強化し、ファイルサイズを削減** — 独自のハイブリッド量子化により、モデルファイルはわずか **13.95 GB** です（通常の Q4_K_M は約 21〜22 GB）。同じ 350 億パラメータの MoE で、配備時のサイズが約 8~9 GB 削減されます。
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**リリース日：2026-11-23** | **バージョン：V3.9**

## ハイライト

- **長時間タスク（本リリースの中核）**：250K クラスのコンテキストにわたって多段階実行がより安定
- **より小さなフットプリント**：13.95 GB（IQ3_XXS ハイブリッド量子化）、通常の Q4_K_M は約 21〜22 GB で、配備時のサイズが約 8~9 GB 削減されます
- **より低い VRAM 下限**：**8 GB VRAM** から動作（残りはシステム RAM にオフロード）。16 GB カードなら 250K のフルコンテキストを開くことができ、実測で約 **15.5 GB** の VRAM で動作します
- **七次元推論 + LOOP**：構造化された思考をタスクの複雑さに適応させ、複雑な作業を自己検証
- **ビジョン**：ローカルのスクリーンショットやチャートを読み取る
- **多言語**：Qwen3.6 ベースの **201 言語・方言**を継承。**中国語と英語の理解力に非常に優れています**

## 技術仕様

| 項目 | 値 |
| --- | --- |
| ベースモデル | Occamy-1.0-35B-A3B（Qwen3.6-35B-A3B アーキテクチャ） |
| パラメータ数 | 35B MoE |
| 量子化 | MoziSmartBit ハイブリッド（IQ3_XXS エキスパート層 + occamy imatrix） |
| 量子化品質 | PPL 8.3044（BF16 比 +0.47%） |
| コンテキスト長 | 256K（262,144 トークン） |
| メインファイルサイズ | **13.95 GB** |
| ビジョンファイル | 0.61 GB（Q8_0 mmproj） |
| チャットテンプレート | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| 最小 VRAM | **8 GB**（オフロード併用時） |
| 推奨 VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| 投機的デコーディング | **非対応（MTP ヘッドなし、無効のまま）** |
| ライセンス | 商用利用無料 |

## VRAM とコンテキストのプリセット

| VRAM | コンテキスト | KV キャッシュ | 備考 |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | 層を RAM にオフロード。遅いが動作する |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB 以上 | 256K + ビジョン | q4_0 | 最も安全 |

> KV キャッシュは `q4_0` でなければなりません。`q8_0` は VRAM 使用量が増え、16 GB カードには収まりません。

## 推奨パラメータ

```text
context length : 262144 (250K フルコンテキスト)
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
> The GGUF also stores `tokenizer.chat_template`, but clients differ in whether they read it.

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

1. GGUF と mmproj ファイルを同じフォルダに置く
2. LM Studio でそのフォルダを指定し、GGUF を読み込む
3. コンテキストを 262144、KV キャッシュ品質を Q4_0 に設定し、投機的デコーディングは無効のままにする

## 評価

本リリースは **Occamy-1.0** の評価ベースラインに従っています（ベースモデルが変わったため、V3.8 の Ornith-1.5 の数値とは直接比較できません）：

| 項目 | 結果 |
| --- | --- |
| 汎用能力 | MoziAier-35B-3.9 の評価基準（MMLU / GSM8K / HumanEval など） |
| 量子化損失 | PPL 8.3044、BF16 比でわずか +0.47% |
| 長コンテキスト | 250K クラスのコンテキストストレステストに合格。埋め込んだ事実を正確に想起 |
| ツール呼び出し | 単一ターンと複数ターンのフォーマットが正しく、並列呼び出しをサポート |
| ビジョン | スクリーンショット理解とチャート読み取りを検証済み |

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


## ダウンロード

| ファイル | サイズ | 備考 |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | メインモデル、**テンプレート内蔵** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | ビジョンプロジェクター（画像が必要な場合のみ） |

## クイックスタート

### 1. ダウンロード

HuggingFace、ModelScope、または GitHub から両方のファイルを取得し、1 つのフォルダにまとめます。

### 2. サーバーを起動

上記の llama.cpp コマンドを使用してください。デフォルトのポートは 20016 です。

### 3. 呼び出す

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### ディレクトリ構成

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## V3.8 との違い

| 項目 | V3.8 | V3.9 |
| --- | --- | --- |
| ベースモデル | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| メインファイルサイズ | 通常の Q4_K_M は約 21〜22 GB | **13.95 GB** |
| MTP | 搭載 | **なし** |
| チャットテンプレート | 外部 jinja | In GGUF + **separate `.jinja` to configure** |
| 長時間タスク | ベースライン | **中核となるアップグレード** |
| 最小 VRAM | 20 GB 以上 | **8 GB**（オフロード併用時） |

## ライセンス

Occamy-1.0 に由来します。本リポジトリの `LICENSE` と `NOTICE` を参照してください。商用利用は無料です。再配布する際は、この README とライセンスファイルを保持してください。

## 免責事項

モデルの出力は確率的であり、誤りを含む可能性があります。金融・医療・法務の場面で出力を使用する場合は、有資格の専門家による確認を行ってください。出力の利用方法については利用者が責任を負います。

## 連絡先

- 作者：MoziAier
- チーム：MoziAier
- リポジトリ：HuggingFace、ModelScope、GitHub で公開
