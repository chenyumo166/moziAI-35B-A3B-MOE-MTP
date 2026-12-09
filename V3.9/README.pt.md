---
language:
  - pt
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

# MoziAier-35B-V3.9 - um modelo MoE multimodal gratuito e implantável localmente, feito para tarefas de longo horizonte

[English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | Português (esta página) | [العربية](README.ar.md) | [Español](README.es.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Visão geral

MoziAier-35B-V3.9 é um LLM multimodal aberto e implantável localmente, desenvolvido pela equipe de MoziAier. Suporta visão e chamadas de ferramentas, e roda em GPUs de consumo.

Esta versão troca a base para **Occamy-1.0-35B-A3B** (MoE de 35B, arquitetura Qwen3.6-35B-A3B) e a combina com a metodologia de treinamento própria da equipe, a estrutura de raciocínio em sete dimensões, o mecanismo de LOOP de agente e o algoritmo de quantização híbrida multinível de nova geração **MoziSmartBit**.

Três coisas mudaram em relação à V3.8:

1. **A capacidade para tarefas de longo horizonte é o principal avanço** - tarefas de múltiplos passos permanecem estáveis em um contexto da classe de 250K, o que atende agentes que precisam executar dezenas de chamadas de ferramentas, analisar documentos longos ou fazer trabalho de engenharia entre arquivos sem perder o fio da meada.
2. **Quantização híbrida aprimorada, arquivo menor** - com a nossa quantização híbrida própria, o arquivo do modelo tem apenas **13.95 GB**, enquanto um Q4_K_M comum fica em cerca de **21~22 GB**; para o mesmo MoE de 35 bilhões de parâmetros, o volume em disco cai cerca de **8~9 GB**.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Data de lançamento: 2026-11-23** | **Versão: V3.9**

## Destaques

- **Tarefas de longo horizonte (núcleo desta versão)**: execução multipasso mais estável em um contexto da classe de 250K
- **Menor ocupação de disco**: 13.95 GB (quantização híbrida IQ3_XXS); um Q4_K_M comum fica em cerca de 21~22 GB, e o volume em disco cai cerca de 8~9 GB
- **Piso de VRAM mais baixo**: roda a partir de **8 GB de VRAM** (descarregando o restante para a RAM do sistema); uma placa de 16 GB consegue abrir o contexto cheio de 250K, medindo cerca de **15.5 GB** de VRAM
- **Raciocínio em sete dimensões + LOOP**: adapta o pensamento estruturado à complexidade da tarefa e faz autoverificação em trabalhos complexos
- **Visão**: lê capturas de tela e gráficos locais
- **Multilíngue**: herda os **201 idiomas e dialetos** da base Qwen3.6; **excelente compreensão de chinês e inglês**

## Especificações técnicas

| Item | Valor |
| --- | --- |
| Modelo base | Occamy-1.0-35B-A3B (arquitetura Qwen3.6-35B-A3B) |
| Parâmetros | 35B MoE |
| Quantização | Híbrida MoziSmartBit (camadas de especialistas IQ3_XXS + imatrix occamy) |
| Qualidade da quantização | PPL 8.3044 (+0.47% em relação ao BF16) |
| Comprimento de contexto | 256K (262,144 tokens) |
| Tamanho do arquivo principal | **13.95 GB** |
| Arquivo de visão | 0.61 GB (mmproj Q8_0) |
| Template de chat | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| VRAM mínima | **8 GB** (com offload) |
| VRAM recomendada | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Decodificação especulativa | **Não suportada (sem cabeça MTP, mantenha desligada)** |
| Licença | Gratuito para uso comercial |

## Predefinições de VRAM e contexto

| VRAM | Contexto | Cache KV | Observação |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Descarrega camadas para a RAM; mais lento, mas funciona |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + visão | q4_0 | Mais seguro |

> O cache KV precisa ser `q4_0`. `q8_0` eleva a VRAM o suficiente para que uma placa de 16 GB não comporte.

## Parâmetros recomendados

```text
context length : 262144 (contexto cheio de 250K)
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

1. Coloque o GGUF e o arquivo mmproj na mesma pasta
2. Aponte o LM Studio para essa pasta e carregue o GGUF
3. Defina o contexto como 262144, a qualidade do cache KV como Q4_0 e mantenha a decodificação especulativa desligada

## Avaliação

Esta versão segue a linha de base de avaliação do **Occamy-1.0** (o modelo base mudou, então os números do Ornith-1.5 da V3.8 não são diretamente comparáveis):

| Item | Resultado |
| --- | --- |
| Capacidade geral | Resultados oficiais do MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval e outros) |
| Perda de quantização | PPL 8.3044, apenas +0.47% em relação ao BF16 |
| Contexto longo | Teste de estresse com contexto da classe de 250K aprovado; fatos plantados recuperados com precisão |
| Chamadas de ferramentas | Formato correto em turno único e em múltiplos turnos, chamadas paralelas suportadas |
| Visão | Compreensão de capturas de tela e leitura de gráficos verificadas |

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

| Arquivo | Tamanho | Observação |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Modelo principal, **template embutido** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Projetor de visão (apenas se você precisar de imagens) |

## Início rápido

### 1. Download

Obtenha os dois arquivos do HuggingFace, do ModelScope ou do GitHub em uma única pasta.

### 2. Inicie o servidor

Use o comando llama.cpp acima; a porta padrão é 20016.

### 3. Chame o modelo

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Estrutura de diretórios

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Diferenças em relação à V3.8

| Item | V3.8 | V3.9 |
| --- | --- | --- |
| Modelo base | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Tamanho do arquivo principal | Q4_K_M comum, cerca de 21~22 GB | **13.95 GB** |
| MTP | Incluído | **Nenhum** |
| Template de chat | jinja externo | In GGUF + **separate `.jinja` to configure** |
| Tarefas de longo horizonte | Linha de base | **Aprimoramento central** |
| VRAM mínima | 20 GB+ | **8 GB** (com offload) |

## Licença

Derivado do Occamy-1.0; consulte `LICENSE` e `NOTICE` neste repositório. Gratuito para uso comercial. Mantenha este README e os arquivos de licença ao redistribuir.

## Isenção de responsabilidade

A saída do modelo é probabilística e pode conter erros. Peça a profissionais qualificados que revisem as saídas usadas em contextos financeiros, médicos ou jurídicos. Os usuários são responsáveis por como usam a saída.

## Contato

- Autor: MoziAier
- Equipe: MoziAier
- Repositórios: publicados no HuggingFace, no ModelScope e no GitHub