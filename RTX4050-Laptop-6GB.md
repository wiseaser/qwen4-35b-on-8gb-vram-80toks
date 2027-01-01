# Qwen4-35B-A3B on a single RTX 4050 Laptop 6GB: 86.6 tok/s structured, 48K context

Running a 35B MoE model on a 6 GB laptop GPU. Strata's built-in benchmark (v0.1.97) measured:
**43.4 tok/s conversation, 86.6 tok/s structured JSON, 47.3 tok/s prose**, and **1103 tok/s prefill**
on a 17K prompt. Context tier **49152 (48K)**, KV in `k8v4` with `--kv-resident 20480`.

Every number below was measured on the machine described in the next section. Nothing is extrapolated.

*[中文版本 / Chinese version](RTX4050-Laptop-6GB.zh-CN.md)*

---

## Test platform

| Item | Spec |
|---|---|
| GPU | NVIDIA GeForce RTX 4050 Laptop GPU, 6141 MiB (6 GB), driver 617.42 |
| CPU | AMD Ryzen 7 7735H, 8C/16T |
| RAM | 32 GB (31.2 GiB visible) |
| OS | Windows 11 Pro, build 26200 |
| Engine | Strata 0.1.97 (`strata.exe`, CUDA 13 Windows build) |
| Model | Qwen4-35B-A3B-Abliterated-Q4_K_M (abliterated derivative of UD-Q4_K_XL, imported as a custom GGUF and split into trunk40 + main GGUF/PLE) |
| MTP draft head | `mtp-rt-blk40`, `--spec 2 --spec-min-p 0.5` |
| Vision | `mmproj-Qwen4-35B-A3B-BF16.gguf` (`strata-vision` runs on CPU) |

> **This is a daily-driver laptop, not a dedicated inference server.** Desktop, browser and other
> resident apps were running during the test, and VRAM was nearly full (the engine reported about
> 90 MiB free after load — see caveats). A cleaner box may score slightly differently; a busier one
> may score lower.

---

## Results

### Strata built-in benchmark (v0.1.97, one full run, 88.4 s)

| Stage | Speed | Tokens generated | Drafts proposed / accepted | Acceptance |
|---|---:|---:|---:|---:|
| Conversation | **43.4 tok/s** | 926 | 523 / 380 | 72.7% |
| Structured JSON | **86.6 tok/s** | 2048 | 1477 / 1464 | 99.1% |
| Prose | **47.3 tok/s** | 1200 | 760 / 463 | 60.9% |
| Prefill (17K prompt) | **1103 tok/s** | 16700 | — | — |

- Context tier 49152, seed 1198630985, total duration 88,443 ms, `source: engine`.
- Raw result: [`benchmark-result.json`](benchmark-result.json); UI card: [`benchmark-2026-12-31-86.6.png`](benchmark-2026-12-31-86.6.png).

**Honest caveat:** the 86.6 structured-JSON figure is the best case — the test text is highly
repetitive, so the MTP draft head accepts 99.1%. For day-to-day chat/coding use, look at
Conversation 43.4 and Prose 47.3.

### A real request (same 48K config, not the benchmark)

One long reply from the engine log (7,626-token prompt, 4,612 tokens generated):

| Metric | Value |
|---|---:|
| Prefill (7.6K prompt) | **675.9 tok/s** (7,626 tokens in 11.28 s) |
| Decode | **49.8 tok/s** (4,612 tokens in 92.6 s) |
| MTP drafts accepted | 1,657 / 3,115 (53.2%) |
| Decode expert-cache hit rate | 76.6% |

Normal chat replies (a few hundred to ~1,200 tokens) show **44–50 tok/s** in the engine log.

### Context tiers: 32K → 48K → 64K

Benchmarks on the same day at 32K / 48K (`native-jobs.json`):

| Local time | `--max-context` | Conversation | Structured JSON | Prose | Prefill (17K) |
|---|---:|---:|---:|---:|---:|
| 20:56 | 32768 | 44.5 | 89.9 | 48.8 | 778 |
| 20:58 | 32768 | 45.0 | 84.6 | 46.7 | 772 |
| 22:11 | 49152 | 45.9 | 86.4 | 46.5 | 1167 |
| 22:25 | 49152 | 33.3 | 55.5 | 39.9 | 924 |
| 22:31 | 49152 | 43.4 | 86.6 | 47.3 | 1103 |

- 48K is not slower than 32K (prefill is even higher; `--prefill auto` picks an 8192 chunk on this card).
  The 22:25 run was an outlier whose cause was not investigated (possibly background load); it is listed for transparency, not as typical.
- 64K (65536) was tried too and then reverted to 48K: on this 6 GB card 48K is enough for daily use and long
  workbench chats, while leaving VRAM for the expert cache.
- Above 32K uses `--kv k8v4 --kv-resident 20480 --kv-grow`: of 49152 KV cells per QSA layer, 20480
  live in VRAM and the rest in pinned RAM — the engine log reports **0.37 GiB pinned RAM**.

### Other benchmark cards from the same day (same machine)

| Screenshot time | Conversation | Structured JSON | Prose | Prefill (17K) |
|---|---:|---:|---:|---:|
| 15:48 | 24.8 | 50.3 | 28.4 | 737 |
| 16:05 | 32.9 | 75.2 | 36.3 | 768 |
| 18:07 | 29.3 | 58.8 | 32.6 | 770 |
| 19:07 | 33.7 | 77.1 | 36.1 | 791 |
| 21:00 | 45.0 | 84.6 | 46.7 | 772 |
| 22:33 | 43.4 | 86.6 | 47.3 | 1103 |

(The first four were quick tuning snapshots without archived configs; only the last two map 1:1 to `native-jobs.json`.)

---

## Memory layout after load (from the engine log)

| Item | Value |
|---|---:|
| Native dense matrices (`STRATA_NATIVE_DENSE_ARENA=1`) | 250 matrices, 875.1 MiB, packed in one arena |
| MTP draft layer | 606 MiB VRAM (experts 498 + dense 61) |
| Expert cache (`--expert-cache auto --expert-cache-per-layer`) | **760 slots, 1.35 GiB VRAM**, 19 slots per layer |
| KV (`k8v4`, `--kv-resident 20480`, ctx 49152) | 20480 cells/layer in VRAM, the rest in 0.37 GiB pinned RAM |
| Resident experts in RAM (`--resident-experts`) | about 12.59 GiB |
| Vision tower | `strata-vision` on CPU, 8 threads |
| Engine-reported free VRAM after load | about 90 MiB |

CPU threads: `--host-core sibling` → 7 pool workers on physical cores 2,4,…,14, host on core 1.

---

## Parameters

Paths are placeholders — point them at your own copy:

| Parameter | Value | Why / what the engine log says |
|---|---|---|
| exe | `strata.exe` | Strata 0.1.97, CUDA 13 Windows build (`...\components\shapes\q4_lite\engine\0.1.97-windows-x86_64-cuda-cuda13\strata.exe`) |
| `--serve` | flag | OpenAI-compatible HTTP server (`/v1`) |
| `--pack` | `<STRATA_DATA>\packs\qwen4-35b-a3b-custom-qwen4-35b-a3b-abliterated-q4-k-m` | pack built by Strata when importing the custom GGUF |
| `--native` | `<MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M-trunk40.gguf` | 40-layer trunk GGUF (20.0 GB) |
| `--native-dense-gguf` | `<MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M-trunk40.gguf` | same file |
| `--ple-gguf` | `<MODEL_DIR>\Qwen4-35B-A3B-Abliterated-Q4_K_M.gguf` | main GGUF carrying the 160M-row PLE table (33.6 GB) |
| `--expert-profile` | `<STRATA_DATA>\models\qwen4-35b-a3b\prepared\UD-Q4_K_XL\...\expert-profile-40x256.bin` | expert ordering (10240 ranked pairs; this 6 GB card uses 760 slots of it) |
| `--expert-cache` | `auto` | engine sizes the cache from free VRAM: 746 → 760 slots (1.35 GiB) |
| `--expert-cache-per-layer` | flag | per-layer slots (19 per layer) instead of one global pool |
| `--resident-experts` | flag | resident experts are computed on the GPU (log: R4 hit path ON) |
| `--kv` | `k8v4` | 8-bit K, 4-bit V KV compression |
| `--max-context` | `49152` | 48K tier |
| `--kv-resident` | `20480` | 20480 KV cells per layer resident in VRAM, rest in pinned RAM |
| `--kv-grow` | flag | kept in the config (the log says it is off in this combination) |
| `--prefill` | `auto` | picks an 8192 chunk on this 6 GB card (see log) |
| `--ram-keep-gib` | `0` | do not pin extra RAM for experts; leave room for the OS |
| `--host-core` | `sibling` | 7 workers on physical cores, host thread on the sibling |
| `--lookup-max-t` | `0` | no lookup drafting (does not stack with MTP; faster without in tuning) |
| `--conversation-cache-mib` | `512` | conversation cache size |
| `--conversation-cache-min-tokens` | `1024` | turns shorter than 1024 tokens are not parked |
| `--mtp` | `<MODEL_DIR>\mtp-rt-blk40` | MTP draft head (log: Drafting: MTP) |
| `--spec` | `2` | MTP spec window 2 |
| `--spec-min-p` | `0.5` | minimum confidence for a draft token |
| `--mtp-draft-vocab` | `<STRATA_APP>\control\data\draft_vocab.bin` | draft vocabulary |
| `--vram-reserve-mib` | `0` | **aggressive** — no VRAM headroom; see caveats |
| `--vision` | flag | enables vision; `strata-vision` loads `mmproj-Qwen4-35B-A3B-BF16.gguf` |

Environment variables (in the `env` block of Strata's model config JSON):

| Variable | Value | Notes |
|---|---|---|
| `STRATA_NATIVE_DENSE_ARENA` | `1` | packs 250 native dense matrices into one 875 MiB arena (confirmed in log) |
| `STRATA_RESIDENT_HEADROOM_GIB` | `2` | memory-guard headroom (log shows a 2560 MiB floor) |

### Command line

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

with environment variables `STRATA_NATIVE_DENSE_ARENA=1` and `STRATA_RESIDENT_HEADROOM_GIB=2`.
A sanitized config example is in [`strata-model-config.example.json`](strata-model-config.example.json).

Placeholders:

- `<STRATA_APP>` — Strata program folder (e.g. `...\Programs\Strata`)
- `<STRATA_DATA>` — Strata data folder (e.g. `<STRATA_APP>\Strata-data`)
- `<MODEL_DIR>` — folder holding trunk40 / main GGUF / mmproj / mtp-rt-blk40

---

## Caveats / trade-offs

1. **`--vram-reserve-mib 0` is below the Windows WDDM safety floor.** The engine warns:
   `--vram-reserve-mib 0 is below the Windows WDDM safety floor (640 MiB on this 6.0 GiB card); ... the driver may page GPU memory to host RAM`.
   It runs in practice, but only ~90 MiB of VRAM is free and another app grabbing VRAM will slow it down.
   **If it feels unstable, set it back to 384 (or the engine's suggested 422), or drop the context to 32K.**
2. **This card misses two of the engine's fast paths** (log quotes):
   - `STRATA_KQP_CUDA skipped ... requires discrete CUDA sm_86 / sm_89 / sm_120 (>=28 SMs, >=7.0 GiB, >=96 KiB smem)` — the 4050 Laptop has only 20 SMs and 6.0 GiB, so it falls back to the standard kernels;
   - `STRATA_KQP_PARALLEL refused ... requires discrete CUDA sm_80+ GPU (>=6 GiB); running stock path`.
   In other words these numbers were not obtained with every acceleration enabled.
3. **`k8v4` uses a 4-bit V**: a memory/precision trade-off. Swap `--kv` back to `int8` if you care more
   about long-context quality (pinned RAM use goes up).
4. The 33.6 GB main GGUF carries the 160M-row PLE table; PLE is read via mmap/direct from an NVMe SSD.
5. **The Structured JSON figure is the best case** (99.1% draft acceptance); natural text is better
   represented by Conversation 43.4 / Prose 47.3 / the real request at 49.8 tok/s.
6. This is a 6 GB + 32 GB laptop that still runs other things (a browser and desktop apps were open during the test).

---

## How these numbers were measured

- Source: Strata Desktop's built-in benchmark (v0.1.97 card; results written to `~/.strata/data/native-benchmark.json` and `native-jobs.json`).
  Four stages: Conversation, Structured JSON, Prose, Prefill (17K prompt); each run takes 88–124 s.
- Raw result: [`benchmark-result.json`](benchmark-result.json) (the final 22:33 run), plus the `native-jobs.json` history listed above.
- Screenshot: [`benchmark-2026-12-31-86.6.png`](benchmark-2026-12-31-86.6.png).
- Real-request figures are taken from engine log lines `strata serve: prompt ... generated ... drafts accepted ...`.

---

If this configuration saves you time, a star helps others find it.
