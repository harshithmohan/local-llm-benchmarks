# Qwen4-35B-A3B (Rig 1) - recommended configs

Updated: 2026-12-18 · [methodology](../../methodology.md)

`UD-Q6_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP). Model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q6_K_XL`, 2 shards). The PLE table is served from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B, locked in host RAM at 20.3 GiB); a table-only GGUF needs no other change - the row format is read from the file.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q6_K_XL | 524288 | Strata | MTP | 2131 | **75.8** | 11294 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, CPU vision encoder |
| UD-Q6_K_XL | 524288 | Basalt | DFlash2 | 3260 | **86.3** | 11360 MiB | single `.basalt` pack, `kv int8`, `kv-resident 20480`, CPU vision encoder |

## Configs

### UD-Q6_K_XL - Strata `q4_lite` shape engine, 524288

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<pack>/qwen4-35b-a3b-ud-q6_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf_file",
               "--expert-profile", "<data>/models/qwen4-35b-a3b/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "512",
               "--kv", "int8", "--spec", "2",
               "--max-context", "524288", "--kv-resident", "16384", "--vision"],
      "cwd": "<engine>",
      "tokenizer": "<pack>/qwen4-35b-a3b-ud-q6_k_xl/tokenizer",
      "model_name": "qwen4-35b-a3b-ud-q6_k_xl",
      "arch": "qwen4exp_q4_lite",
      "effort": "high",
      "thinking": "on",
      "drafting": "off",
      "qwen4_mtp": "<mtp>/rt-qwen4",
      "qwen4_mtp_mode": "on",
      "qwen4_mtp_spec": 3,
      "vision": {"exe": "<engine>/strata-vision",
                 "mmproj": "<models>/mmproj-Qwen4-35B-A3B-BF16.gguf",
                 "model": "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-00001-of-00002.gguf",
                 "gpu": false, "max_tokens": 4096, "min_tokens": 1024, "threads": 8},
      "answer_room": false,
      "sampling": {"temperature": 1.0, "top_p": 0.95, "top_k": 20,
                   "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0},
      "env": {"CUDA_DEVICE_ORDER": "PCI_BUS_ID", "STRATA_NO_ARENA_THP": "1"}
    }

Entry env: `STRATA_KEEP_EMPTY_TURNS=1`. `<engine>` is the shape engine's `current` dir (`components/shapes/q4_lite/engine/current`), `<mtp>`, `<pack>` and `<models>` as in the other Strata pages, and `<data>` is the engine's data folder (the one holding `packs/` and `mtp/`; Qwen4's expert profile lives in its `models/<tag>/`). `qwen4_mtp` / `qwen4_mtp_mode` / `qwen4_mtp_spec` are the Qwen4 sidecar keys the serve layer turns into `--mtp` + `--spec`; `drafting` stays `off` because the MTP path is driven by them. `effort` is the request-side default (`xhigh`/`high`/`low`/`off` per request).

The long-context rows below are measured with this config.

### UD-Q6_K_XL - Basalt, 524288

Single `.basalt` pack served by Basalt's `serve/server.py` with `--engine-bin <engine>/basalt`:

    {
      "version": 2,
      "models": [
        {
          "model": "<models>/Qwen4-35B-A3B-UD-Q6_K_XL.basalt",
          "alias": "qwen4-35b-a3b-ud-q6_k_xl-basalt",
          "kv": "int8",
          "kv-resident": 20480,
          "max-context": 524288,
          "ple-io": "ram",
          "drafter": "dflash2",
          "spec": 8,
          "vram-reserve-mib": 512,
          "reasoning-effort": "high",
          "answer-room": 0,
          "vision": "cpu"
        }
      ],
      "server": {
        "allowed-host": "<host>",
        "totals-file": "none"
      }
    }

Timing rows add `"prompt-cache": 0` to the model entry. The pack carries the PLE table; no separate PLE or vision files are used.

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~60K | 2000 | **77.5** | 11294 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~120K | 1892 | **72.3** | 11294 MiB |
| UD-Q6_K_XL | 524288 | Basalt | DFlash2 | ~60K | 3118 | **69.7** | 11360 MiB |
| UD-Q6_K_XL | 524288 | Basalt | DFlash2 | ~120K | 3009 | **67.3** | 11360 MiB |
