# Methodology (shared across rigs)

Rigs: [rig1-3060.md](rig1-3060.md), [rig2-3090.md](rig2-3090.md). Unless a page says otherwise, results were measured on Rig 1.

## Inference engines

Engines measured here: llama.cpp upstream, its ik-llama.cpp, moe-cache and glimmer-turbo forks, vLLM, Strata, and Basalt. Each has its own flag vocabulary and API surface, so engine labels are per-row and results are not interchangeable across engines.

Strata serves no raw `/v1/completions` route and ignores `cache_prompt` and `ignore_eos`, so it cannot take the request protocol below as written. Its rows are measured through `/v1/chat/completions` - a chat template is always applied - with `--prompt-cache 0` in the engine args, and a pass counts only when `cache_n` is 0 and `predicted_n` reaches the requested window. Basalt rows are measured through `/v1/chat/completions` with a chat template and `"prompt-cache": 0` in the model entry; a pass counts only when `cache_n` is 0 and `predicted_n` reaches the requested window.

## Measurement methods

- Prefill/decode bench (the only method in current use): llama-server, hit with a **raw `/v1/completions`** request (no chat template) using one of three prompts - the ~10k opencode session-context prompt (the default timing prompt), the ~60K long-context refactor prompt, or the ~120K long-context refactor prompt - with `n_predict` 512, under the speed sampling protocol below. The bullets in this section are the **canonical request protocol**; the prompt texts live in [test-prompts.md](test-prompts.md). `llama-bench` is not used.
- **`cache_prompt: false` on every request.** Without it, a resend on the same slot is served from the KV-prefix cache and reports a fake near-zero prefill (only the few uncached tokens get evaluated). With it, every pass does a full prefill.
- **`ignore_eos: true` on every request.** Forces the full `n_predict` decode window, so every pass measures the same number of decode steps and no pass ends early (some engines emit a spurious first-token EOS on the long prompts).
- Timings come from the response `timings` object: `prompt_per_second` (prefill), `predicted_per_second` (decode), plus `cache_n` and the MTP draft `draft_n` / `draft_n_accepted`. The server log's `slot print_timing` lines (`prompt eval time` / `eval time`) carry the same numbers when a log read is needed instead. With MTP spec decode, decode moves with draft acceptance from session to session, so compare decode rows only within a session.
- Run each prompt (see [test-prompts.md](test-prompts.md)) per config and report its prefill/decode. MEASURE ON THE SECOND PASS - the first pass warms the mmap page cache; discard it. Single run; single-run noise is about +-2-4%.
- **Speed rows use `temperature: 0`.** The 10k/60k/120k timing prompts measure throughput, not output quality, so the request adds exactly one sampling field, `temperature: 0`; reasoning effort and every other sampling parameter remain whatever the server/config is set to. Temperature 0 removes sampling noise but changes speculative-decoding acceptance, so it is a measurement control, not a quality setting.
- **Quality rows use the recommended sampling.** ShokoLog, Crucible, serving checks and any output-quality comparison run with the model card's served/recommended sampling, or the suite's own pinned sampling. Crucible's `temperature: 0` is its own deterministic capability setting, not this speed protocol.
- Every cache/ctx config gets a large-prompt stability check before its decode number is recorded (catches the slot-sizing OOM trap).
- ALWAYS capture BOTH prefill and decode in every server test.

## Concurrency and cache reuse

One cache-on run measures both, since caching is the real-world setup. Use the served config with prompt/prefix caching on. Use the `/v1/chat/completions` route with `stream: true`, `max_tokens: 512`, and `temperature: 0` only; leave the rest of sampling at the served/config value. Warm up with a tiny `Reply with OK.` request (`max_tokens: 16`) and discard it. Prompt A is the ~10k opencode session prompt. Prompt B is the same text preceded by a short distinct fixer instruction prefix (~10.5k tokens), so B starts with a different token prefix and is cold even with caching on.

1. Send A and B 50 ms apart, wait for both, and record wall/TTFT and timings for each. Confirm both are cold from the cache counters (`cache_n` 0 on Strata/Basalt; no prefix-cache hits on HyperQwen). This shows concurrency: serialized single-slot engines make the second request wait for the whole first decode, so second TTFT is about first wall plus the second request's own prefill (plus the 50 ms stagger); overlapped/batched engines show second TTFT well before the first request's wall.
2. Wait 3 s, then resend an identical A request (same messages - any prefix change is a miss). Compare cold A/B with the resend: a cached resend reports `cache_n` near `prompt_n` (Strata/Basalt `timings`) or `prefix_cache_hits_total` near the prompt token count (HyperQwen `/metrics`), with prefill time dropping to tens of ms and TTFT to ~0.1 s.
3. Record client wall and TTFT for every request; prefill ms/t/s, decode t/s, `cache_n` / `prompt_n` / `predicted_n` and draft counts from the response `timings` (Strata, Basalt, llama-server). HyperQwen has no per-request timings: take `/metrics` snapshots before and after, diff `prompt_tokens_total`, `generation_tokens_total`, `request_prefill_time_seconds_sum`, `request_decode_time_seconds_sum`, `prefix_cache_queries_total` and `prefix_cache_hits_total`; decode t/s is delta `generation_tokens_total` / delta `request_decode_time_seconds_sum`, and client wall minus TTFT gives a second check. Cold pair prefill/decode metric deltas cover both requests together; do not attribute them to one request.

An optional solo-A baseline, if wanted, must run on a fresh server before this sequence: a completed A becomes a cache hit. Cache does not make requests parallel: on a single-slot engine B is still queued behind A, and B is cold because its prefix differs. Run one engine at a time, stop it and confirm the GPU is idle between engines; on Rig 2 run at the full power limit.

## Memory measurement

Every `VRAM used` figure is the model's **per-process** GPU allocation, never the whole-GPU total. Read it from the compute-apps query, taking the serving process's row:

    nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv

- vLLM: the process is `VLLM::EngineCore`.
- llama.cpp (stock or any fork): the process is `llama-server` - match on whatever name the query reports (it may be a full path ending in `llama-server`).

## Test prompts

The timing prompts are the ~10k opencode session-context prompt (the default; the owner's real workload is opencode) and, for long-context runs, the ~60K long-context refactor prompt at ordinary windows and the ~120K long-context refactor prompt at the large ones: texts and provenance in [test-prompts.md](test-prompts.md). All are measured with the request protocol in [Measurement methods](#measurement-methods). The 10k prompt is non-repetitive by construction (repeated text crashes the qwen4exp arch); the two long-context prompts are deliberately near-repetitive because it is realistic text, and are used for large-prompt stability checks and long-context speed at large ctx - a crash on one is a recorded finding about that config, not a prompt defect. A config is checked at the size of the window it serves: the ~60K prompt is the ordinary large-prompt check, and a window above 140k is additionally checked on the ~120K prompt, which is the one that exercises the prompt-side buffers of that window.

## VRAM headroom

There is no fixed free-VRAM number that holds across models and configs. How much headroom a config can leave (and still serve the largest prompt) depends on the model, quant, cache size, context, and ubatch, so it is settled empirically per model and per config - never by a threshold. Every cache/ctx config is taken through the large-prompt stability check ([Measurement methods](#measurement-methods)) before its numbers are recorded, and is accepted or rejected on whether it actually serves the large prompt without OOM. The check exists because a config that loads fine can still OOM on the first large prompt (compute buffers grow with context).

## Known measurement caveats

- The expert cache (any model) can only be exercised with a real context, so all cache numbers come from llama-server, never `llama-bench` (which has no cache plumbing and no `-c` flag).
- Server single-run decode carries about +-2-4% noise; treat sub-5% deltas with caution.
- An expert cache fills lazily, so a load-time VRAM reading understates steady state, sometimes by many GiB (Gemma4-26B reads ~3 GiB at load and ~11.5 GiB during decode). Sample VRAM during decode - never at `listening on http` - when checking headroom or a cache ceiling.
- Cold-load measurements are the trustworthy ones: mid-session warm measurements produced several prefill flukes (page-cache-warm sessions) that measured 20-30% lower cold.
- Absolute numbers are not directly comparable across sessions written at different times; treat comparisons within one page as valid, across pages as approximate.

## Benchmark suites with their own methodology

The agentic coding benchmark under [benchmarks/shoko-logs/](benchmarks/shoko-logs/) has its own, independent methodology — task, two independent 0–100 scores per stage (ticket conformance vs robustness/reference fidelity, never summed) with the build gates as a precondition, and one trajectory per model per parameter set — documented in [benchmarks/shoko-logs/README.md](benchmarks/shoko-logs/README.md) and separate from the inference-timing methodology above.

The capability benchmark under [benchmarks/crucible/](benchmarks/crucible/) is also independent: [Crucible LLM](https://github.com/MadGoatHaz/crucible-llm) drives a chat route with its own sampling and client-side timing, so its results are not comparable to the model-card timing rows. It is documented in [benchmarks/crucible/README.md](benchmarks/crucible/README.md).
