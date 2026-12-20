# Consolidated score card — shoko-logs

Two **independent 0–100 scores per stage, never summed** (see `README.md` → "Scoring" and `rubric.md`): **Score A** = ticket conformance (only what `prompt.md` asks for), **Score B** = robustness & reference fidelity (behaviors the ticket leaves unstated). Build gates (`pnpm tscheck` / `pnpm lint` / `pnpm build`) are a **precondition**, not points — a stage carries a score only if all three pass, and the per-stage gate results are in the card.

> **Recording on the current harness restarts here.** The runner, the harness and the scoring were rewritten in place (v2 → the Python runner, `expected_total: 37` pinned); results produced before that rewrite were measured against a different ticket, harness and denominator and are withdrawn rather than carried over. They remain readable in git history under the old paths, and they are **not comparable** to anything recorded here.

Which runs count:

- **One trajectory per model per parameter set** — a clean-base implementation run (**stage 0**) plus up to two review-driven repair rounds in the **same** session (**stages 1** and **2**). No repeats, no median.
- **Outcome** is `converged: stage 0|1|2`, or **`not converged`** = still red after two rounds — with the trajectory's **final harness result** in parentheses (`n/37`), so a run one assertion short and a run still in the red read differently at a glance. *Converged* means the gates pass **and** the runtime harness passes in full (37/37 today). "Not converged" is a published result, never re-run or averaged (see README → "Method").

Per-parameter-set breakdown in `scorecards/<model>-<quant>.md` (one card per model + quant; one headline row per reasoning level; one block per stage, nested per level section in a multi-level card); the run directory (under the bench root) is deleted once recorded — the scorecards are the persistent record. The tables below carry each stage's Score A/B, the **final harness result** and the **total model time**; per-stage harness results and per-stage model times live in the card.

Each per-stage cell reads **`<A> / <B>`** — that stage's Score A and Score B. On a **red build** the two sides are written differently, because the Score-B side already contains a slash: a red-build cell is **`N/G · <n> / <m>`** (e.g. `N/G · 74 / 82`), i.e. `N/G` for Score A and a `<n> / <m>` total with the reduced denominator for Score B. A red-build cell is **never `/ 100`** (the B denominator is below 100 — `82` today), and a bare `N/G` is **wrong on the B side**. Green builds are unaffected: their cells stay `<A> / <B>`.

The **parameter set is the unit**: each card covers one quant of one model, and near-identical quants across rigs are collapsed — bench one and give the other no card.

### Local (self-hosted) models

| Model | Quant | Level | Outcome | Stage 0 A / B | Stage 1 A / B | Stage 2 A / B | Total model time (min) | Notes |
|---|---|---|---|---|---|---|---|---|
| Muse-Glimmer-1.5 | Q4_K | xhigh | converged: stage 2 | 72.5 / 45 | 96 / 60 | 100 / 100 | 10.0 | [card](scorecards/muse-glimmer-1.5-q4k.md) — fastest convergence; cold stage missed pagination, reconnect and DSL wrapping, round two closed the reconnect window |
| Qwen3.8-Flash-Next | UD-IQ4_XS | xhigh | not converged (34/37) | 77 / 61.5 | 80 / 56 | 84 / 56 | 43.2 | [card](scorecards/qwen38-flash-next-ud-iq4xs.md) — pagination never requested page two and the reconnect-window arrival survived both repair rounds; A rose 77 → 84 while B ended below its cold stage |
| Qwen4-35B-A3B | UD-Q4_K_XL | xhigh | not converged (35/37) | 95 / 93 | 96 / 100 | 92 / 100 | 53.9 | [card](scorecards/qwen4-35b-a3b-ud-q4kxl.md) — cold stage one assertion short of green; the reconnect-window merge went half credit in round one and both of its specs red in round two |
| Qwen4-35B-A3B | UD-Q6_K_XL | xhigh | converged: stage 2 | 83 / 54 | 88 / 65.5 | 100 / 77 | 62.1 | [card](scorecards/qwen4-35b-a3b-ud-q6kxl.md) — cold stage ticket-conformant except pagination and the download lifetime; two repair rounds closed pagination, the reconnect race and the scroll lock |
| Qwen4-35B-A3B | NVFP4/INT8 | default | converged: stage 2 | 51 / 43 | 95 / 65.5 | 99 / 95.5 | 46.5 | [card](scorecards/qwen4-35b-a3b-hyperqwen.md) — a cold-stage search debounce bug broke text search, DSL and paging; two rounds reached 37/37, leaving only the static axios-unwrap download bug and bare-string `Level` |
| Swift-1.5 Qwen3.8-27B | INT4 | default | not converged (36/37) | N/G · 43 / 82 | 79 / 59.5 | 96 / 66.5 | 97.3 | [card](scorecards/swift-qwen38-27b-int4.md) — one assertion short on the reconnect window entry; the missing `c#:` colon cost seven tests across the first two stages |
| Swift-1.5 Qwen3.8-Flash-Next | IQ3_XXS | xhigh | converged: stage 2 | 95 / 66 | 92 / 60 | 100 / 64.5 | 88.1 | [card](scorecards/swift-qwen38-flash-next-iq3xxs.md) — cold stage ticket-complete except the download lifetime; the reconnect race took two rounds |

### opencode-go (cloud) models

| Model | Quant | Level | Outcome | Stage 0 A / B | Stage 1 A / B | Stage 2 A / B | Total model time (min) | Notes |
|---|---|---|---|---|---|---|---|---|
| DeepSeek V4.1 Flash 1214 | — | high | converged: stage 1 | 99 / 53 | 100 / 100 | — | 15.5 | [card](scorecards/deepseek-v4.1-flash.md) — converged in one round; the five review notes closed every B gap and took B 53 → 100 |
| MiMo-V2.6-Flash | — | default | not converged (34/37) | 80 / 44.5 | 84 / 78.5 | 92 / 72.5 | 47.7 | [card](scorecards/mimo-v2.6-flash.md) — the reconnect reset and the filtered lock control survived both rounds |
| Qwen3.8 Flash | — | xhigh | not converged (35/37) | 91 / 60.5 | 92 / 65.5 | 92 / 71.5 | 33.2 | [card](scorecards/qwen3.8-flash.md) — cold stage already ticket-solid at A 91; both reconnect specs survived both repair rounds |
| Claude Haiku 5.5 | — | xhigh | converged: stage 1 | 99 / 58 | 100 / 79.5 | — | 21.6 | [card](scorecards/claude-haiku-5-5.md) — converged in one round; B 79.5 held by four static polish gaps |
