# Qwen3.8-Flash-Next (Rig 1) - recommended configs

Updated: 2026-12-26 · [methodology](../../methodology.md)

Strata with the tuned MTP drafter is the recommended build for the served UD-IQ4_XS.

`Qwen3.8-Flash-Next` (`qwen4exp`, native ctx 262144). The served `UD-IQ4_XS` quant is the 4-shard `main` build; the tuned MTP head is the `rt-tuned` drafter.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-IQ4_XS | 262144 | Strata | MTP | 1342 | **52.6** | 11078 MiB | `--kv int8`, tuned `rt-tuned` drafter, CPU vision encoder |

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

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-IQ4_XS | 262144 | Strata | MTP | ~60K | 1295 | **53.6** | 11078 MiB |
| UD-IQ4_XS | 262144 | Strata | MTP | ~120K | 1235 | **54.1** | 11078 MiB |
