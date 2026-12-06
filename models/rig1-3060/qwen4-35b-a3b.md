# Qwen4-35B-A3B (Rig 1) - recommended configs

Updated: 2026-12-06 · [methodology](../../methodology.md)

`UD-Q4_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP built from the Qwen4 MTP checkpoint at install). Model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q4_K_XL`, 2 shards). The PLE table is served from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B, locked in host RAM at 20.3 GiB); a table-only GGUF needs no other change - the row format is read from the file.

`Qwen4-35B-A3B` (35B total = 3B active compute + 20B n-gram embedding (PLE) + 2B MTP; 40 layers = 10 x (3 x (Gated DeltaNet -> MoE) -> 1 x (Qwen Sparse Attention -> MoE)), 256 experts, 8 routed + 1 shared per token). Strata serves this architecture from a separate `q4_lite` shape engine (`strata-q4-lite` 0.1.74), not the Flash-Next engine build. Thinking effort `high` (default; `xhigh`/`high`/`low`/`off` supported), card thinking sampling in the config.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 262144 | Strata | MTP | 1788 | **93.3** | 11298 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, CPU vision encoder |

## Configs

### UD-Q4_K_XL - Strata `q4_lite` shape engine, 262144

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<pack>/qwen4-35b-a3b-ud-q4_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q4_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf",
               "--expert-profile", "<data>/models/qwen4-35b-a3b/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "512",
               "--kv", "int8", "--spec", "2",
               "--max-context", "262144", "--kv-resident", "16384", "--vision"],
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

Build the pack from the shard-1 trunk split (`qwen4_split_gguf.py` -> `iq_pack.py --compat-bf16`, run with the bundled interpreter); the PLE table is the table-only Q8_0 engram GGUF, served as `--ple-gguf` beside the trunk; MTP comes from the Qwen4 MTP checkpoint.

## Notes

- The UD-Q4_K_XL trunk needs 22 GiB resident; this card has 12 GB, so the trunk streams from RAM in the served mode - measured expert-cache hit was 86-91% during decode, and KV resident pages hit 86-90% at ~120K. That is the intended config here, not a degraded one.
- Timing rows use a derived config with `--prompt-cache 0`: Strata caches prompts by default, and through the served entry the second pass reports `cache_n` with a near-zero prompt count. The served config keeps caching on.
- Qwen4 native context is 1,048,576; this deploy serves 262144. Only 16384 KV tokens are resident on the card, the rest streams.
- Vision is on: the `vision` block points at the shape tree's `strata-vision` and `mmproj-Qwen4-35B-A3B-BF16.gguf` (902,822,144 B), encoder on the CPU (`gpu: false`, 8 threads, 4096-token cap / 1024-token floor). The tower loads on the first image in under a second (`own tower (qwen3vl_merger, 27 layers, width 1152)`); a 520x200 PNG becomes ~1000 prompt tokens. OCR checked on a two-line test image.

- The Q8_0 table is resident in host RAM, not on the card (the residency policy picks `--ple-io ram`): 20.3 GiB locked, loaded in ~1-2 s at start. VRAM is unchanged at ~11.3 GiB.

## Long-context refactor benchmark

Real-task timing test of a long-context code-refactor task ([test-prompts.md](../../test-prompts.md)): a fixed refactor instruction wraps a deterministically generated Python file of near-identical legacy templates - 79 repeats for the ~60K prompt, 157 for the ~120K one. Same request shape and two-pass rule as the recommended configs ([methodology.md](../../methodology.md) §Measurement methods), against the derived config carrying `--prompt-cache 0`; the rows below add `temperature: 0` only; cold load per prompt, two passes with the second recorded.

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q4_K_XL | 262144 | Strata | MTP | ~60K | 1672 | **89.7** | 11298 MiB |
| UD-Q4_K_XL | 262144 | Strata | MTP | ~120K | 1589 | **89.4** | 11298 MiB |
