# Qwen3.8-Flash-Next (Rig 1) - recommended configs

Updated: 2026-12-05 · [methodology](../../methodology.md)

Strata 0.2.27 (engine 0.1.73) with a tuned MTP drafter is the recommended build for the served UD-IQ4_XS; Speedy 0.6.7 with the same tuned MTP drafter serves the same 4-bit UD-IQ4_XS weights, measured as a slower alternative.

`Qwen3.8-Flash-Next` (`qwen4exp`, native ctx 262144, 512 experts, 177B total = 125B compute + 51B n-gram embedding table + 4B MTP; 48 layers = 12 x (3 x Gated DeltaNet -> MoE + 1 x Qwen Sparse Attention -> MoE), 10 routed + 1 shared expert per token). The served `UD-IQ4_XS` quant is the 4-shard `main` build; the tuned MTP head is the `rt-tuned` drafter.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-IQ4_XS | 262144 | Strata | MTP | 1328 | **59.2** | 11088 MiB | `--kv int8`, tuned `rt-tuned` drafter, CPU vision encoder; serve adds `--kv-resident 20480` |
| UD-IQ4_XS | 262144 | Speedy | MTP | 1024 | **49.2** | 11337 MiB | `--kv int8`, tuned `rt-tuned` drafter, CPU vision encoder |

## Configs

### UD-IQ4_XS - Strata pack engine, 262144

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<pack>/unsloth-ud-iq4_xs",
               "--native", "<models>/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf",
               "--expert-profile", "<engine>/data/expert-profile.bin", "--expert-cache", "auto",
               "--prefill", "6144", "--spec", "4", "--spec-min-p", "0.5",
               "--mtp", "<mtp>/rt-tuned",
               "--mtp-draft-vocab", "<engine>/data/draft_vocab_en.bin",
               "--max-context", "262144", "--kv", "int8",
               "--prompt-cache-every", "5632", "--vision"],
      "cwd": "<engine>",
      "tokenizer": "<pack>/unsloth-ud-iq4_xs/tokenizer",
      "model_name": "qwen3.8-flash-next-ud-iq4_xs",
      "drafting": "mtp",
      "answer_room": false,
      "vision": {"exe": "<engine>/strata-vision",
                 "mmproj": "<models>/mmproj-Qwen3.8-Flash-Next-BF16.gguf",
                 "model": "<models>/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf",
                 "gpu": false, "max_tokens": 4096, "min_tokens": 1024, "threads": 8},
      "sampling": {"temperature": 1.0, "top_p": 0.95, "top_k": 20,
                   "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0}
    }

Entry env: `STRATA_KEEP_EMPTY_TURNS=1`. Config JSON `env`: `STRATA_PREFILL_LEND_PCT=95`, `STRATA_EXPDEC=1`, `STRATA_QSA_SPLIT_ATTN=1`, `STRATA_ROUTE_PRIOR=1.5`, `STRATA_PF_SMALL=0`.

### UD-IQ4_XS - Speedy pack engine, 262144

    {
      "exe": "<speedy>/build/strata",
      "args": ["--pack", "<pack>/unsloth-ud-iq4_xs",
               "--native", "<models>/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf",
               "--expert-profile", "<speedy>/data/expert-profile.bin", "--expert-cache", "auto",
               "--prefill", "auto", "--spec", "4", "--spec-min-p", "0.5",
               "--mtp", "<mtp>/rt-tuned",
               "--max-context", "262144", "--kv", "int8",
               "--kv-resident", "20480", "--vram-reserve-mib", "700",
               "--conversation-cache-mib", "8192", "--adapt-async", "1",
               "--adapt-swaps", "80", "--pool-affinity", "measure",
               "--resident-budget-gib", "80", "--vision"],
      "cwd": "<speedy>",
      "tokenizer": "<pack>/unsloth-ud-iq4_xs/tokenizer",
      "model_name": "qwen3.8-flash-next-ud-iq4_xs",
      "drafting": "mtp",
      "answer_room": false,
      "fit_max_tokens": true,
      "repeat_stop_tokens": 0,
      "reasoning_effort": "high",
      "reasoning_effort_floor": "off",
      "reasoning_budget_tokens": 0,
      "reasoning_close_retry": false,
      "vision": {"exe": "<speedy>/strata-vision",
                 "mmproj": "<models>/mmproj-Qwen3.8-Flash-Next-BF16.gguf",
                 "model": "<models>/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf",
                 "gpu": false, "max_tokens": 4096, "min_tokens": 1024, "threads": 8},
      "sampling": {"temperature": 1.0, "top_p": 0.95, "top_k": 20,
                   "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0}
    }

Entry env: `STRATA_KEEP_EMPTY_TURNS=1`. Config JSON `env`: `STRATA_ROUTE_TAIL_SKIP=0`, `STRATA_PREFILL_CPU_SHARE=0`, `STRATA_PIN_BY_NEED=1`, `STRATA_EXPDEC=1`, `STRATA_EXCHANGE_ROTATE=1`, `STRATA_ATTN_DAILY=1`, `STRATA_VERIFY_DEFER_CPU=1`, `STRATA_VERIFY_DEFER_CPU_BELOW=0.1`, `STRATA_PROMPT_ATTN_IMMA=1`, `STRATA_KV_PREFETCH=1`, `STRATA_PF_GROUP_SCRATCH=1`, `STRATA_PF_HC_REGION=1`, `STRATA_HC_Q8=1`, `STRATA_SELECT_TWO_PASS=1`, `STRATA_PREFILL_ROUTED_STREAM=1`.

The UD-IQ4_XS shards are the 4-shard `main` build; build the pack from shard 1 with `tools/iq_pack.py --compat-bf16` (needs llama.cpp's `gguf-py`). The 4-shard pack is 1.4 GB.

## Long-context refactor benchmark

Real-task timing test of a long-context code-refactor task ([test-prompts.md](../../test-prompts.md)): a fixed refactor instruction wraps a deterministically generated Python file of near-identical legacy templates - 79 repeats for the ~60K prompt, 157 for the ~120K one. Same request shape and two-pass rule as the recommended configs ([methodology.md](../../methodology.md) §Measurement methods), against a derived config carrying `--prompt-cache 0`: `/v1/chat/completions` passes; the rows below add `temperature: 0` only; cold load per prompt, two passes with the second recorded.

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-IQ4_XS | 262144 | Strata | MTP | ~60K | 1291 | **53.3** | 11088 MiB |
| UD-IQ4_XS | 262144 | Speedy | MTP | ~60K | 1128 | **47.9** | 11337 MiB |
| UD-IQ4_XS | 262144 | Strata | MTP | ~120K | 1233 | **53.9** | 11088 MiB |
| UD-IQ4_XS | 262144 | Speedy | MTP | ~120K | 1121 | **50.9** | 11337 MiB |
