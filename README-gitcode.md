# MoziAier-35B-A3B-MOE V4.0 · GitCode 模型仓下载指引

> **这是 GitCode（AtomGit）的「模型仓」**：`repo_type=model`、`public`，**三份产物已全部上传，远端字节与本地逐一核过一致**，全部可匿名直接下载，国内直连、不需要代理。
>
> 🔴 **早期文档的结论已更正**：过去写过「GitCode 放不下权重、只能放文档」——那是把大文件传进了**代码仓**（代码仓的 LFS 配额只有 2 GiB）得出的错误结论。**模型仓的配额 1 TB 起步，单文件上限实测不存在（26.5 GB 的文件探测返回 200）**，主模型就在本仓库里，不必去别的平台取。

## 一、仓库信息

| 项 | 值 |
|---|---|
| 仓库地址 | `https://gitcode.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF` |
| 类型 / 可见性 | 模型仓（`repo_type=model`）/ public |
| 下载域名 | `https://hub.atomgit.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF/resolve/main/<文件名>` |
| 存储配额 | 1 TB 起步（模型仓） |
| 产物完整度 | **三份齐全**（主模型 / mmproj / 模板），远端字节与本地一致；**MTP 头内嵌在主模型里，没有独立文件** |

## 二、三份产物清单

三份文件**放在同一个目录里**再启动，下面的命令都假设它们并排。

| 文件名 | 字节数 | 体积 | 说明 |
|---|---|---|---|
| `MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf` | **26,495,695,904** | 24.68 GiB | **主模型，必下**。MoE A3B，自研分层混合量化，**内嵌 V4 聊天模板** |
| `MoziAier-35B-V4.0-chat-template.jinja` | **26,185** | 26 KB | 聊天模板，与主模型内嵌的那份**逐字节相同**；给不读内嵌模板的客户端备用 |
| `MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf` | **614,194,272** | 586 MiB | 视觉投影器，**要看图才下**；视觉质量尚未验收 |

sha256 前 16 位（完整值见 `MODEL_CARD.zh.md`）：

```text
MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf   2CBE34D30DF4AD0E
MoziAier-35B-V4.0-chat-template.jinja              D1829832A3D45A44
MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf     90608999F4718FCB
```

> 主模型的 sha256 与远端 ETag 已核一致（服务端返回 `X-Linked-Etag: 2cbe34d3…062f9`、
> `X-Linked-Size: 26495695904`），下载完可以直接比对。

## 三、下载方式 A：网页直接点

1. 打开 <https://gitcode.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF>
2. 进入 `main` 分支根目录，看到上表三份文件
3. 点文件名右侧的「下载」图标即可

主模型 24.68 GiB，**建议用带断点续传的下载器**（IDM、Motrix、迅雷等都行）；浏览器直接另存中断一次要重头再来。

## 四、下载方式 B：命令行

### B1 · wget / curl（推荐，一条一条下）

把 `BASE` 设成下面这一行，三份文件只是换文件名：

```powershell
$BASE = "https://hub.atomgit.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF/resolve/main"
```

Windows 10/11 自带 `curl.exe`：

```powershell
curl.exe -L -C - -o "MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf" "$BASE/MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf?download=true"
curl.exe -L -C - -o "MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf"        "$BASE/MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf?download=true"
curl.exe -L -C - -o "MoziAier-35B-V4.0-chat-template.jinja"                 "$BASE/MoziAier-35B-V4.0-chat-template.jinja?download=true"
```

Linux / macOS / WSL：

```bash
BASE="https://hub.atomgit.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF/resolve/main"
wget -c "$BASE/MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf?download=true" \
     -O MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf
```

- `-C -`（curl）/ `-c`（wget）= **断点续传**，断了重跑同一条命令即可接着下
- PowerShell 里 URL 含 `?` 和 `&`，**必须加引号**，否则 `?` 之后的参数被上传参数吃掉
- 下完核对字节数（`(Get-Item <文件>).Length`）应与 §二 表格完全一致

### B2 · git clone（要整仓时用）

```powershell
git lfs install
git clone https://gitcode.com/MoziAier/MoziAier-35B-A3B-MOE-GGUF.git
cd MoziAier-35B-A3B-MOE-GGUF
git lfs pull
```

> ⚠️ **不装 git-lfs**，`.gguf` 只会拉到几百字节的 pointer 文件，不是真模型。
> 只想取单个文件时用 B1 更省事（不用把整个仓的历史都拉下来）。

### B3 · atomgit CLI

装了 atomgit 命令行工具也可以用它直接下模型仓文件，具体子命令以该工具 `--help` 为准（不同版本参数有差异）；不确定就用 B1，效果一样。

## 五、🔴 `?download=true` 不能省

**三份文件的下载链接都要带 `?download=true`。省掉它，浏览器另存、不跟随跳转的脚本、部分下载器会拿到 401。**

原因：模型仓的大文件不直接由 `hub.atomgit.com` 出，而是先 **302 跳转到 LFS CDN**（`lfs-ai-cdn.gitcode.com`），由服务端签发一张**有效期 1 小时的证书**再换内容。`?download=true` 直接命中「下载」这条签发链路，一步到位；省掉它就要多走一次 302 换签名，而「另存为」或不会自动跟随跳转的客户端在这一步拿不到有效证书，表现就是 **401 Unauthorized**。

> 实测口径（2026-12-05）：`curl -L -r 0-15` 带与不带参数**都能拿到 206**（不带时先 302 再跳 CDN）。所以**带了不会出错、不带则可能出错** —— 一律带上最稳。

排查口诀，拿到 401 时依次试：

1. 链接结尾是不是漏了 `?download=true`（最常见）
2. 是不是被前面的跳转绕丢了参数（脚本里重新拼 URL 时最容易发生）→ 加 `-L` 跟随跳转
3. 证书过期（1 小时）→ 重新请求一次拿新链接，不要去缓存旧的重定向地址

## 六、本仓库已包含全部三份产物

- ✅ **主模型在本仓库**：`MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf`（26,495,695,904 B）
- ✅ **视觉投影器在本仓库**：`MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf`（614,194,272 B）
- ✅ **聊天模板在本仓库**：`MoziAier-35B-V4.0-chat-template.jinja`（26,185 B）

**三份齐全，在本仓库一次取完即可，不需要再去其他平台补齐主模型。** 远端字节与本地已逐一核对一致。

> 🔴 **MTP 不需要下载任何文件**：第 41 层 `blk.40.*` 那 30 个张量（0.6523 GiB）就是完整 MTP 头，已经躺在主模型里，**默认开启**。
> 旧版单独发布的 `MTP-Q4_K_M` 等 4 份外部 draft 文件**已于 2026-12-06 全部删除**，别再去找。

## 七、兼容性

三份都是标准 GGUF / jinja，任何支持 GGUF 的运行时都能直接加载：

| 运行时 | 用法 | 备注 |
|---|---|---|
| **LM Studio** | 把三份放进同一个模型目录 → 搜索本地模型 → 选主模型 | LM Studio **不读 GGUF 内嵌模板**，模板文件要一并放进去 |
| **llama.cpp**（`llama-server` / `llama-cli`） | 见 §八 最小启动命令 | 官方版即可，**不需要** `llama-tq` 三值引擎 |
| **Ollama** | 写 `Modelfile`：`FROM ./MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf` 再 `ollama create` | 视觉要额外 `FROM` mmproj；模板用 `TEMPLATE` 指定 |

- 是**标准 ggml 类型**（IQ3_XXS 分层混合），不是三值量化（PTQ1_0 / PQ2_0），所以**官方 llama.cpp 直接能读**
- 需要更新版本的 llama.cpp 才认 Qwen4 架构；旧版本可能加载失败，先 `--version` 核对

## 八、最小启动命令

```powershell
llama-server.exe `
  -m MoziAier-35B-A3B-V4.0-IQ3_XXS-Qwen4-35B-A3B.gguf `
  --mmproj MoziAier-35B-V4.0-mmproj-Q8_0-qwen4.0-35B.gguf `
  -c 256000 -ngl 999 -np 1 -fa on -ctk q4_0 -ctv q4_0 `
  --reasoning off --jinja
```

- 模板已内嵌进 GGUF（26,185 B），**不需要** `--chat-template-file`；客户端不读内嵌模板时才追加该参数
- 🔴 **默认开 MTP**：主 GGUF 自带 MTP 头，加 `--spec-type draft-mtp --spec-draft-n-max 2`（自 2026-12-06 起为默认，冷态 decode +8~12%，显存 +1.9~2.2 GB）。**不要**加 `--spec-draft-model`（外部文件时代的写法）
- 上下文出厂 256K（`-c 256000`），底座原生上限 1M；512K 已实测，1M 未实测
- 35B 未进入三值量化线，不需要 `llama-tq` 引擎
- 设备索引会翻转，启动前先 `--list-devices` 按卡名核对，再补 `--device <你的卡>`
- 显存：不开 MTP 实测 16.49~16.64 GiB，**开 MTP 约 18.8 GB**；其余约 10.73 GiB（PLE / engram 表）常驻系统内存，**20 GB 级显卡可跑 500K**

## 九、许可与致谢

- 底座：阿里 Qwen 团队开源的 **Qwen4-35B-A3B**（35B 总参 / 每 token 激活 3B / 256 专家），许可随底座
- 本仓库许可与归属：`LICENSE.zh-CN.md`、`NOTICE`、`MODIFICATIONS.md`（量化改动声明）
- 推断引擎：[llama.cpp](https://github.com/ggml-org/llama.cpp)
- 完整技术细节、评测口径、已知限制：`MODEL_CARD.zh.md` / `MODEL_CARD.md`
- 量化报告（体积 / BPW / PPL 逐项）：`V4.0/quant_report.md`

## 十、其他分发渠道

本仓库是**国内主通道**。如需与其他平台核对或走镜像，同一套产物也在：

| 平台 | 地址 |
|---|---|
| HuggingFace | `https://huggingface.co/MoziAier/MoziAier-35B-A3B-MOE` |
| ModelScope（魔搭） | `https://modelscope.cn/models/MoziAier/MoziAier-35B-A3B-MOE` |
| GitHub | 文档与代码，不含大文件 |
