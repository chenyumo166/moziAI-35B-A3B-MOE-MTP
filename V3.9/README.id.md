---
language:
  - id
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

# MoziAier-35B-V3.9 - model MoE multimodal gratis yang dapat dijalankan secara lokal, dirancang untuk tugas jangka panjang

Bahasa Indonesia (halaman ini) | [English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Ikhtisar

MoziAier-35B-V3.9 adalah LLM multimodal terbuka yang dapat dijalankan secara lokal, dibangun oleh tim MoziAier. Model ini mendukung vision dan tool calling, serta berjalan pada GPU konsumen.

Rilis ini mengganti model dasar menjadi **Occamy-1.0-35B-A3B** (35B MoE, arsitektur Qwen3.6-35B-A3B) dan memadukannya dengan metodologi pelatihan milik tim, kerangka penalaran tujuh dimensi, mekanisme LOOP agen, serta algoritme kuantisasi hibrida multi-tingkat generasi baru **MoziSmartBit**.

Ada tiga hal yang berubah dibandingkan V3.8:

1. **Kemampuan tugas jangka panjang menjadi peningkatan utama** - tugas multi-langkah tetap stabil pada konteks kelas 250K, cocok untuk agen yang harus menjalankan puluhan tool call, analisis dokumen panjang, atau pekerjaan rekayasa lintas file tanpa kehilangan alur.
2. **Kuantisasi hibrida ditingkatkan, file lebih kecil** - setelah kuantisasi hibrida buatan sendiri, file model hanya **13.95 GB**, sedangkan Q4_K_M biasa sekitar 21~22 GB; untuk MoE 35 miliar parameter yang sama, ukuran akhir berkurang sekitar 8~9 GB.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Tanggal rilis: 2026-11-23** | **Versi: V3.9**

## Sorotan

- **Tugas jangka panjang (inti rilis ini)**: eksekusi multi-langkah yang lebih stabil pada konteks kelas 250K
- **Jejak lebih kecil**: 13.95 GB (kuantisasi hibrida IQ3_XXS), sedangkan Q4_K_M biasa sekitar 21~22 GB, ukuran akhir berkurang sekitar 8~9 GB
- **Batas VRAM lebih rendah**: berjalan mulai **8 GB VRAM** (sisanya di-offload ke RAM sistem); kartu 16 GB dapat membuka konteks penuh 250K, terukur sekitar **15.5 GB** VRAM
- **Penalaran tujuh dimensi + LOOP**: menyesuaikan pemikiran terstruktur dengan kompleksitas tugas dan memeriksa sendiri pekerjaan yang kompleks
- **Vision**: membaca tangkapan layar dan grafik lokal
- **Multibahasa**: mewarisi **201 bahasa dan dialek** dari basis Qwen3.6; **pemahaman bahasa Mandarin dan Inggris sangat baik**

## Spesifikasi teknis

| Item | Nilai |
| --- | --- |
| Model dasar | Occamy-1.0-35B-A3B (arsitektur Qwen3.6-35B-A3B) |
| Parameter | 35B MoE |
| Kuantisasi | MoziSmartBit hybrid (lapisan expert IQ3_XXS + occamy imatrix) |
| Kualitas kuantisasi | PPL 8.3044 (+0.47% vs BF16) |
| Panjang konteks | 256K (262,144 token) |
| Ukuran file utama | **13.95 GB** |
| File vision | 0.61 GB (Q8_0 mmproj) |
| Chat template | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| VRAM minimum | **8 GB** (dengan offload) |
| VRAM yang disarankan | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Speculative decoding | **Tidak didukung (tanpa MTP head, biarkan mati)** |
| Lisensi | Gratis untuk penggunaan komersial |

## Preset VRAM dan konteks

| VRAM | Konteks | KV cache | Catatan |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Meng-offload lapisan ke RAM; lebih lambat tetapi berfungsi |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + vision | q4_0 | Paling aman |

> KV cache harus `q4_0`. `q8_0` menaikkan VRAM cukup banyak sehingga kartu 16 GB tidak akan muat.

## Parameter yang disarankan

```text
context length : 262144 (250K konteks penuh)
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

1. Letakkan GGUF dan file mmproj di folder yang sama
2. Arahkan LM Studio ke folder tersebut lalu muat GGUF
3. Atur konteks ke 262144, kualitas KV cache ke Q4_0, dan biarkan speculative decoding mati

## Evaluasi

Rilis ini mengikuti baseline evaluasi **Occamy-1.0** (model dasar berubah, sehingga angka Ornith-1.5 dari V3.8 tidak dapat dibandingkan secara langsung):

| Item | Hasil |
| --- | --- |
| Kemampuan umum | Kriteria evaluasi MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval dan lainnya) |
| Kehilangan kuantisasi | PPL 8.3044, hanya +0.47% vs BF16 |
| Konteks panjang | Uji tekanan konteks kelas 250K lulus; fakta yang ditanam diingat dengan akurat |
| Tool calling | Format satu putaran dan multi putaran yang benar, mendukung panggilan paralel |
| Vision | Pemahaman tangkapan layar dan pembacaan grafik terverifikasi |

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


## Unduhan

| File | Ukuran | Catatan |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Model utama, **template tertanam** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Proyektor vision (hanya jika Anda memerlukan gambar) |

## Mulai cepat

### 1. Unduh

Ambil kedua file dari HuggingFace, ModelScope, atau GitHub ke satu folder.

### 2. Jalankan server

Gunakan perintah llama.cpp di atas; port default adalah 20016.

### 3. Panggil

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Struktur direktori

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Perbedaan dari V3.8

| Item | V3.8 | V3.9 |
| --- | --- | --- |
| Model dasar | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Ukuran file utama | Q4_K_M biasa sekitar 21~22 GB | **13.95 GB** |
| MTP | Termasuk | **Tidak ada** |
| Chat template | jinja eksternal | In GGUF + **separate `.jinja` to configure** |
| Tugas jangka panjang | Baseline | **Peningkatan inti** |
| VRAM minimum | 20 GB+ | **8 GB** (dengan offload) |

## Lisensi

Berasal dari Occamy-1.0; lihat `LICENSE` dan `NOTICE` di repositori ini. Gratis untuk penggunaan komersial. Pertahankan README ini dan file lisensi saat mendistribusikan ulang.

## Penafian

Output model bersifat probabilistik dan dapat mengandung kesalahan. Mintalah profesional yang berkualifikasi meninjau output yang digunakan dalam konteks keuangan, medis, atau hukum. Pengguna bertanggung jawab atas cara mereka menggunakan output.

## Kontak

- Penulis: MoziAier
- Tim: MoziAier
- Repositori: diterbitkan di HuggingFace, ModelScope, dan GitHub
