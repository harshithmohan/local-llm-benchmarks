# Qwen4-35B-A3B (Rig 2) - recommended configs

Updated: 2026-12-06 · [methodology](../../methodology.md)

`UD-Q4_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP built from the Qwen4 MTP checkpoint at install). Model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q4_K_XL`, 2 shards). The PLE table is served from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B), read straight from the file on this host.

`Qwen4-35B-A3B` (35B total = 3B active compute + 20B n-gram embedding (PLE) + 2B MTP; 40 layers = 10 x (3 x (Gated DeltaNet -> MoE) -> 1 x (Qwen Sparse Attention -> MoE)), 256 experts, 8 routed + 1 shared per token). Strata serves this architecture from the separate `q4_lite` shape engine (`strata-q4-lite` 0.1.74), not the Flash-Next engine build. Thinking effort `high` (default; `xhigh`/`high`/`low`/`off` supported), card thinking sampling in the config.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 524288 | Strata | MTP | 4144 | **207.6** | 23426 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, CPU vision encoder |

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
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "512",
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

`<engine>` is the `q4_lite` shape-engine directory from the installed Strata package, `<data>` is the Strata data root (the folder holding `packs/` and `mtp/`), and `<models>` is the llama-swap models folder. `qwen4_mtp` / `qwen4_mtp_mode` / `qwen4_mtp_spec` are the Qwen4 sidecar keys the serve layer turns into `--mtp` + `--spec`; `drafting` stays `off` because the MTP path is driven by them.

The pack is built from the shard-1 trunk split (`trunk40.gguf`); the PLE table is the table-only Q8_0 engram GGUF; MTP comes from the Qwen4 MTP checkpoint. Shard 1 (`-00001-of-00002.gguf`) is used only by the vision block and is not substituted for the text native.

## Notes

- The auto expert cache holds 8951 experts / 17.41 GiB and measured 98.7-99.8% hit over the 10k/60k/120k passes.
- Native context is 1,048,576; this deploy serves 524288 with 16384 KV tokens resident, the rest streamed.
- Vision is on: the `vision` block points at the shape tree's `strata-vision` and `mmproj-Qwen4-35B-A3B-BF16.gguf`, encoder on the CPU (`gpu: false`, 8 threads, 4096-token cap / 1024-token floor). The text native is `trunk40.gguf`; shard 1 is retained for the vision block.

- The PLE table is read straight from the file (`--ple-io direct`): the 19.9 GiB expert store fills this 31 GB host's RAM, so a RAM lock is not an option and the table stays on storage. The load logs a probe (`PLE direct read probe: 64-84k rows/s (fine)`); decode is unaffected because only a few rows are read per token.

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 524288 | Strata | MTP | ~60K | 4198 | **209.0** | 23426 MiB |
| UD-Q4_K_XL | 524288 | Strata | MTP | ~120K | 3889 | **195.2** | 23426 MiB |
