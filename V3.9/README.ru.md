---
language:
  - ru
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

# MoziAier-35B-V3.9 - бесплатная локально разворачиваемая мультимодальная MoE-модель для длительных задач

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | Русский (текущая страница) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Обзор

MoziAier-35B-V3.9 — открытая мультимодальная LLM с локальным развёртыванием, созданная командой MoziAier. Она поддерживает зрение и вызов инструментов и запускается на потребительских GPU.

В этом выпуске базовая модель заменена на **Occamy-1.0-35B-A3B** (35B MoE, архитектура Qwen3.6-35B-A3B) и объединена с собственной методикой обучения команды, фреймворком семимерного рассуждения, механизмом агентного LOOP и гибридным многоуровневым алгоритмом квантования нового поколения **MoziSmartBit**.

По сравнению с V3.8 изменились три вещи:

1. **Главное улучшение — способность решать длительные задачи**: многошаговые задачи остаются стабильными в контексте класса 250K, что подходит агентам, которым нужно выполнить десятки вызовов инструментов, провести длинный анализ документов или инженерную работу с множеством файлов, не теряя нити.
2. **Гибридное квантование улучшено, файл меньше**: после собственного гибридного квантования файл модели занимает всего **13.95 GB**, тогда как обычный Q4_K_M — около 21~22 GB; для той же 35B MoE объём на диске меньше примерно на 8~9 GB.
3. **Чат-шаблон встроен**: шаблон записан прямо в файл GGUF (9 654 символа), но **нельзя полагаться на встроенное значение** — скачайте прилагаемый `.jinja` и явно укажите `--chat-template-file`, иначе llama.cpp может не запуститься или выдать искажённый формат.

**Дата выпуска: 2026-11-23** | **Версия: V3.9**

## Ключевые особенности

- **Длительные задачи (ядро этого выпуска)**: более стабильное многошаговое выполнение в контексте класса 250K
- **Меньший размер**: 13.95 GB (гибридное квантование IQ3_XXS), обычный Q4_K_M — около 21~22 GB, объём на диске меньше примерно на 8~9 GB
- **Ниже минимальный порог VRAM**: работает начиная с **8 GB VRAM** (остальное выгружается в системную RAM); карта на 16 GB держит полный контекст 250K, замерено около **15.5 GB** VRAM
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.
- **Семимерное рассуждение + LOOP**: адаптирует структурированное мышление к сложности задачи и самопроверяет сложную работу
- **Зрение**: читает локальные скриншоты и графики
- **Многоязычность**: наследует **201 язык и диалект** базы Qwen3.6; **отличное понимание китайского и английского**

## Технические характеристики

| Параметр | Значение |
| --- | --- |
| Базовая модель | Occamy-1.0-35B-A3B (архитектура Qwen3.6-35B-A3B) |
| Параметры | 35B MoE |
| Квантование | Гибрид MoziSmartBit (экспертные слои IQ3_XXS + imatrix occamy) |
| Качество квантования | PPL 8.3044 (+0.47% к BF16) |
| Длина контекста | 256K (262,144 токена) |
| Размер основного файла | **13.95 GB** |
| Файл зрения | 0.61 GB (Q8_0 mmproj) |
| Чат-шаблон | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| Минимум VRAM | **8 GB** (с выгрузкой) |
| Рекомендуемая VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Спекулятивное декодирование | **Не поддерживается (нет головы MTP, держать выключенным)** |
| Лицензия | Бесплатно для коммерческого использования |

## Пресеты VRAM и контекста

| VRAM | Контекст | KV-кэш | Примечание |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Выгружает слои в RAM; медленнее, но работает |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + зрение | q4_0 | Самый безопасный вариант |

> KV-кэш должен быть `q4_0`. `q8_0` поднимает VRAM настолько, что карта на 16 GB его не вместит.

## Рекомендуемые параметры

```text
context length : 262144 (полный контекст 250K)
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

1. Положите GGUF и файл mmproj в одну папку
2. Укажите LM Studio эту папку и загрузите GGUF
3. Установите контекст 262144, качество KV-кэша Q4_0 и оставьте спекулятивное декодирование выключенным

## Оценка

Этот выпуск следует оценочной базе **Occamy-1.0** (базовая модель изменилась, поэтому цифры V3.8 на Ornith-1.5 напрямую несопоставимы):

| Параметр | Результат |
| --- | --- |
| Общие способности | официальные результаты MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval и другие) |
| Потери квантования | PPL 8.3044, всего +0.47% к BF16 |
| Длинный контекст | стресс-тест контекста класса 250K пройден; внедрённые факты вспоминаются точно |
| Вызов инструментов | корректный формат одно- и многошаговых вызовов, поддерживаются параллельные вызовы |
| Зрение | понимание скриншотов и чтение графиков проверены |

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


## Загрузки

| Файл | Размер | Примечание |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Основная модель, **шаблон встроен** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Проектор зрения (только если нужны изображения) |

## Быстрый старт

### 1. Загрузка

Скачайте оба файла с HuggingFace, ModelScope или GitHub в одну папку.

### 2. Запуск сервера

Используйте приведённую выше команду llama.cpp; порт по умолчанию — 20016.

### 3. Вызов

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Структура каталога

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Отличия от V3.8

| Параметр | V3.8 | V3.9 |
| --- | --- | --- |
| Базовая модель | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Размер основного файла | Обычный Q4_K_M около 21~22 GB | **13.95 GB** |
| MTP | Есть | **Нет** |
| Чат-шаблон | Внешний jinja | In GGUF + **separate `.jinja` to configure** |
| Длительные задачи | База | **Ключевое улучшение** |
| Минимум VRAM | 20 GB+ | **8 GB** (с выгрузкой) |

## Лицензия

Производная от Occamy-1.0; см. `LICENSE` и `NOTICE` в этом репозитории. Бесплатно для коммерческого использования. При распространении сохраняйте этот README и файлы лицензий.

## Отказ от ответственности

Вывод модели вероятностный и может содержать ошибки. При использовании результатов в финансовой, медицинской или юридической сфере привлекайте квалифицированных специалистов для проверки. Пользователи несут ответственность за то, как они используют вывод.

## Контакты

- Автор: MoziAier
- Команда: MoziAier
- Репозитории: опубликованы на HuggingFace, ModelScope и GitHub