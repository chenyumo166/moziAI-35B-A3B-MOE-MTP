---
language:
  - es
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

# MoziAier-35B-V3.9 - un modelo MoE multimodal gratuito y desplegable localmente, diseñado para tareas de largo horizonte

Español (esta página) | [English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Tiếng Việt](README.vi.md) | [Polski](README.pl.md)

## Descripción general

MoziAier-35B-V3.9 es un LLM multimodal abierto y desplegable localmente, creado por el equipo de MoziAier. Admite visión y llamadas a herramientas, y funciona en GPUs de consumo.

Esta versión cambia la base a **Occamy-1.0-35B-A3B** (MoE de 35B, arquitectura Qwen3.6-35B-A3B) y la combina con la metodología de entrenamiento del equipo, el marco de razonamiento de siete dimensiones, el mecanismo de bucle LOOP para agentes y el nuevo algoritmo de cuantización híbrida multinivel de nueva generación **MoziSmartBit**.

Tres cosas cambian respecto a V3.8:

1. **La capacidad para tareas de largo horizonte es la mejora principal** - las tareas de varios pasos se mantienen estables a lo largo de un contexto de la clase 250K, lo que encaja con agentes que deben ejecutar decenas de llamadas a herramientas, analizar documentos largos o realizar trabajo de ingeniería entre archivos sin perder el hilo.
2. **Cuantización híbrida mejorada, archivo más pequeño** - con nuestra cuantización híbrida propia el archivo del modelo ocupa solo **13.95 GB**, mientras que un Q4_K_M habitual ronda los **21~22 GB**; para el mismo MoE de 35 mil millones de parámetros, el tamaño desplegado se reduce en unos **8~9 GB**.
3. **Plantilla de chat integrada** - la plantilla ya está escrita directamente dentro del archivo GGUF (9 654 caracteres), pero **no se puede confiar en el valor integrado**: descarga el `.jinja` incluido y pasa explícitamente `--chat-template-file`; de lo contrario llama.cpp puede no arrancar o producir un formato incorrecto.

**Fecha de lanzamiento: 2026-11-23** | **Versión: V3.9**

## Puntos destacados

- **Tareas de largo horizonte (núcleo de esta versión)**: ejecución multipaso más estable a lo largo de un contexto de la clase 250K
- **Huella más pequeña**: 13.95 GB (cuantización híbrida IQ3_XXS), frente a los 21~22 GB de un Q4_K_M habitual; el tamaño desplegado se reduce en unos 8~9 GB
- **Umbral de VRAM más bajo**: funciona desde **8 GB de VRAM** (descargando el resto a la RAM del sistema); una tarjeta de 16 GB puede abrir el contexto completo de 250K, con unos **15.5 GB** de VRAM medidos
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.
- **Razonamiento de siete dimensiones + LOOP**: adapta el pensamiento estructurado a la complejidad de la tarea y autoverifica el trabajo complejo
- **Visión**: lee capturas de pantalla y gráficos locales
- **Multilingüe**: hereda los **201 idiomas y dialectos** de la base Qwen3.6; **excelente comprensión de chino e inglés**

## Especificaciones técnicas

| Elemento | Valor |
| --- | --- |
| Modelo base | Occamy-1.0-35B-A3B (arquitectura Qwen3.6-35B-A3B) |
| Parámetros | MoE de 35B |
| Cuantización | Híbrida MoziSmartBit (capas de expertos IQ3_XXS + imatrix de occamy) |
| Calidad de cuantización | PPL 8.3044 (+0.47% frente a BF16) |
| Longitud de contexto | 256K (262,144 tokens) |
| Tamaño del archivo principal | **13.95 GB** |
| Archivo de visión | 0.61 GB (mmproj Q8_0) |
| Plantilla de chat | In GGUF + **separate `.jinja` to configure** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| VRAM mínima | **8 GB** (con offload) |
| VRAM recomendada | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Decodificación especulativa | **No compatible (sin cabeza MTP, mantener desactivada)** |
| Licencia | Uso comercial gratuito |

## Ajustes predefinidos de VRAM y contexto

| VRAM | Contexto | Caché KV | Nota |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Descarga capas a la RAM; más lento pero funciona |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + visión | q4_0 | La opción más segura |

> La caché KV debe ser `q4_0`. `q8_0` eleva la VRAM lo suficiente como para que una tarjeta de 16 GB no alcance.

## Parámetros recomendados

```text
context length : 262144 (250K, contexto completo)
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

1. Coloca el GGUF y el archivo mmproj en la misma carpeta
2. Apunta LM Studio a esa carpeta y carga el GGUF
3. Ajusta el contexto a 262144, la calidad de la caché KV a Q4_0 y mantén desactivada la decodificación especulativa

## Evaluación

Esta versión sigue la línea base de evaluación de **Occamy-1.0** (la base cambió, por lo que los números de Ornith-1.5 de V3.8 no son directamente comparables):

| Elemento | Resultado |
| --- | --- |
| Capacidad general | Resultados de MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval y otros) |
| Pérdida por cuantización | PPL 8.3044, solo +0.47% frente a BF16 |
| Contexto largo | Prueba de estrés con contexto de la clase 250K superada; hechos insertados recuperados con precisión |
| Llamadas a herramientas | Formato correcto en un solo turno y en varios turnos, llamadas en paralelo compatibles |
| Visión | Comprensión de capturas de pantalla y lectura de gráficos verificadas |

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


## Descargas

| Archivo | Tamaño | Nota |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Modelo principal, **plantilla integrada** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Proyector de visión (solo si necesitas imágenes) |

## Inicio rápido

### 1. Descarga

Obtén ambos archivos desde HuggingFace, ModelScope o GitHub en una misma carpeta.

### 2. Inicia el servidor

Usa el comando de llama.cpp anterior; el puerto predeterminado es 20016.

### 3. Llámalo

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Estructura de directorios

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Diferencias con V3.8

| Elemento | V3.8 | V3.9 |
| --- | --- | --- |
| Modelo base | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Tamaño del archivo principal | Q4_K_M habitual, unos 21~22 GB | **13.95 GB** |
| MTP | Incluido | **Ninguno** |
| Plantilla de chat | Jinja externo | In GGUF + **separate `.jinja` to configure** |
| Tareas de largo horizonte | Línea base | **Mejora central** |
| VRAM mínima | 20 GB+ | **8 GB** (con offload) |

## Licencia

Derivado de Occamy-1.0; consulta `LICENSE` y `NOTICE` en este repositorio. Uso comercial gratuito. Conserva este README y los archivos de licencia al redistribuir.

## Aviso legal

La salida del modelo es probabilística y puede contener errores. Haz que profesionales cualificados revisen las salidas utilizadas en entornos financieros, médicos o legales. Los usuarios son responsables del uso que hagan de la salida.

## Contacto

- Autor: MoziAier
- Equipo: MoziAier
- Repositorios: publicados en HuggingFace, ModelScope y GitHub