---
language:
  - vi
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

# MoziAier-35B-V3.9 – mô hình MoE đa phương thức miễn phí, triển khai cục bộ, dành cho các tác vụ dài hạn

Tiếng Việt (trang này) | [English](README.en.md) | [简体中文](README.zh.md) | [繁體中文](README.zh-hant.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Nederlands](README.nl.md) | [Italiano](README.it.md) | [Русский](README.ru.md) | [العربية](README.ar.md) | [Español](README.es.md) | [Português](README.pt.md) | [Bahasa Indonesia](README.id.md) | [Türkçe](README.tr.md) | [Polski](README.pl.md)

## Tổng quan

MoziAier-35B-V3.9 là một LLM đa phương thức mã nguồn mở, triển khai được cục bộ, do nhóm của MoziAier xây dựng. Mô hình hỗ trợ thị giác và gọi công cụ, đồng thời chạy được trên GPU tiêu dùng.

Bản phát hành này chuyển mô hình nền sang **Occamy-1.0-35B-A3B** (35B MoE, kiến trúc Qwen3.6-35B-A3B) và kết hợp với phương pháp huấn luyện của nhóm, khung suy luận bảy chiều, cơ chế LOOP cho agent, cùng thuật toán lượng tử hóa hỗn hợp đa mức thế hệ mới **MoziSmartBit**.

Ba điểm thay đổi so với V3.8:

1. **Năng lực tác vụ dài hạn là nâng cấp chính** – các tác vụ nhiều bước vẫn ổn định trong ngữ cảnh cỡ 250K, phù hợp với agent phải chạy hàng chục lần gọi công cụ, phân tích tài liệu dài hoặc làm việc kỹ thuật xuyên nhiều tệp mà không mất mạch.
2. **Lượng tử hóa hỗn hợp được nâng cấp, tệp nhỏ hơn** – sau khi lượng tử hóa hỗn hợp tự phát triển, tệp mô hình chỉ còn **13.95 GB**, trong khi Q4_K_M thông thường khoảng **21~22 GB**; vẫn là MoE 35 tỷ tham số như vậy nhưng dung lượng triển khai giảm khoảng **8~9 GB**.
- **Chat template**: the GGUF does carry `tokenizer.chat_template`, but mainstream clients (LM Studio / Ollama / Jan) do not reliably read it — download `MoziAier-35B-V3.9-chat-template.jinja` and point your client at it explicitly, otherwise role markers or tool-call formatting may be wrong.

**Ngày phát hành: 2026-11-23** | **Phiên bản: V3.9**

## Điểm nổi bật

- **Tác vụ dài hạn (cốt lõi của bản này)**: thực thi nhiều bước ổn định hơn trong ngữ cảnh cỡ 250K
- **Dung lượng nhỏ hơn**: **13.95 GB** (lượng tử hóa hỗn hợp IQ3_XXS), trong khi Q4_K_M thông thường khoảng **21~22 GB**, dung lượng triển khai giảm khoảng **8~9 GB**
- **Mức VRAM tối thiểu thấp hơn**: chạy được từ **8 GB VRAM** (phần còn lại đẩy sang RAM hệ thống); card 16 GB có thể bật ngữ cảnh đầy đủ 250K, đo được khoảng **15.5 GB** VRAM
- **Suy luận bảy chiều + LOOP**: thích ứng tư duy có cấu trúc theo độ phức tạp của tác vụ và tự kiểm tra công việc phức tạp
- **Thị giác**: đọc ảnh chụp màn hình và biểu đồ cục bộ
- **Đa ngôn ngữ**: kế thừa **201 ngôn ngữ và phương ngữ** của nền tảng Qwen3.6; **khả năng hiểu tiếng Trung và tiếng Anh rất xuất sắc**

## Thông số kỹ thuật

| Mục | Giá trị |
| --- | --- |
| Mô hình nền | Occamy-1.0-35B-A3B (kiến trúc Qwen3.6-35B-A3B) |
| Số tham số | 35B MoE |
| Lượng tử hóa | MoziSmartBit hỗn hợp (lớp expert IQ3_XXS + occamy imatrix) |
| Chất lượng lượng tử hóa | PPL 8.3044 (+0.47% so với BF16) |
| Độ dài ngữ cảnh | 256K (262,144 token) |
| Kích thước tệp chính | **13.95 GB** |
| Tệp thị giác | 0.61 GB (Q8_0 mmproj) |
| Mẫu chat | **Nhúng trong GGUF** |
| Standalone .jinja | Also shipped in this repo, for clients that do not read the embedded template (LM Studio / Ollama / Jan) |
| VRAM tối thiểu | **8 GB** (khi offload) |
| VRAM khuyến nghị | 12 GB (full 250K, ~3.5 GB offloaded to RAM, slower) / 16 GB (fully resident, ~15.5 GB) / 24 GB+ (250K + vision) |
| Giải mã suy đoán | **Không hỗ trợ (không có đầu MTP, phải tắt)** |
| Giấy phép | Miễn phí cho mục đích thương mại |

## Cấu hình VRAM và ngữ cảnh

| VRAM | Ngữ cảnh | Bộ nhớ đệm KV | Ghi chú |
| --- | --- | --- | --- |
| 8 GB | 16K-32K | q4_0 | Đẩy các lớp sang RAM; chậm hơn nhưng vẫn chạy được |
| 12 GB | **full 250K** | q4_0 | Recommended; ~3.5 GB offloaded to RAM, slower |
| 24 GB+ | 256K + thị giác | q4_0 | An toàn nhất |

> Bộ nhớ đệm KV phải là `q4_0`. `q8_0` làm VRAM tăng đủ để card 16 GB không còn vừa.

## Tham số khuyến nghị

```text
context length : 262144 (250K full context)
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

1. Đặt tệp GGUF và tệp mmproj vào cùng một thư mục
2. Trỏ LM Studio vào thư mục đó rồi nạp tệp GGUF
3. Đặt ngữ cảnh là 262144, chất lượng bộ nhớ đệm KV là Q4_0 và giữ giải mã suy đoán ở trạng thái tắt

## Đánh giá

Bản phát hành này theo đường cơ sở đánh giá của **Occamy-1.0** (mô hình nền đã thay đổi, nên các số liệu Ornith-1.5 của V3.8 không so sánh trực tiếp được):

| Mục | Kết quả |
| --- | --- |
| Năng lực tổng quát | Theo tiêu chuẩn đánh giá MoziAier-35B-3.9 (MMLU / GSM8K / HumanEval và các bộ khác) |
| Suy hao lượng tử hóa | PPL 8.3044, chỉ +0.47% so với BF16 |
| Ngữ cảnh dài | Vượt qua bài kiểm tra áp lực ngữ cảnh cỡ 250K; các dữ kiện được cài vào được nhớ lại chính xác |
| Gọi công cụ | Đúng định dạng một lượt và nhiều lượt, hỗ trợ gọi song song |
| Thị giác | Đã kiểm chứng khả năng hiểu ảnh chụp màn hình và đọc biểu đồ |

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


## Tải xuống

| Tệp | Kích thước | Ghi chú |
| --- | --- | --- |
| `MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf` | 13.95 GB | Mô hình chính, **mẫu chat nhúng sẵn** |
| `MoziAier-35B-V3.9-mmproj-Q8_0.gguf` | 0.61 GB | Bộ chiếu thị giác (chỉ cần nếu bạn dùng hình ảnh) |

## Bắt đầu nhanh

### 1. Tải xuống

Tải cả hai tệp từ HuggingFace, ModelScope hoặc GitHub về cùng một thư mục.

### 2. Khởi động máy chủ

Dùng lệnh llama.cpp ở trên; cổng mặc định là 20016.

### 3. Gọi mô hình

```bash
curl http://127.0.0.1:20016/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Hello"}]}'
```

### Bố cục thư mục

```text
MoziAier-35B-V3.9/
├── MoziAier-35B-A3B-3.9-MOE-IQ3_XXS.gguf
├── MoziAier-35B-V3.9-mmproj-Q8_0.gguf
└── README.md
```

## Khác biệt so với V3.8

| Mục | V3.8 | V3.9 |
| --- | --- | --- |
| Mô hình nền | Ornith-1.5-35B-A3B | Occamy-1.0-35B-A3B |
| Kích thước tệp chính | Q4_K_M thông thường khoảng 21~22 GB | **13.95 GB** |
| MTP | Có | **Không có** |
| Mẫu chat | Jinja bên ngoài | **Nhúng trong GGUF + .jinja riêng (phải chỉ định rõ)** |
| Tác vụ dài hạn | Đường cơ sở | **Nâng cấp cốt lõi** |
| VRAM tối thiểu | 20 GB+ | **8 GB** (khi offload) |

## Giấy phép

Mô hình phái sinh từ Occamy-1.0; xem `LICENSE` và `NOTICE` trong kho lưu trữ này. Miễn phí cho mục đích thương mại. Giữ lại README này và các tệp giấy phép khi phân phối lại.

## Miễn trừ trách nhiệm

Đầu ra của mô hình mang tính xác suất và có thể chứa sai sót. Hãy để chuyên gia có chuyên môn xem xét các đầu ra được dùng trong lĩnh vực tài chính, y tế hoặc pháp lý. Người dùng chịu trách nhiệm về cách mình sử dụng đầu ra.

## Liên hệ

- Tác giả: MoziAier
- Nhóm: MoziAier
- Kho lưu trữ: công bố trên HuggingFace, ModelScope và GitHub