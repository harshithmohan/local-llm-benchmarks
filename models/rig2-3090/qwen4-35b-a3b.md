# Qwen4-35B-A3B (Rig 2) - recommended configs

Updated: 2026-12-15 · [methodology](../../methodology.md)

`UD-Q6_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP). Model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q6_K_XL`, 2 shards). The PLE table is served from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B), read straight from the file on this host.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q6_K_XL | 524288 | Strata | MTP | 5109 | **198.8** | 21920 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, `--vram-reserve-mib 2176`, CPU vision encoder |

## Configs

### UD-Q6_K_XL - Strata `q4_lite` shape engine, 524288

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<data>/packs/qwen4-35b-a3b-ud-q6_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf",
               "--ple-io", "direct",
               "--expert-profile", "<data>/models/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "2176",
               "--kv", "int8", "--spec", "2",
               "--max-context", "524288", "--kv-resident", "16384",
               "--conversation-cache-mib", "2048", "--vision"],
      "cwd": "<engine>",
      "lib_dirs": ["<engine>"],
      "tokenizer": "<data>/packs/qwen4-35b-a3b-ud-q6_k_xl/tokenizer",
      "model_name": "qwen4-35b-a3b-ud-q6_k_xl",
      "arch": "qwen4exp_q4_lite",
      "effort": "high",
      "thinking": "on",
      "drafting": "off",
      "qwen4_mtp": "<data>/mtp/rt-qwen4",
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

`<engine>` is the `q4_lite` shape-engine directory from the installed Strata package, `<data>` is the Strata data root (the folder holding `packs/` and `mtp/`), and `<models>` is the llama-swap models folder. `qwen4_mtp` / `qwen4_mtp_mode` / `qwen4_mtp_spec` point at the MTP runtime; `drafting` stays `off` because the sidecar is configured by these keys.

Shard 1 (`-00001-of-00002.gguf`) is used only by the vision block and is not substituted for the text native.

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~60K | 4952 | **166.2** | 21920 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~120K | 4658 | **163.0** | 21920 MiB |
