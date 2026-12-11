# Qwen4-35B-A3B (Rig 1) - recommended configs

Updated: 2026-12-11 · [methodology](../../methodology.md)

`UD-Q4_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP). Model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q4_K_XL`, 2 shards). The PLE table is served from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B, locked in host RAM at 20.3 GiB); a table-only GGUF needs no other change - the row format is read from the file.

`Qwen4-35B-A3B` (35B total = 3B active compute + 20B n-gram embedding (PLE) + 2B MTP; 40 layers = 10 x (3 x (Gated DeltaNet -> MoE) -> 1 x (Qwen Sparse Attention -> MoE)), 256 experts, 8 routed + 1 shared per token). Strata serves this architecture from a separate `q4_lite` shape engine (`strata-q4-lite` 0.1.77 on app 0.2.29), not the Flash-Next engine build. Thinking effort `high` (default; `xhigh`/`high`/`low`/`off` supported), card thinking sampling in the config.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 524288 | Strata | MTP | 2260 | **87.6** | 11355 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, CPU vision encoder |
| UD-Q6_K_XL | 524288 | Strata | MTP | 2067 | **86.5** | 11361 MiB | same flags as UD-Q4_K_XL; slower, Q6_K expert rows |
| UD-Q6_K_XL | 524288 | Speedy 0.7.2 | MTP v1.1 | 2190 | **87.6** | ~11.5 GiB | same pack, `--prefill auto:8192`, MTP + draft vocab, no `--prompt-cache 0`; pass 1 of a cold engine |

## Configs

### UD-Q4_K_XL - Strata `q4_lite` shape engine, 524288

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<pack>/qwen4-35b-a3b-ud-q4_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf",
               "--expert-profile", "<data>/models/qwen4-35b-a3b/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "512",
               "--kv", "int8", "--spec", "2",
               "--max-context", "524288", "--kv-resident", "16384", "--vision"],
      "cwd": "<engine>",
      "tokenizer": "<pack>/qwen4-35b-a3b-ud-q4_k_xl/tokenizer",
      "model_name": "qwen4-35b-a3b-ud-q4_k_xl",
      "arch": "qwen4exp_q4_lite",
      "effort": "high",
      "thinking": "on",
      "drafting": "off",
      "qwen4_mtp": "<mtp>/rt-qwen4",
      "qwen4_mtp_mode": "on",
      "qwen4_mtp_spec": 3,
      "vision": {"exe": "<engine>/strata-vision",
                 "mmproj": "<models>/mmproj-Qwen4-35B-A3B-BF16.gguf",
                 "model": "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf",
                 "gpu": false, "max_tokens": 4096, "min_tokens": 1024, "threads": 8},
      "answer_room": false,
      "sampling": {"temperature": 1.0, "top_p": 0.95, "top_k": 20,
                   "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0},
      "env": {"CUDA_DEVICE_ORDER": "PCI_BUS_ID", "STRATA_NO_ARENA_THP": "1"}
    }

Entry env: `STRATA_KEEP_EMPTY_TURNS=1`. `<engine>` is the shape engine's `current` dir (`components/shapes/q4_lite/engine/current`), `<mtp>`, `<pack>` and `<models>` as in the other Strata pages, and `<data>` is the engine's data folder (the one holding `packs/` and `mtp/`; Qwen4's expert profile lives in its `models/<tag>/`). `qwen4_mtp` / `qwen4_mtp_mode` / `qwen4_mtp_spec` are the Qwen4 sidecar keys the serve layer turns into `--mtp` + `--spec`; `drafting` stays `off` because the MTP path is driven by them. `effort` is the request-side default (`xhigh`/`high`/`low`/`off` per request).

`UD-Q6_K_XL` is the same config with `qwen4-35b-a3b-ud-q6_k_xl` in the pack/native/model_name paths and its own `trunk40`; the long-context rows below are its measured numbers.

### UD-Q6_K_XL - Speedy 0.7.2, 524288

Same pack and weights as the Strata Q6 config, served by the Speedy 0.7.2 engine (one `strata` binary for every model family) through Speedy's `serve/server.py`:

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<pack>/qwen4-35b-a3b-ud-q6_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf_file",
               "--expert-profile", "<data>/models/qwen4-35b-a3b/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "auto:8192", "--vram-reserve-mib", "512",
               "--kv", "int8", "--spec", "2",
               "--max-context", "524288", "--kv-resident", "16384", "--vision",
               "--mtp", "<mtp>/qwen4-1207-ft",
               "--mtp-draft-vocab", "<mtp>/qwen4-1207-ft/draft-vocab-q4-tok-latin.bin"],
      "cwd": "<engine>",
      "tokenizer": "<pack>/qwen4-35b-a3b-ud-q6_k_xl/tokenizer",
      "model_name": "qwen4-35b-a3b-ud-q6_k_xl",
      "arch": "qwen4exp_q4_lite",
      "effort": "high",
      "thinking": "on",
      "drafting": "mtp",
      "vision": {"exe": "<engine>/strata-vision-qwen4",
                 "mmproj": "<models>/mmproj-Qwen4-35B-A3B-BF16.gguf",
                 "model": "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-00001-of-00002.gguf",
                 "gpu": false, "max_tokens": 4096, "min_tokens": 1024, "threads": 8},
      "answer_room": false,
      "sampling": {"temperature": 1.0, "top_p": 0.95, "top_k": 20,
                   "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0},
      "env": {"CUDA_DEVICE_ORDER": "PCI_BUS_ID", "STRATA_NO_ARENA_THP": "1",
              "STRATA_PF_FUSED": "1", "STRATA_PF_FUSED_KQD": "1"}
    }

Entry env: `STRATA_KEEP_EMPTY_TURNS=1`, `STRATA_UPDATE_CHECK=0`. `drafting` must be `mtp` — the serve layer strips `--mtp` when it reads `"drafting": "off"`, which is what a copied Strata config says. The MTP head (`qwen4-1207-ft`, drafter v1.1) is a HF download (`DevDock-AI/Qwen4-35B-A3B-Speedy-MTP`, rev `e4644e45`): `dense.bin`, `experts.bin`, `draft-vocab-q4-tok-latin.bin`, `dense.txt`, `experts.txt`.

Rows above are pass 1 (`cache_n 0`) with prompt caching left on, the same basis as the Strata rows. With `--prompt-cache 0` the serve layer reports prefill at half the engine's own rate (a 10K request logs 2260 t/s in the engine and 1127 t/s in `timings`), so do not mix cache-off rows into this table. Decode tracks draft acceptance and moves ~±10 % between sessions.

## Notes

- The UD-Q4_K_XL trunk needs 22 GiB resident; this card has 12 GB, so the served mode streams it from host RAM. That is the intended config here, not a degraded one.
- Qwen4 native context is 1,048,576; this deploy serves 524288. Only 16384 KV tokens are resident on the card, the rest streams.
- The Q8_0 table is resident in host RAM, not on the card: 20.3 GiB locked, loaded in ~1-2 s at start. VRAM is unchanged at ~11.3 GiB.

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 524288 | Strata | MTP | ~60K | 2114 | **84.8** | 11355 MiB |
| UD-Q4_K_XL | 524288 | Strata | MTP | ~120K | 1961 | **83.9** | 11355 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~60K | 1948 | **73.4** | 11361 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~120K | 1836 | **71.0** | 11361 MiB |
| UD-Q6_K_XL | 524288 | Speedy 0.7.2 | MTP v1.1 | ~60K | 2267 | **85.1** | ~11.5 GiB |
| UD-Q6_K_XL | 524288 | Speedy 0.7.2 | MTP v1.1 | ~120K | 2158 | **80.4** | ~11.5 GiB |
