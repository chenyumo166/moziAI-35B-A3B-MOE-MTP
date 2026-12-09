---
language:
  - tr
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

# MoziAier-35B-V3.9 - uzun ufuklu görevler için üretilmiş, ücretsiz, yerel olarak dağıtılabilen çok kipli MoE modeli

Türkçe (bu sayfa) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [English](README.en.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Genel Bakış

MoziAier-35B-V3.9, MoziAier'nun ekibi tarafından geliştirilen, açık ve yerel olarak dağıtılabilen çok kipli bir LLM'dir. Görme ve araç çağırmayı destekler ve tüketici sınıfı GPU'larda çalışır.

Bu sürüm, temel modeli **Occamy-1.0-35B-A3B** (35B MoE, Qwen3.6-35B-A3B mimarisi) olarak değiştirir ve bunu ekibin kendi eğitim metodolojisi, yedi boyutlu akıl yürütme çerçevesi, agent LOOP mekanizması ve yeni nesil hibrit çok kademeli niceleme algoritması **MoziSmartBit** ile birleştirir.

V3.8 ile karşılaştırıldığında üç şey değişti:

1. **Uzun ufuklu görev yeteneği öne çıkan yükseltmedir** - çok adımlı görevler 250K sınıfı bir bağlamda istikrarlı kalır; bu, düzinelerce araç çağrısını, uzun belge analizini veya dosyalar arası mühendislik işini ipi koparmadan yürütmesi gereken agent'lar için uygundur.
2. **Hibrit niceleme yükseltildi, dosya küçüldü** - kendi geliştirdiğimiz hibrit niceleme sayesinde model dosyası yalnızca **13.95 GB**, standart Q4_K_M ise yaklaşık **21-22 GB**; aynı 35 milyar parametreli MoE, diskte yaklaşık **8~9 GB** daha az yer kaplar.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Yayın tarihi: 2026-11-23** | **Sürüm: V3.9**

## Öne Çıkanlar

- **Uzun ufuklu görevler (bu sürümün çekirdeği)**: 250K sınıfı bir bağlamda daha istikrarlı çok adımlı yürütme
- **Daha küçük ayak izi**: **13.95 GB** (IQ3_XXS hibrit niceleme), standart Q4_K_M yaklaşık **21-22 GB**, diskte yaklaşık **8~9 GB** daha az yer
- **Daha düşük VRAM tabanı**: **8 GB VRAM**'den itibaren çalışır (kalanı sistem RAM'ine aktarır); 16 GB'lık bir kart 250K tam bağlamı açabilir, ölçülen VRAM yaklaşık **15.5 GB**
- **Yedi boyutlu akıl yürütme + LOOP**: yapılandırılmış düşünmeyi görev karmaşıklığına uyarlar ve karmaşık işi kendi kendine denetler
- **Görme**: yerel ekran görüntülerini ve grafikleri okur
- **Çok dilli**: Qwen3.6 tabanının **201 dil ve lehçesini** devralır; **Çince ve İngilizce anlama yeteneği çok yüksek**

## Teknik özellikler

| Öğe | Değer |
| --- | --- |
| Temel model | Occamy-1.0-35B-A3B (Qwen3.6-35B-A3B mimarisi) |
| Parametreler | 35B MoE |
| Niceleme | MoziSmartBit hibrit (IQ3_XXS uzman katmanları + occamy imatrix) |
| Niceleme kalitesi | PPL 8.3044 (BF16'ya göre +0.47%) |
| Bağlam uzunluğu | 256K (262,144 token) |
| Ana dosya boyutu | **13.95 GB** |
| Görme dosyası | 0.61 GB (Q8_0 mmproj) |
| Sohbet şablonu | **GGUF içine gömülü** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| Minimum VRAM | **8 GB** (offload ile) |
| Önerilen VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Spekülatif kod çözme | **Desteklenmiyor (MTP başlığı yok, kapalı tutun)** |
| Lisans | Ticari kullanım için ücretsiz |

## VRAM ve bağlam ön ayarları

| VRAM | Bağlam | KV önbelleği | Not |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Katmanları RAM'e aktarır; daha yavaş ama çalışır |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + görme | q4_0 | En güvenli |

> KV önbelleği `q4_0` olmalıdır. `q8_0`, VRAM'i 16 GB'lık bir kartın sığmayacağı kadar artırır.

## Önerilen parametreler

```text
context length : 262144 (250K tam bağlam)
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

1. GGUF dosyasını ve mmproj dosyasını aynı klasöre koyun
2. LM Studio'yu o klasöre yönlendirin ve GGUF dosyasını yükleyin
3. Bağlamı 262144, KV önbellek kalitesini Q4_0 yapın ve spekülatif kod çözmeyi kapalı tutun

## Değerlendirme

Bu sürüm **Occamy-1.0** değerlendirme temel çizgisini izler (temel model değişti, bu yüzden V3.8'in Ornith-1.5 sayıları doğrudan karşılaştırılabilir değildir):

| Öğe | Sonuç |
| --- | --- |
| Genel yetenek | MoziAier-35B-3.9 değerlendirme ölçütlerine göre (MMLU / GSM8K / HumanEval ve diğerleri) |
| Niceleme kaybı | PPL 8.3044, BF16'ya göre yalnızca +0.47% |
| Uzun bağlam | 250K sınıfı bağlam stres testi geçildi; yerleştirilen gerçekler doğru hatırlandı |
| Araç çağırma | Tek tur ve çok tur biçimi doğru, paralel çağrılar destekleniyor |
| Görme | Ekran görüntüsü anlama ve grafik okuma doğrulandı |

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


## İndirmeler

| Dosya | Boyut | Not |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Ana model, **şablon gömülü** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Görme yansıtıcısı (yalnızca görüntülere ihtiyacınız varsa) |

## Hızlı başlangıç

### 1. İndirme

Her iki dosyayı da HuggingFace, ModelScope veya GitHub'dan tek bir klasöre alın.

### 2. Sunucuyu başlatın

Yukarıdaki llama.cpp komutunu kullanın; varsayılan port 20016'dır.

### 3. Çağırın

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Dizin yapısı

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## V3.8'den farkları

| Öğe | V3.8 | V3.9 |
| --- | --- | --- |
| Temel model | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Ana dosya boyutu | Standart Q4_K_M yaklaşık 21-22 GB | **13.95 GB** |
| MTP | Dahil | **Yok** |
| Sohbet şablonu | Harici jinja | **GGUF içine gömülü + ayrı .jinja (açıkça belirtilmeli)** |
| Uzun ufuklu görevler | Temel çizgi | **Çekirdek yükseltme** |
| Minimum VRAM | 20 GB+ | **8 GB** (offload ile) |

## Lisans

Occamy-1.0'dan türetilmiştir; bu depodaki `LICENSE` ve `NOTICE` dosyalarına bakın. Ticari kullanım için ücretsizdir. Yeniden dağıtırken bu README'yi ve lisans dosyalarını saklayın.

## Sorumluluk reddi

Model çıktısı olasılıksaldır ve hatalar içerebilir. Finans, tıp veya hukuk ortamlarında kullanılan çıktıları nitelikli profesyonellere inceletin. Kullanıcılar çıktıyı nasıl kullandıklarından sorumludur.

## İletişim

- Yazar: MoziAier
- Ekip: MoziAier
- Depolar: HuggingFace, ModelScope ve GitHub'da yayınlanmıştır
