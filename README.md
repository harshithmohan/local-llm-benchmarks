# local-llm-benchmarks

Benchmark reports for running local LLMs on two consumer GPUs, using three builds of [llama.cpp](https://github.com/ggml-org/llama.cpp): upstream llama.cpp, [ik-llama.cpp](https://github.com/ikawrakow/ik_llama.cpp), and the [moe-cache fork](https://github.com/GenerelSchwerz/llama.cpp) (branch `moe-cache`). Rig 2 also runs Qwen3.8-27B, Swift-1.5-Qwen3.8-27B and Qwen4-35B-A3B on a [HyperQwen](https://github.com/syv-ai/HyperQwen) container stack and Qwen4-35B-A3B on [Strata](https://github.com/Niko1221/Strata); Rig 1 runs Qwen3.8-Flash-Next and Qwen4-35B-A3B on Strata, and Qwen4-35B-A3B on [Basalt](https://github.com/dunkman/Basalt-Ampere).

## Rigs

- **Rig 1:** RTX 3060 12GB + i7-12700, 128 GB RAM; gpu-unlock [loaded at boot](https://github.com/Zagitta/gpu-unlock) since 2026-11-06 - hardware and build info in [rig1-3060.md](rig1-3060.md)
- **Rig 2:** RTX 3090 24GB + Ryzen 7 5700X, 32 GB RAM; GA102 FP/BF16 issue rate unlocked at boot with [gpu-unlock](https://github.com/Zagitta/gpu-unlock) - hardware and build info in [rig2-3090.md](rig2-3090.md)

Rig 1 was first benchmarked 2026-09-10; the engines used on each rig are listed below. Measurement methodology: [methodology.md](methodology.md). Timing rows add `temperature: 0` only; quality suites keep their recommended/config sampling.

## Inference engines

- **llama.cpp** - [upstream](https://github.com/ggml-org/llama.cpp), its performance fork [ik-llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) and the [moe-cache fork](https://github.com/GenerelSchwerz/llama.cpp) (branch `moe-cache`). Both rigs.
- **HyperQwen** - the [syv-ai/HyperQwen](https://github.com/syv-ai/HyperQwen) vLLM container stack, for the Qwen3.8-27B W4A16, Swift-1.5-INT4 and Qwen4-35B-A3B HyperQwen quants. Rig 2.
- **Strata** - [Niko1221/Strata](https://github.com/Niko1221/Strata), for Qwen3.8-Flash-Next and Qwen4-35B-A3B. Both rigs. Not a `llama-server` build: its rows go through Strata's own `/v1/chat/completions` route with a chat template applied, so they are not directly comparable with the llama.cpp rows.
- **Basalt** - [dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere), a `.basalt` pack engine for Qwen4-35B-A3B. Rig 1.
- **glimmer-turbo** - [NevermindNilas/glimmer-turbo](https://github.com/NevermindNilas/glimmer-turbo), a llama.cpp fork for Muse Glimmer 1.5 with DFlash2 drafting. Rig 2.

Timings are read from the `llama-server` response `timings` (or its request log), from the same `timings` fields on Strata and Basalt, and from HyperQwen's Prometheus metrics on HyperQwen. `llama-bench` is not used.

## Contents

- [methodology.md](methodology.md) - measurement methods, concurrency and cache reuse, memory measurement, VRAM headroom, caveats
- [test-prompts.md](test-prompts.md) - the prompt texts used for timing runs (a ~10k opencode session-context prompt; ~60K and ~120K long-context refactor prompts)
- [rig1-3060.md](rig1-3060.md) - Rig 1 hardware and engines
- [rig2-3090.md](rig2-3090.md) - Rig 2 hardware and engines
- [models/rig1-3060/](models/rig1-3060/) - Rig 1 model pages (recommended configs and rows)
- [models/rig2-3090/](models/rig2-3090/) - Rig 2 model pages (recommended configs and rows)
- [benchmarks/shoko-logs/](benchmarks/shoko-logs/) - agentic coding benchmark (reproduce the Shoko-WebUI logs-page rewrite — server-side search + infinite-scroll pagination, DSL pass-through, reconnect recovery, cancellation/failure handling — and log download, against a backend API the model must discover itself in a sibling ShokoServer checkout)
- [benchmarks/crucible/](benchmarks/crucible/) - capability benchmark (Crucible LLM: long-context retrieval, reasoning, structured output)

Each model page carries its current measured rows.

## Rig 1 results

Headline tables list only usable configs (full context, no rejected/OOM setups); all current tested quants are on the model pages ([Contents](#contents) above). YaRN-extended rows raise context past the native window; each row names its engine.

| Model | Quant | Engine | ctx | Prefill t/s | Decode t/s |
| --- | --- | --- | --- | --- | --- |
| Qwen3.8-Flash-Next | UD-IQ4_XS + MTP | Strata | 262144 | 1329 | **55.1** |
| Qwen4-35B-A3B | UD-Q6_K_XL + MTP, Q8_0 PLE | Strata | 524288 | 2131 | **75.8** |
| Qwen4-35B-A3B | UD-Q6_K_XL + DFlash2 | Basalt | 524288 | 3260 | **86.3** |
| Gemma4-26B-A4B | Q4_K_M | moe-cache fork | 32768 | 1268 | **78.6** |

All rows here are measured on the 10k opencode session prompt ([test-prompts.md](test-prompts.md)) across the rows as measured. The Gemma4 row is a chat-tuned config - not useful for coding on Rig 1. The UD-IQ4_XS row uses the tuned coding MTP drafter (`rt-tuned`, English draft vocabulary).

## Rig 2 results

Headline tables list only usable configs (full context, no rejected/OOM setups); all current tested quants are on the model pages ([Contents](#contents) above). YaRN-extended rows raise context past the native window. llama.cpp rows use q8_0 KV under the 22 GB cap; HyperQwen rows pin their KV pool by bytes to stay under the cap. HyperQwen rows also run MTP spec decode, so decode moves with the run's draft acceptance  - sub-15% decode differences between two HyperQwen rows are not significant; each row names its engine.

| Model | Quant | Engine | ctx | Prefill t/s | Decode t/s |
| --- | --- | --- | --- | --- | --- |
| Qwen3.8-27B | W4A16-AutoRound-fast | HyperQwen | 167936 | 2704 | **148.7** |
| Qwen3.8-27B | W4A16-AutoRound-fast | HyperQwen | 262144 | 2640 | **101.0** |
| Swift-1.5-Qwen3.8-27B | Swift-1.5-INT4-fast | HyperQwen | 167936 | 2775 | **142.8** |
| Swift-1.5-Qwen3.8-27B | Swift-1.5-INT4-fast | HyperQwen | 262144 | 2461 | **108.3** |
| Qwen4-35B-A3B | UD-Q6_K_XL + MTP, Q8_0 PLE | Strata | 524288 | 5109 | **198.8** |
| Qwen4-35B-A3B | Qwen4-35B-A3B-HyperQwen | HyperQwen | 262144 | 6163 | **314.7** |
| Muse-Glimmer-1.5 | Q4_K + DFlash2 | glimmer-turbo | 524288 | 1986 | **149.0** |

All rows here are measured on the 10k opencode session prompt ([test-prompts.md](test-prompts.md)) across the rows as measured. The Strata Qwen4 row runs under the same 22 GB ± 250 MB cap as the rest (`--vram-reserve-mib 2176`; 21,920 MiB peak). The HyperQwen Qwen4 row runs under the same cap with `KVM=650000000`, fp8 KV and the vision tower offloaded to host RAM (22,270 MiB peak).

## Coding benchmark (shoko-logs)

A separate, agentic benchmark under [benchmarks/shoko-logs/](benchmarks/shoko-logs/): from a clean Shoko-WebUI base commit, a model must reproduce the upstream logs-page rewrite (server-side search + infinite-scroll pagination, DSL pass-through, reconnect recovery, cancellation/failure handling) and log download against a backend API it must discover itself in a sibling ShokoServer checkout. It carries two **independent 0–100 scores per stage, never summed**: **Score A** is ticket conformance (only what `prompt.md` explicitly requests, runtime-checked by a Playwright harness for `[R]` lines) and **Score B** is robustness/reference fidelity (the behaviours the ticket deliberately leaves unstated, scored against the reference implementation). The build gates (`pnpm tscheck` / `pnpm lint` / `pnpm build`) are a precondition, not points — a red build carries no Score-A number. Method: one trajectory per model per parameter set — a clean-base implementation run plus up to two reviewer-driven repair rounds in the same session — reported as `converged: stage 0|1|2` or `not converged`, with no repeats and no median.

- Protocol, rubric, and prompts: [benchmarks/shoko-logs/README.md](benchmarks/shoko-logs/README.md)
- Results: [benchmarks/shoko-logs/scorecard.md](benchmarks/shoko-logs/scorecard.md)

## Crucible (capability)

A separate, suite-level benchmark under [benchmarks/crucible/](benchmarks/crucible/): [Crucible LLM](https://github.com/MadGoatHaz/crucible-llm) points at any OpenAI-compatible `/v1` endpoint and runs a set of capability engines — needle-in-a-haystack retrieval, deterministic reasoning, and structured output. Its numbers are **not comparable** to the timing rows above: it always applies a chat template and sends its own sampling params, so it has its own, independent methodology (see the suite README for the full deviation list).

- Protocol and engines: [benchmarks/crucible/README.md](benchmarks/crucible/README.md)
- Results: [benchmarks/crucible/scorecard.md](benchmarks/crucible/scorecard.md)

## References

External repositories referenced on these pages.

- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) - upstream (`stock`)
- [GenerelSchwerz/llama.cpp](https://github.com/GenerelSchwerz/llama.cpp) - moe-cache fork (dynamic CUDA expert cache), branch `moe-cache`
- [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) - ik-llama.cpp performance fork
- [Niko1221/Strata](https://github.com/Niko1221/Strata) - pack-based Qwen3.8-Flash-Next / Qwen4 engine with its own API server (Rig 1, Rig 2)
- [dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere) - single-file `.basalt` pack engine with DFlash2 drafting (Rig 1)
- [NevermindNilas/glimmer-turbo](https://github.com/NevermindNilas/glimmer-turbo) - llama.cpp fork for Muse Glimmer 1.5 with DFlash2 drafting (Rig 2)
- [syv-ai/HyperQwen](https://github.com/syv-ai/HyperQwen) - HyperQwen vLLM container stack (Rig 2 Qwen3.8-27B W4A16, Swift-1.5-INT4 and Qwen4-35B-A3B)
- [da3dsoul/Qwen3.8-vLLM-KVarN-MTP-Arc-Experiments](https://github.com/da3dsoul/Qwen3.8-vLLM-KVarN-MTP-Arc-Experiments) - source of the long-context refactor prompt
- [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock) - GA102/GA103/GA104/GA106 FP/BF16 issue-rate unlock, used on both rigs
