# 单张 RTX 4050 Laptop 6GB 跑 Qwen4-35B-A3B：结构化输出 86.6 tok/s，48K 上下文

在一张 6 GB 的笔记本显卡上跑 35B MoE 模型。Strata 内置 Benchmark（v0.1.97）实测：
**对话 43.4 tok/s、结构化 JSON 86.6 tok/s、散文 47.3 tok/s**，17K prompt 的 **prefill 1103 tok/s**。
上下文档位 **49152（48K）**，KV 用 `k8v4` + `--kv-resident 20480`。

下面每一个数字都是这台机器上实测的，没有外推。

*[English version](RTX4050-Laptop-6GB.md)*

---

## 测试平台

| 项目 | 配置 |
|---|---|
| 显卡 | NVIDIA GeForce RTX 4050 Laptop GPU，6141 MiB（6 GB），驱动 617.42 |
| CPU | AMD Ryzen 7 7735H，8 核 16 线程 |
| 内存 | 32 GB（系统可见 31.2 GiB） |
| 系统 | Windows 11 专业版，Build 26200 |
| 引擎 | Strata 0.1.97（`strata.exe`，CUDA 13 Windows 构建） |
| 模型 | Qwen4-35B-A3B-Abliterated-Q4_K_M（基于 UD-Q4_K_XL 的 abliterated 衍生版，按 Strata「自有 GGUF」导入并切成 trunk40 + 主 GGUF/PLE 两部分） |
| MTP 草稿头 | `mtp-rt-blk40`，`--spec 2 --spec-min-p 0.5` |
| 视觉 | `mmproj-Qwen4-35B-A3B-BF16.gguf`（`strata-vision` 在 CPU 上跑） |

> **这台机器是日常在用的笔记本，不是专用推理服务器**：测试时有桌面环境、浏览器和其他常驻程序在跑，
> 显存几乎被模型吃满（引擎自报加载后只剩约 90 MiB 空闲，见下方「注意事项」）。
> 如果你在更干净的机器上复现，数字可能略有出入；反过来，如果你的后台更重，速度可能更低。

---

## 实测数据

### Strata 内置 Benchmark（v0.1.97，一次完整跑，88.4 秒）

| 阶段 | 速度 | 生成 token 数 | 草稿提案 / 命中 | 命中率 |
|---|---:|---:|---:|---:|
| Conversation（日常对话） | **43.4 tok/s** | 926 | 523 / 380 | 72.7% |
| Structured JSON（结构化输出） | **86.6 tok/s** | 2048 | 1477 / 1464 | 99.1% |
| Prose（散文/长文） | **47.3 tok/s** | 1200 | 760 / 463 | 60.9% |
| Prefill（17K prompt） | **1103 tok/s** | 16700 | — | — |

- 上下文档位 49152，seed 1198630985，总耗时 88,443 ms，结果来自引擎自身（`source: engine`）。
- 原始结果文件见 [`benchmark-result.json`](benchmark-result.json)，界面截图见 [`benchmark-2026-12-31-86.6.png`](benchmark-2026-12-31-86.6.png)。

**说实话的一句**：86.6 那条结构化 JSON 是最好情况——测试文本重复度高，MTP 草稿头命中率 99.1%。
日常问答/写代码这类自然文本看 Conversation 43.4 和 Prose 47.3 更准。

### 真实请求（同一套 48K 配置，非 Benchmark）

引擎日志里的一次长回复（7626 token prompt，生成 4612 token）：

| 指标 | 数值 |
|---|---:|
| Prefill（7.6K prompt） | **675.9 tok/s**（7626 token 用了 11.28 秒） |
| Decode | **49.8 tok/s**（4612 token 用了 92.6 秒） |
| MTP 草稿命中 | 1657 / 3115（53.2%） |
| Decode 专家缓存命中率 | 76.6% |

正常聊天回复（几百到一千多 token）的引擎日志一般在 **44–50 tok/s**。

### 上下文档位的取舍：32K → 48K → 64K

同一天对 32K / 48K 档位各跑过 Benchmark（`native-jobs.json`）：

| 时间（本地） | `--max-context` | Conversation | Structured JSON | Prose | Prefill (17K) |
|---|---:|---:|---:|---:|---:|
| 20:56 | 32768 | 44.5 | 89.9 | 48.8 | 778 |
| 20:58 | 32768 | 45.0 | 84.6 | 46.7 | 772 |
| 22:11 | 49152 | 45.9 | 86.4 | 46.5 | 1167 |
| 22:25 | 49152 | 33.3 | 55.5 | 39.9 | 924 |
| 22:31 | 49152 | 43.4 | 86.6 | 47.3 | 1103 |

- 48K 档位没有比 32K 慢（prefill 反而更高，原因是 `--prefill auto` 在这张卡上取 8192 分块）；
  22:25 那一次明显偏低，属于同配置的异常跑（原因未深究，可能受当时后台负载影响），不能算常态，如实列出供参考。
- 64K（65536）也试过，之后回退到 48K：在这台 6 GB 卡上 48K 已够日常和工作台长对话使用，同时把显存留给专家缓存更稳。
- 32K 以上用到了 `--kv k8v4 --kv-resident 20480 --kv-grow`：每个 QSA 层的 49152 个 KV 单元里 20480 个放显存，
  其余放锁页内存，引擎日志报 **0.37 GiB 锁页内存**。

### 当天其它 Benchmark 截图（同一台机、同一天）

| 截图时间 | Conversation | Structured JSON | Prose | Prefill (17K) |
|---|---:|---:|---:|---:|
| 15:48 | 24.8 | 50.3 | 28.4 | 737 |
| 16:05 | 32.9 | 75.2 | 36.3 | 768 |
| 18:07 | 29.3 | 58.8 | 32.6 | 770 |
| 19:07 | 33.7 | 77.1 | 36.1 | 791 |
| 21:00 | 45.0 | 84.6 | 46.7 | 772 |
| 22:33 | 43.4 | 86.6 | 47.3 | 1103 |

（这六张是调参过程中随手截的图，前几次的完整参数没有逐张留档，只有最后两次能和 `native-jobs.json` 一一对上。）

---

## 加载后的内存分配（引擎日志）

| 项目 | 数值 |
|---|---:|
| 原生 dense 矩阵（`STRATA_NATIVE_DENSE_ARENA=1`） | 250 个矩阵，875.1 MiB，1 个 arena |
| MTP 草稿层 | 606 MiB 显存（专家 498 MiB + dense 61 MiB） |
| 专家缓存（`--expert-cache auto --expert-cache-per-layer`） | **760 槽，1.35 GiB 显存**，每层 19 槽 |
| KV（`k8v4`，`--kv-resident 20480`，ctx 49152） | 20480 单元/层在显存，其余在 0.37 GiB 锁页内存 |
| 常驻内存的专家（`--resident-experts`） | 约 12.59 GiB |
| 视觉塔 | `strata-vision` 在 CPU 上，8 线程 |
| 引擎自报剩余可用显存 | 约 90 MiB（加载完成后） |

CPU 线程：`--host-core sibling` → 7 个 pool worker 绑在物理核 2,4,…,14，host 线程在 1 号核（8 核 16 线程，自动留出同核的 SMT 兄弟核）。

---

## 参数清单

路径是占位符，换成你自己的：

| 参数 | 值 | 为什么 / 引擎日志里的效果 |
|---|---|---|
| exe | `strata.exe` | Strata 0.1.97，CUDA 13 Windows 构建（`...\components\shapes\q4_lite\engine\0.1.97-windows-x86_64-cuda-cuda13\strata.exe`） |
| `--serve` | 开关 | OpenAI 兼容 HTTP 服务（`/v1`），桌面工作台也走它 |
| `--pack` | `<STRATA_DATA>\packs\qwen4-35b-a3b-custom-qwen4-35b-a3b-abliterated-q4-k-m` | Strata 导入自定义 GGUF 时生成的 pack（dense + tokenizer） |
| `--native` | `<MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M-trunk40.gguf` | 40 层主干 GGUF（20.0 GB） |
| `--native-dense-gguf` | `<MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M-trunk40.gguf` | 同一个文件 |
| `--ple-gguf` | `<MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M.gguf` | 带 1.6 亿行 PLE 查表的主 GGUF（33.6 GB） |
| `--expert-profile` | `<STRATA_DATA>\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\...\expert-profile-40x256.bin` | 专家排序表（10240 ranked pairs，按 10240 槽构建；6 GB 卡上实际用其中 760 槽） |
| `--expert-cache` | `auto` | 引擎按空闲显存自己分：746 → 760 槽（1.35 GiB） |
| `--expert-cache-per-layer` | 开关 | 每层独立槽位（19 槽/层），而不是全局共享 |
| `--resident-experts` | 开关 | 驻留专家直接在 GPU 上算（引擎日志：R4 hit path ON） |
| `--kv` | `k8v4` | K 8 位、V 4 位的 KV 压缩；比 int8 省显存/RAM |
| `--max-context` | `49152` | 48K 档：比 32K 能放下完整工作台上下文，又不挤占专家缓存 |
| `--kv-resident` | `20480` | 每层 20480 个 KV 单元常驻显存，其余锁页内存 |
| `--kv-grow` | 开关 | （该组合下引擎日志显示为关闭，保留在配置里） |
| `--prefill` | `auto` | 这张 6 GB 卡上自动取 8192 分块（日志有说明） |
| `--ram-keep-gib` | `0` | 不再额外锁 RAM 给专家，给系统/其它程序留空间 |
| `--host-core` | `sibling` | 7 个 worker 各占一个物理核，host 线程用它的兄弟线程 |
| `--lookup-max-t` | `0` | 关掉 lookup 投机（与 MTP 不叠；试验中关掉它更快） |
| `--conversation-cache-mib` | `512` | 会话缓存大小 |
| `--conversation-cache-min-tokens` | `1024` | 少于 1024 token 的轮次不 park |
| `--mtp` | `<MODEL_DIR>\mtp-rt-blk40` | MTP 草稿头（引擎日志：Drafting: MTP） |
| `--spec` | `2` | MTP 投机窗口 2 |
| `--spec-min-p` | `0.5` | 草稿接受的最低置信度门槛 |
| `--mtp-draft-vocab` | `<STRATA_APP>\control\data\draft_vocab.bin` | 草稿词表 |
| `--vram-reserve-mib` | `0` | **激进值**：不留显存余量。见下方「注意事项」 |
| `--vision` | 开关 | 启用视觉；`strata-vision` 进程加载 `mmproj-Qwen4-35B-A3B-BF16.gguf` |

环境变量（写在 Strata 的模型配置 JSON 的 `env` 里）：

| 变量 | 值 | 说明 |
|---|---|---|
| `STRATA_NATIVE_DENSE_ARENA` | `1` | 把 250 个原生 dense 矩阵打进 1 个 875 MiB 的 arena（日志确认生效） |
| `STRATA_RESIDENT_HEADROOM_GIB` | `2` | 内存守护留 2 GiB 余量（日志显示 guard floor 2560 MiB） |

### 命令行

```bat
strata.exe --serve ^
  --pack <STRATA_DATA>\packs\qwen4-35b-a3b-custom-qwen4-35b-a3b-abliterated-q4-k-m ^
  --native <MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M-trunk40.gguf ^
  --ple-gguf <MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M.gguf ^
  --expert-profile <STRATA_DATA>\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\qwen4-35b-a3b-custom-qwen4-35b-a3b-abliterated-q4-k-m\expert-profile-40x256.bin ^
  --expert-cache auto --expert-cache-per-layer --resident-experts ^
  --kv k8v4 --kv-resident 20480 --kv-grow --max-context 49152 ^
  --native-dense-gguf <MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M-trunk40.gguf ^
  --prefill auto --ram-keep-gib 0 --host-core sibling ^
  --conversation-cache-mib 512 --conversation-cache-min-tokens 1024 ^
  --lookup-max-t 0 --vram-reserve-mib 0 --vision ^
  --mtp <MODEL_DIR>\mtp-rt-blk40 --spec 2 --spec-min-p 0.5 ^
  --mtp-draft-vocab <STRATA_APP>\control\data\draft_vocab.bin
```

加上环境变量 `STRATA_NATIVE_DENSE_ARENA=1` 和 `STRATA_RESIDENT_HEADROOM_GIB=2`。
完整配置样例见 [`strata-model-config.example.json`](strata-model-config.example.json)（占位符版本）。

占位符：

- `<STRATA_APP>` —— Strata 程序目录（例如 `...\Programs\Strata`）
- `<STRATA_DATA>` —— Strata 数据目录（例如 `<STRATA_APP>\Strata-data`）
- `<MODEL_DIR>` —— 放 trunk40 / 主 GGUF / mmproj / mtp-rt-blk40 的目录

---

## 注意事项 / 已知取舍

1. **`--vram-reserve-mib 0` 低于 Windows WDDM 的建议安全线**。引擎日志明确警告：
   `--vram-reserve-mib 0 is below the Windows WDDM safety floor (640 MiB on this 6.0 GiB card); ... the driver may page GPU memory to host RAM`。
   实测能跑，但显存只剩约 90 MiB，别的程序一抢显存就会掉速。**不稳就把它改回 384（或引擎建议的 422），或把上下文降回 32K。**
2. **这张卡吃不到引擎的两条快速路径**（日志原话）：
   - `STRATA_KQP_CUDA skipped ... requires discrete CUDA sm_86 / sm_89 / sm_120 (>=28 SMs, >=7.0 GiB, >=96 KiB smem)` —— 4050 Laptop 只有 20 个 SM、6.0 GiB，退回标准 kernel；
   - `STRATA_KQP_PARALLEL refused ... requires discrete CUDA sm_80+ GPU (>=6 GiB); running stock path`。
   - 也就是说下面这个成绩不是在「开了全部加速」的卡上跑出来的。
3. **`k8v4` 的 V 是 4 位**：这是用一点 KV 精度换显存/内存的做法；在意长上下文质量的话可以把 `--kv` 换回 `int8`（`--kv-resident` 的内存占用会上升）。
4. **模型的 33.6 GB 主 GGUF 带 1.6 亿行 PLE 表**，跑分期间 PLE 用 mmap/direct 读取；磁盘是 NVMe SSD。
5. **Benchmark 的 Structured JSON 是最好情况**（草稿接受率 99.1%）；自然文本请看 Conversation 43.4 / Prose 47.3 / 真实请求 49.8。
6. 这张卡是 6 GB 显存 + 32 GB 内存的本子，**可以同时干别的事**（这台机器测试时就开着浏览器和桌面程序）。

---

## 测试方法

- 数据来源：Strata Desktop 的内置 Benchmark（v0.1.97 卡片，结果写入 `~/.strata/data/native-benchmark.json` 和 `native-jobs.json`）。
  四个阶段：Conversation、Structured JSON、Prose、Prefill（17K prompt）；每次跑 88–124 秒。
- 原始结果：本目录 [`benchmark-result.json`](benchmark-result.json)（最终 22:33 那次）以及正文里列出的 `native-jobs.json` 历史记录。
- 截图：[`benchmark-2026-12-31-86.6.png`](benchmark-2026-12-31-86.6.png)。
- 真实请求数字取自引擎日志 `strata serve: prompt ... generated ... drafts accepted ...` 行。

---

如果这份配置帮你省了时间，点个 star 能让更多人找到它。
