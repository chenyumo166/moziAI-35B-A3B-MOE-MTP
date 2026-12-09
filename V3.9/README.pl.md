---
language:
  - pl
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

# MoziAier-35B-V3.9 – darmowy, lokalnie wdrażalny multimodalny model MoE do zadań długoterminowych (long-horizon)

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | Polski (ta strona) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md)

## Przegląd

MoziAier-35B-V3.9 to otwarty, lokalnie wdrażalny multimodalny LLM zbudowany przez zespół MoziAier. Obsługuje wizję i wywoływanie narzędzi (tool calling) oraz działa na kartach graficznych klasy konsumenckiej.

To wydanie przestawia model bazowy na **Occamy-1.0-35B-A3B** (35B MoE, architektura Qwen3.6-35B-A3B) i łączy go z własną metodyką treningu zespołu, ramą rozumowania siedmiowymiarowego, mechanizmem agentowym LOOP oraz nową generacją hybrydowego wielostopniowego algorytmu kwantyzacji **MoziSmartBit**.

W porównaniu z V3.8 zmieniły się trzy rzeczy:

1. **Zdolność do zadań długoterminowych to główny punkt tego wydania** – wieloetapowe zadania pozostają stabilne w kontekście klasy 250K, co odpowiada agentom, które muszą wykonać dziesiątki wywołań narzędzi, analizować długie dokumenty lub pracować inżyniersko na wielu plikach bez utraty wątku.
2. **Ulepszona kwantyzacja hybrydowa, mniejszy plik** – po autorskiej kwantyzacji hybrydowej plik modelu zajmuje tylko **13.95 GB**, podczas gdy typowy Q4_K_M potrzebuje około 21~22 GB; przy tych samych 35 miliardach parametrów MoE rozmiar na dysku maleje o około 8~9 GB.
3. **Szablon czatu osadzony** – szablon jest zapisany bezpośrednio w pliku GGUF (9 654 znaki), ale **nie można polegać na wartości osadzonej**: pobierz załączony `.jinja` i jawnie podaj `--chat-template-file`, inaczej llama.cpp może nie wystartować lub zwrócić błędny format.

**Data wydania: 2026-11-23** | **Wersja: V3.9**

## Najważniejsze cechy

- **Zadania długoterminowe (rdzeń tego wydania)**: stabilniejsze wieloetapowe wykonanie w kontekście klasy 250K
- **Mniejszy rozmiar**: 13.95 GB (kwantyzacja hybrydowa IQ3_XXS), typowy Q4_K_M to około 21~22 GB, rozmiar na dysku mniejszy o około 8~9 GB
- **Niższy próg VRAM**: działa od **8 GB VRAM** (resztę offloadując do pamięci systemowej); karta **16 GB** pozwala włączyć pełny kontekst **250K**, co w pomiarach zajmuje około **15.5 GB** VRAM
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.
- **Rozumowanie siedmiowymiarowe + LOOP**: dopasowuje myślenie strukturalne do złożoności zadania i samokontroluje złożoną pracę
- **Wizja**: odczytuje lokalne zrzuty ekranu i wykresy
- **Wielojęzyczność**: dziedziczy **201 języków i dialektów** bazy Qwen3.6; **bardzo dobre rozumienie chińskiego i angielskiego**

## Specyfikacja techniczna

| Pozycja | Wartość |
| --- | --- |
| Model bazowy | Occamy-1.0-35B-A3B (architektura Qwen3.6-35B-A3B) |
| Parametry | 35B MoE |
| Kwantyzacja | MoziSmartBit hybrydowa (warstwy ekspertów IQ3_XXS + occamy imatrix) |
| Jakość kwantyzacji | PPL 8.3044 (+0.47% względem BF16) |
| Długość kontekstu | 256K (262,144 tokenów) |
| Rozmiar głównego pliku | **13.95 GB** |
| Plik wizji | 0.61 GB (mmproj Q8_0) |
| Szablon czatu | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| Minimalna VRAM | **8 GB** (z offloadem) |
| Zalecana VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Dekodowanie spekulatywne | **Nieobsługiwane (brak głowicy MTP, pozostawić wyłączone)** |
| Licencja | Darmowa do użytku komercyjnego |

## Presety VRAM i kontekstu

| VRAM | Kontekst | Pamięć podręczna KV | Uwaga |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Offloaduje warstwy do RAM; wolniej, ale działa |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + wizja | q4_0 | Najbezpieczniej |

> Pamięć podręczna KV musi być ustawiona na `q4_0`. `q8_0` podnosi VRAM na tyle, że karta 16 GB tego nie zmieści.

## Zalecane parametry

```text
context length : 262144 (pełny kontekst 250K)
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
PARAMETER num_ctx 196608
PARAMETER temperature 0.7
EOF

ollama create moziaier-35b-v39 -f Modelfile
ollama run moziaier-35b-v39
```

### LM Studio / Jan

1. Umieść plik GGUF i plik mmproj w tym samym folderze
2. Wskaż LM Studio ten folder i wczytaj GGUF
3. Ustaw kontekst na 262144, jakość pamięci podręcznej KV na Q4_0 i pozostaw dekodowanie spekulatywne wyłączone

## Ewaluacja

To wydanie opiera się na bazie ewaluacyjnej **Occamy-1.0** (model bazowy się zmienił, więc liczby V3.8 dla Ornith-1.5 nie są bezpośrednio porównywalne):

| Pozycja | Wynik |
| --- | --- |
| Zdolności ogólne | Oficjalne wyniki MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval i inne) |
| Utrata kwantyzacji | PPL 8.3044, tylko +0.47% względem BF16 |
| Długi kontekst | Test obciążeniowy w kontekście klasy 250K zaliczony; zaszyte fakty odtwarzane trafnie |
| Wywoływanie narzędzi | Poprawny format jedno- i wieloturów; obsługa wywołań równoległych |
| Wizja | Zweryfikowane rozumienie zrzutów ekranu i odczyt wykresów |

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


## Pliki do pobrania

| Plik | Rozmiar | Uwaga |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Model główny, **szablon osadzony** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Projektor wizji (tylko jeśli potrzebujesz obrazów) |

## Szybki start

### 1. Pobieranie

Pobierz oba pliki z HuggingFace, ModelScope lub GitHub do jednego folderu.

### 2. Uruchom serwer

Użyj powyższego polecenia llama.cpp; domyślny port to 20016.

### 3. Wywołaj model

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Układ katalogów

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Różnice względem V3.8

| Pozycja | V3.8 | V3.9 |
| --- | --- | --- |
| Model bazowy | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Rozmiar głównego pliku | Typowy Q4_K_M około 21~22 GB | **13.95 GB** |
| MTP | Zawarte | **Brak** |
| Szablon czatu | Zewnętrzny jinja | In GGUF + **separate `.jinja` to configure** |
| Zadania długoterminowe | Wartość bazowa | **Główna modernizacja** |
| Minimalna VRAM | 20 GB+ | **8 GB** (z offloadem) |

## Licencja

Model pochodzi od Occamy-1.0; zobacz `LICENSE` i `NOTICE` w tym repozytorium. Darmowy do użytku komercyjnego. Przy redystrybucji zachowaj ten README i pliki licencji.

## Wyłączenie odpowiedzialności

Dane wyjściowe modelu mają charakter probabilistyczny i mogą zawierać błędy. Wyniki wykorzystywane w finansach, medycynie lub prawie powinny być weryfikowane przez wykwalifikowanych specjalistów. Użytkownicy odpowiadają za sposób wykorzystania danych wyjściowych.

## Kontakt

- Autor: MoziAier
- Zespół: MoziAier
- Repozytoria: publikowane na HuggingFace, ModelScope i GitHub
