# Speedy

Measured, tuned fork of [Strata](strata.md) by [DevDock-AI/Speedy](https://github.com/DevDock-AI/Speedy), MIT. Installed: Speedy **0.7.1**, engine build **0.1.53**, tag commit `9e4ed16`, base upstream Strata **0.2.28**; prebuilt sm_86 CUDA release. The release tarball contains the engine binary (plus an optional Inkling engine not used here) only; the OpenAI/Anthropic API layer comes from the source tree's `serve/` and `strata_control/` Python packages and runs on the Strata terminal's bundled CPython. Same pack format, tokenizer and API surface as Strata; it uses a pack per quant, the model's MTP head and the `strata-vision` reader.

## What changes against Strata

- **sm_86 prompt switches and PLE residency (base upstream Strata 0.2.28).** The sm_86 table carries 12 switches: `ADAPT_NOWAIT ADAPT_LAG CPU_IQ_ALL_EXACT1 SIDE_MIXER GR_UP75 GU_SWIGLU QSA_ROWS B6_MMVQ_ROWS PLE_COMPACT PLE_COPY_STREAM PF_FUSED_KQ HC_UPMIX` (`STRATA_SM86_PERF=0` turns them off). The last four are bitwise prompt-path items (upstream states prompts +2.2–2.6 % for the four together). The per-layer embedding table takes the `--ple-io ram` residency policy and locks in RAM before serving (26.8 GiB on this rig, 1.2 s), so the serve process holds that much host RAM while the GPU slot count stays ~2017; the startup log prints `--ple-io ram chosen by the residency policy`. The mid-coverage adaptive rule (#4870) exists, but the pinned `--adapt-swaps 80` overrides only the swap count. `free VRAM with everything loaded` is ~548 MiB on the bench shape (544 MiB on the served entry). Carried from 0.2.28: cuBLAS warm, QSA norm+rotary fusion, watchdog-limits fix, `--mtp-q4` IQ4_XS head buffer fix, default-on `STRATA_THINK_FENCE` / `STRATA_TOOL_UNION_TYPES` / `STRATA_ENGINE_DIED_RETRY`, tool-call-after-`</think>` recovery. Not used here: Qwen4/Inkling/Windows/LoRA items, `STRATA_DENSE_I8`, the opt-in PCIe knobs.

- **Production defaults.** The engine applies 12 built-in production defaults at startup; `STRATA_UPSTREAM_DEFAULTS=1` turns them off. Do not set that switch on a served entry.
- **MTP.** The 1x preset recommends MTP on this 12 GB card; the UD-IQ4_XS entry uses the tuned coding head (`--mtp <mtp>/rt-tuned`). DFlash2 is compiled in but is not the recommended drafter here.
- **Runtime flags.** `--kv-resident`, `--conversation-cache-mib`, `--adapt-async`, `--adapt-swaps` and `--pool-affinity` are Speedy-specific; the preset's `env` block carries the rest. Put `STRATA_KEEP_EMPTY_TURNS=1` in the llama-swap entry `env:`, not the config JSON; `serve/frontend.py` reads it from the server process before the engine is spawned.
- **Vision.** The engine accepts `--vision`, but the release does not ship the separate `strata-vision` reader. Place a CLI/protocol-compatible reader at the engine-folder root (not `build/`) and add the `vision` block.
- **API.** Same as Strata: no raw `/v1/completions`; benchmark through `/v1/chat/completions` with the chat template applied.

## Installed behavior

- **Reasoning effort.** The served config defaults to `reasoning_effort:"high"` (the Qwen template's **xhigh** level) with `reasoning_budget_tokens:0` (no cap). The serve layer has a server-side effort floor, default `low`: a config-level `reasoning_effort:"none"` is raised to `low` for tool-bearing requests. The production config pins `"reasoning_effort_floor": "off"`; an explicit client `none`/`enable_thinking:false` is respected. `serve/test_effort_floor.py` covers the client-off case.
- **Tool-name constraining** is on by default and lets the model write the name, masking only when no declared name can follow; the startup INFO line reports `tool_name_constraint=%d` (`tnc_format = o.batch>0 ? 0 : 2`). The loop breaker and the "says X does Y" intent guard are on by default.
- **Suffix n-gram 8** (`STRATA_SUFFIX_NGRAM8`) is on by default: a second 2^19-slot table, +16 MiB host RAM. `STRATA_SUFFIX_NGRAM8=0` disables it.
- **Tuned MTP drafter.** The UD-IQ4_XS config uses the coding-tuned `dense.bin` in `mtp/rt-tuned` with the English draft vocabulary. `STRATA_MTP_DRAFTER=stock` pins the stock head.
- **Serve behavior.** Config `env` keys reach the serve layer (each production config carries 15 `STRATA_*` keys). `tool_choice:"none"` keeps tool definitions in the prompt by default for prompt-cache reuse (`STRATA_TOOL_CHOICE_NONE_KEEP_TOOLS=0` reverts), and the startup log says so; a tool call followed by stray closers is still read; a malformed call never vanishes. The opt-ins `STRATA_TOOLCALL_LOST_RETRY`, `STRATA_REUSE_SENT_THINKING` and `STRATA_TOOLS_WRAPPED` are off. Only the Qwen3.8-Flash-Next engine is deployed; the release's optional Inkling and Qwen4 engines are not used.

## Serving checks

- Cold-load and `/v1/chat/completions` work on the served entry; `--prompt-cache 0` benchmark runs use `cache_n` 0, `predicted_n` 512 and record the second pass.
- The 200K UD run reaches 200636 prompt tokens.
- Serve suite: 1993 tests, 57 skipped, one known non-product error (`test_git_update_and_rollback`, `serve/test_update_check.py:237`; the container has no `git`). llama-swap E2E: cold load 1m25s, smoke `SPEEDY-OK`, forced tool call (`get_weather` Reykjavik), prompt-cache hit (`cache_n` 10549 on the second 10K request), and a real image answered `Red` (reasoning spent the first 48-token cap, so the image check needs ~200 `max_tokens`).

## Measurement

Rows are on the [Qwen3.8-Flash-Next](../models/rig1-3060/qwen38-flash-next.md) model page, measured under the Strata protocol with a derived `--prompt-cache 0` config: two passes, second recorded, `cache_n` 0 and `predicted_n` 512. New speed rows add `temperature: 0` only; reasoning effort and the rest of sampling stay at the served/config value. Bench rows use the served `reasoning_effort` (`high`/xhigh), not a `none` override.

Configs: [Qwen3.8-Flash-Next + Speedy](../models/rig1-3060/qwen38-flash-next.md).
