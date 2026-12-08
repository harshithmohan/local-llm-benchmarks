# Qwen4-35B-A3B (Rig 2) - recommended configs

Updated: 2026-12-08 · [methodology](../../methodology.md)

`UD-Q4_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP). Model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q4_K_XL`, 2 shards). The PLE table is served from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B), read straight from the file on this host.

`Qwen4-35B-A3B` (35B total = 3B active compute + 20B n-gram embedding (PLE) + 2B MTP; 40 layers = 10 x (3 x (Gated DeltaNet -> MoE) -> 1 x (Qwen Sparse Attention -> MoE)), 256 experts, 8 routed + 1 shared per token). Strata serves this architecture from the separate `q4_lite` shape engine (`strata-q4-lite` 0.1.77 on app 0.2.29), not the Flash-Next engine build. Thinking effort `high` (default; `xhigh`/`high`/`low`/`off` supported), card thinking sampling in the config.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 524288 | Strata | MTP | 5187 | **203.8** | 21810 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, `--vram-reserve-mib 2176`, CPU vision encoder |
| UD-Q6_K_XL | 524288 | Strata | MTP | 4969 | **214.1** | 21856 MiB | same profile as UD-Q4_K_XL |

## Configs

### UD-Q4_K_XL - Strata `q4_lite` shape engine, 524288

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<data>/packs/qwen4-35b-a3b-ud-q4_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf",
               "--ple-io", "direct",
               "--expert-profile", "<data>/models/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "2176",
               "--kv", "int8", "--spec", "2",
               "--max-context", "524288", "--kv-resident", "16384", "--vision"],
      "cwd": "<engine>",
      "lib_dirs": ["<engine>"],
      "tokenizer": "<data>/packs/qwen4-35b-a3b-ud-q4_k_xl/tokenizer",
      "model_name": "qwen4-35b-a3b-ud-q4_k_xl",
      "arch": "qwen4exp_q4_lite",
      "effort": "high",
      "thinking": "on",
      "drafting": "off",
      "qwen4_mtp": "<data>/mtp/rt-qwen4",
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

`<engine>` is the `q4_lite` shape-engine directory from the installed Strata package, `<data>` is the Strata data root (the folder holding `packs/` and `mtp/`), and `<models>` is the llama-swap models folder. `qwen4_mtp` / `qwen4_mtp_mode` / `qwen4_mtp_spec` point at the MTP runtime; `drafting` stays `off` because the sidecar is configured by these keys.

Shard 1 (`-00001-of-00002.gguf`) is used only by the vision block and is not substituted for the text native.

`UD-Q6_K_XL` is the same profile with `qwen4-35b-a3b-ud-q6_k_xl` in the pack/native/model_name paths and its own trunk40.

## Notes

- Native context is 1,048,576, but 524288 is past the trained 262144 window (the engine warns); 16384 KV tokens stay resident and the rest stream.
- `--vram-reserve-mib 2176` sizes the auto expert cache to stay under the rig's 22 GB ± 250 MB cap: 21,810 MiB (Q4) and 21,856 MiB (Q6) during decode, 672–718 MiB under a flat 22 GiB.
- Vision needs shard 1 kept for the `vision` block.
- The PLE table is read straight from the file (`--ple-io direct`): the 19.9 GiB expert store fills this 31 GB host's RAM, so a RAM lock is not an option and the table stays on storage. Decode is unaffected because only a few rows are read per token.

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 524288 | Strata | MTP | ~60K | 5031 | **227.1** | 21810 MiB |
| UD-Q4_K_XL | 524288 | Strata | MTP | ~120K | 4692 | **186.9** | 21810 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~60K | 4809 | **181.7** | 21856 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~120K | 4469 | **165** | 21856 MiB |
