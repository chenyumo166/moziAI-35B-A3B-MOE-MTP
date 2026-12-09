---
language:
  - ko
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

# MoziAier-35B-V3.9 - 장시간 작업(long-horizon)을 위해 만든 무료 로컬 배포용 멀티모달 MoE 모델

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | 한국어 (현재 페이지) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## 개요

MoziAier-35B-V3.9는 MoziAier 팀이 만든 개방형 로컬 배포용 멀티모달 LLM입니다. 비전과 도구 호출을 지원하고, 소비자용 GPU에서 동작합니다.

이번 릴리스는 베이스를 **Occamy-1.0-35B-A3B**(35B MoE, Qwen3.6-35B-A3B 아키텍처)로 교체하고, 팀 자체의 학습 방법론, 칠차원 추론 프레임워크, 에이전트 LOOP 메커니즘, 그리고 차세대 하이브리드 다단계 양자화 알고리즘 **MoziSmartBit**를 결합했습니다.

V3.8과 비교해 세 가지가 달라졌습니다:

1. **장시간 작업 능력이 핵심 업그레이드** - 250K급 컨텍스트 전반에서 다단계 작업이 안정적으로 유지되어, 수십 번의 도구 호출을 수행하거나 긴 문서를 분석하거나 파일 간 엔지니어링 작업을 맥락을 잃지 않고 진행해야 하는 에이전트에 적합합니다.
2. **하이브리드 양자화 업그레이드, 더 작아진 파일** - 자체 개발한 하이브리드 양자화를 적용한 모델 파일은 **13.95 GB**에 불과하며, 일반적인 Q4_K_M은 약 21~22 GB입니다. 동일한 350억 파라미터 MoE에서 실제 배포 용량이 약 8~9 GB 줄어듭니다.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**릴리스 날짜: 2026-11-23** | **버전: V3.9**

## 주요 특징

- **장시간 작업(이번 릴리스의 핵심)**: 250K급 컨텍스트 전반에서 더 안정적인 다단계 실행
- **더 작은 용량**: 13.95 GB(IQ3_XXS 하이브리드 양자화), 일반적인 Q4_K_M은 약 21~22 GB로 실제 배포 용량이 약 8~9 GB 감소
- **더 낮은 VRAM 하한**: **8 GB VRAM**에서 동작(나머지는 시스템 RAM으로 오프로드), 16 GB 카드에서 250K 전체 컨텍스트를 열 수 있으며 실측 약 **15.5 GB** VRAM입니다
- **칠차원 추론 + LOOP**: 작업 난이도에 맞춰 구조화된 사고를 적용하고 복잡한 작업을 스스로 점검합니다
- **비전**: 로컬 스크린샷과 차트를 읽습니다
- **다국어**: Qwen3.6 기반의 **201개 언어 및 방언**을 계승합니다. **중국어와 영어 이해력이 매우 뛰어납니다**

## 기술 사양

| 항목 | 값 |
| --- | --- |
| 베이스 모델 | Occamy-1.0-35B-A3B (Qwen3.6-35B-A3B 아키텍처) |
| 파라미터 | 35B MoE |
| 양자화 | MoziSmartBit 하이브리드 (IQ3_XXS 전문가 레이어 + occamy imatrix) |
| 양자화 품질 | PPL 8.3044 (BF16 대비 +0.47%) |
| 컨텍스트 길이 | 256K (262,144 tokens) |
| 메인 파일 크기 | **13.95 GB** |
| 비전 파일 | 0.61 GB (Q8_0 mmproj) |
| 채팅 템플릿 | **GGUF에 내장** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| 최소 VRAM | **8 GB** (오프로드 포함) |
| 권장 VRAM | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| 추론적 디코딩 | **지원 안 함 (MTP 헤드 없음, 반드시 끄십시오)** |
| 라이선스 | 상업적 사용 무료 |

## VRAM 및 컨텍스트 프리셋

| VRAM | 컨텍스트 | KV 캐시 | 비고 |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | 레이어를 RAM으로 오프로드, 느리지만 동작 |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + 비전 | q4_0 | 가장 안전 |

> KV 캐시는 반드시 `q4_0`이어야 합니다. `q8_0`은 VRAM을 충분히 높여 16 GB 카드에 들어가지 않습니다.

## 권장 파라미터

```text
context length : 262144 (250K 전체 컨텍스트)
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

1. GGUF와 mmproj 파일을 같은 폴더에 넣습니다
2. LM Studio에서 해당 폴더를 지정하고 GGUF를 로드합니다
3. 컨텍스트를 262144로, KV 캐시 품질을 Q4_0으로 설정하고 추론적 디코딩은 끈 상태로 유지합니다

## 평가

이번 릴리스는 **Occamy-1.0** 평가 기준선을 따릅니다(베이스 모델이 바뀌었으므로 V3.8의 Ornith-1.5 수치와 직접 비교할 수는 없습니다):

| 항목 | 결과 |
| --- | --- |
| 일반 능력 | MoziAier-35B-3.9 공식 결과 (MMLU / GSM8K / HumanEval 등) |
| 양자화 손실 | PPL 8.3044, BF16 대비 +0.47%에 불과 |
| 긴 컨텍스트 | 250K급 컨텍스트 스트레스 테스트 통과, 심어둔 사실을 정확히 회상 |
| 도구 호출 | 단일 턴 및 멀티 턴 형식 정확, 병렬 호출 지원 |
| 비전 | 스크린샷 이해와 차트 읽기 검증 완료 |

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


## 다운로드

| 파일 | 크기 | 비고 |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | 메인 모델, **템플릿 내장** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | 비전 프로젝터 (이미지가 필요할 때만) |

## 빠른 시작

### 1. 다운로드

HuggingFace, ModelScope 또는 GitHub에서 두 파일을 받아 하나의 폴더에 넣습니다.

### 2. 서버 시작

위의 llama.cpp 명령을 사용하십시오; 기본 포트는 20016입니다.

### 3. 호출

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### 디렉터리 구조

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## V3.8과의 차이

| 항목 | V3.8 | V3.9 |
| --- | --- | --- |
| 베이스 모델 | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| 메인 파일 크기 | 일반 Q4_K_M 약 21~22 GB | **13.95 GB** |
| MTP | 포함 | **없음** |
| 채팅 템플릿 | 외부 jinja | **GGUF에 내장 + 별도 .jinja (명시적으로 지정 필요)** |
| 장시간 작업 | 기준선 | **핵심 업그레이드** |
| 최소 VRAM | 20 GB+ | **8 GB** (오프로드 포함) |

## 라이선스

Occamy-1.0에서 파생되었습니다; 이 저장소의 `LICENSE`와 `NOTICE`를 참조하십시오. 상업적 사용은 무료입니다. 재배포 시 이 README와 라이선스 파일을 유지하십시오.

## 면책 조항

모델 출력은 확률적이며 오류를 포함할 수 있습니다. 금융, 의료 또는 법률 환경에서 사용하는 출력은 자격을 갖춘 전문가가 검토하도록 하십시오. 출력을 어떻게 사용하는지에 대한 책임은 사용자에게 있습니다.

## 연락처

- 저자: MoziAier
- 팀: MoziAier
- 저장소: HuggingFace, ModelScope, GitHub에 게시
