# Qwen4-35B-A3B on Strata at a 524288 window

Side check, not a published config: what the served Qwen4 entry costs when its window is raised from 262144 to 524288. Only `--max-context` changed — `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, `--vram-reserve-mib 512`, MTP `--spec 3`, effort `high`, and the derived bench config's `--prompt-cache 0` all stayed as on the [model page](../models/rig1-3060/qwen4-35b-a3b.md). Two passes per prompt, second recorded; `temperature: 0` only; every row `cache_n 0`, `predicted_n 512`, finish length.

Rig 1 (RTX 3060 12 GB), 2026-12-05.

| prompt | 262144 prefill / decode | 524288 prefill / decode | draft accepted (524288) |
| --- | --- | --- | --- |
| ~10K (10524) | 1786.2 / 93.6 | **1775.3 / 89.6** | 252/325 |
| ~60K (59773) | 1667.6 / 95.1 | **1672.9 / 92.9** | 303/340 |
| ~120K (119315) | 1588.9 / 87.9 | **1596.2 / 81.6** | 248/292 |

VRAM 11357–11369 MiB against 11314 MiB at 262144; the bench server was killed afterwards and the card returned to 3 MiB.

Reading it:

- **Prefill is flat.** ±0.6% across all three sizes — the window is a KV bookkeeping parameter, not a compute one.
- **Decode drifts down with depth, but inside run noise.** At 524288 the 120K pass-to-pass spread was 84.0 -> 81.6 t/s, and the 262144 120K run itself spread 82.9 -> 87.9; 81.6 sits at the bottom of the older band rather than clearly below it. At 60K, 92.9 against 95.1.
- **The window costs ~55 MiB of steady VRAM.** Nothing else moved; the trunk still streams from RAM (12 GB card, 22 GiB minimum).

**Verdict:** no reason to serve 524288 — the numbers are the same and the shorter window keeps more headroom. The served entry stays at 262144. Re-run this check before adopting a larger window or after an engine change that touches KV streaming.

Reproduce with a copy of the served config carrying `--max-context 524288` and `--prompt-cache 0`, launched on the bench port; prompts from `scripts/opencode-10k-prompt.txt` and `scripts/generate-long-context-prompt.py --repeats 79|157`; request shape per [methodology.md](../methodology.md).
