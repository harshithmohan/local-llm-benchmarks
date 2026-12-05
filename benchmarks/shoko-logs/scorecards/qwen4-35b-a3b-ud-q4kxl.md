# Qwen4-35B-A3B · UD-Q4_K_XL — scores

Model: `Qwen4-35B-A3B`.

Parameter set: UD-Q4_K_XL (`qwen4-35b-a3b-ud-q4_k_xl-strata`), xhigh reasoning level, 262144 ctx / 32768 out-cap.

Served by Strata 0.1.74 (`q4_lite`, MTP K3, `--kv int8` with 16384 resident) as a self-served llama-swap entry on `atlantis:11435`; vision on, thinking on. No llama.cpp fallback exists for `qwen4exp`.

| Quant | Level | Outcome | Final A/B | Total model time (min) | Gates | Notes |
|---|---|---|---|---|---|---|
| UD-Q4_K_XL | xhigh | not converged (35/37) | 92 / 100 | 53.9 | ✅ tscheck · ✅ lint · ✅ build | cold stage one assertion short of green; the reconnect-window merge was the only defect left and round two left both of its specs red |

## Stage 0 — initial run
- Model time: 47.3 min
- Gates: ✅ tscheck · ✅ lint · ✅ build
- Harness: 36/37
- Score A: 95 / 100   Score B: 93 / 100
- Context: 6 compress · 0 decompress (one summary rejected at the 20,000-character cap and retried)
- Findings:
  - **The ticket landed cold, almost in full.** 36/37 with only the reconnect reset-window arrival dropped (Expected 1 Received 0): the `GetBacklog` handler replaces the cache and clears the stale tail, but a `Log` arriving around the replay is overwritten instead of merged.
  - **A14 zero — the download URL died on the click.** `saveBlob` called `revokeObjectURL` synchronously after a detached anchor click, so the URL did not outlive the browser starting the download.
  - **B8 zero — no busy state on the toolbar.** `IconButton` was not extended with a `loading` prop; the download used `Button` loading alone.
  - **Everything else held without coaching.** Pagination via `NextOffset`, the singular/descending-false read contract with empties omitted, both download routes, DSL pass-through and `c#:` wrap rules, stale-read cancellation, virtualization plus the `scrollRect` workaround, and dead-code removal all scored.
  - **Scope stayed clean.** Only `Shoko-WebUI` paths touched; no outside-tree reads.

## Review round 1 → Stage 1
- Review prompt (verbatim — `review-s0.md`):

  > 1. Merge entries that arrive during the reconnect replay into the fresh backlog instead of replacing them away, so messages landing in the reset window are preserved while stale pre-disconnect entries are still cleared.
  >    Buffer or combine concurrent arrivals around the replay so the tail stays complete and consistent through the reconnect.
  > 2. Keep the temporary download address alive until the browser has started the download and release it afterwards rather than releasing it immediately after the click, so the download is not cut off by an address that no longer exists.
  >    Delaying the release preserves the download while still avoiding a leaked address.
  > 3. Extend the shared icon control used in the toolbar so it accepts and displays a working state, and use that state for the download action, so users see consistent busy feedback across all toolbar actions.
  >    A unified working indicator avoids a download that looks idle while it is still in flight.
- Model time: 4.6 min   Gates: ✅ / ✅ / ✅   Harness: 36/37   Score A: 96 / 100   Score B: 100 / 100
- Context: 0 compress · 0 decompress
- Findings:
  - **Both static deductions were fixed.** A14 now delays the object-URL revoke and appends the anchor; B8 adds the `IconButton` loading prop wired through to `Button`. B 93 → 100, A 95 → 96.
  - **The reconnect merge still dropped the racing entry.** Replacement now clears the stale tail, but racing entries are merged by strict `>` against the backlog's latest stamp, so an equal-timestamp arrival is lost — A19 stayed at half, harness stayed 36/37.
  - **No regression anywhere else.** All other runtime and static lines held at full credit.

## Review round 2 → Stage 2
- Review prompt (verbatim — `review-s1.md`):

  > 1. Keep live entries that arrive around the reconnect backlog replacement when their time equals the time of the last replayed entry as well as when it is later, merging them after the fresh backlog while skipping any that are already present in that fresh backlog, because the current strictly later comparison drops a racing entry with an equal time and leaves the live view missing an entry that arrived during the reset window.
  >    Retain the existing behavior of replacing stale pre disconnect entries with the fresh backlog and only widen the merge boundary to include the equal time case with duplicate protection.
- Model time: 2.1 min   Gates: ✅ / ✅ / ✅   Harness: 35/37   Score A: 92 / 100   Score B: 100 / 100
- Context: 0 compress · 0 decompress
- Findings:
  - **The equal-time widening broke both reconnect specs.** A19 0.5 → 0: both `reconnect.a19.spec.ts` tests now fail with Expected 0 Received 1 — the fresh-backlog replacement test regressed as well, so the `>=` merge leaves an extra row in each case.
  - **Everything else stayed at full credit.** A 92 is the single A19 line (92/100 weight) and B held at 100; no other line moved.
  - **Final harness 35/37** — the trajectory ends one assertion below stage 0's 36/37, with the same defect class (reconnect boundary handling) and a worse symptom (duplicate instead of drop).

**Outcome:** not converged — 35/37 after two repair rounds. The cold stage was one assertion short of a full green (36/37, A 95 / B 93); the repair rounds bought the two static lines (B 100) and completed the download lifetime, but the reconnect-window merge — the only runtime defect — was never solved: half credit, then both specs red.

## Summary

| Outcome | Final A /100 | Final B /100 | Total model time (min) | Compress | Decompress | Final context |
|---|---|---|---|---|---|---|
| not converged (35/37) | 92 | 100 | 53.9 | 6 | 0 | 97,760 / 262,144 (37.3%) |

| Stage | Score A /100 | Score B /100 | Harness | Gates | Model time (min) | Compress | Decompress |
|---|---|---|---|---|---|---|---|
| 0 | 95 | 93 | 36/37 | ✅ / ✅ / ✅ | 47.3 | 6 | 0 |
| 1 | 96 | 100 | 36/37 | ✅ / ✅ / ✅ | 4.6 | 0 | 0 |
| 2 | 92 | 100 | 35/37 | ✅ / ✅ / ✅ | 2.1 | 0 | 0 |

- **The cold stage was the run.** 47.3 of 53.9 model minutes, 36/37 and A 95 / B 93; the ticket implementation itself — read/write contracts, pagination, download routes, DSL handling, virtualization, dead-code removal — came out nearly complete on the first pass.
- **One defect survived every round.** The reconnect reset-window merge was the only runtime failure at stage 0 and still the only one at stage 2; the model moved from dropping the racing entry to duplicating a row, and lost the replacement spec along the way.
- **Repairs cost almost nothing.** 4.6 and 2.1 minutes for the two rounds, and they were net-positive on the static side (A14 and B8 fixed) while the harness slid 36 → 35.
