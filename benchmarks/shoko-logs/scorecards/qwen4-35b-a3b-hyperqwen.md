# Qwen4-35B-A3B · NVFP4/INT8 — scores

Model: `Qwen4-35B-A3B` (Qwen4-35B-A3B-HyperQwen checkpoint, MTP, served as `qwen4-35b-a3b-hyperqwen` via HyperQwen vLLM on Rig 2).

Parameter set: NVFP4/INT8 (`qwen4-35b-a3b-hyperqwen`), default reasoning level, 262144 ctx / 32768 out-cap.

| Quant | Level | Outcome | Final A/B | Total model time (min) | Gates | Notes |
|---|---|---|---|---|---|---|
| NVFP4/INT8 | default | converged: stage 2 | 99 / 95.5 | 46.5 | ✅ tscheck · ✅ lint · ✅ build | Runtime suite closed in two rounds (37/37); the final misses were static — the download treated the unwrapped Blob as a wrapped response and `LogLineType.Level` stayed a bare string |

## Stage 0 — initial run
- Model time: 29.1 min
- Gates: ✅ tscheck · ✅ lint · ✅ build
- Harness: 19/37
- Score A: 51 / 100   Score B: 43 / 100
- Context: 5 compress · 0 decompress
- Findings:
  - **Search text was invisible at runtime.** Level chips, live tail, endpoint selection, error/empty states and virtualization scored, but `hasFilters` read the immediate `search` while the request used `debouncedSearch`, so the first read went out empty — costing the DSL, search-contract, debounce/trim (B11) and filtered-download-message tests (A12 partial).
  - **Pagination never asked for page two.** A6/A7 zero: the scroll-distance check never invoked the next-page fetch, and concatenation failed by cascade.
  - **The reconnect window dropped its racing entry.** A19 0.5: the fresh backlog replaced the stale tail, but an entry arriving during the replay was overwritten.
  - **Download data was discarded.** A14 zero: the Blob was not saved to a browser download, and the message parameter was absent from the filtered download.
  - **Static polish was partial.** B1 0.5 (toggle-order-dependent key), B2 0.5 (follow release), B5 0 (no loading-more row), B6 0.5 (no chip tooltips), B7 0 (static header), B8 0 (`IconButton` unchanged), B9 0.5 (`Entry Level` bare string), B10 0 (unused export), B11 0. Patch touched 3 files, +280/−71.

## Review round 1 → Stage 1
- Review prompt (verbatim — the run directory's `review-s0.md`):

> 1. Use the same trimmed, debounced text to decide that filtering is active, to build the search request, and to build the filtered download, so rapid typing coalesces into a single request carrying only the final settled term and no request goes out with an empty message while text is still settling.
>    Pass a valid filter expression through exactly as typed, wrap plain text and colon-containing or malformed-expression text as a case-insensitive contains search, omit blank text, send selected levels in canonical order regardless of toggle order, and show a distinct searching state while the first settled fetch is in flight.
> 2. Make paging in the search view actually request the next page when the rendered rows approach the end, including when the user is already at the end, rather than relying only on pixel-distance arithmetic in a scroll handler.
>    Request the previous page's next offset, stop when there is no next offset, append pages oldest to newest with no gaps or duplicates, and show a loading-more indication while a subsequent page is loading.
> 3. Preserve live entries that arrive while a reconnect backlog is being applied instead of replacing the whole tail with the replayed backlog and discarding them.
>    Buffer arrivals during the reset window and reconcile them with the fresh backlog, removing stale pre-disconnect entries and avoiding duplicates, so in-window entries survive and the tail stays consistent.
> 4. Actually save the downloaded log data in the browser by creating a temporary object URL, triggering a download from it, and revoking it afterwards, instead of discarding the returned data.
>    Keep the busy indication and error toast on failure, download the current log file when unfiltered, and include the settled text and level filters when filtered.
> 5. Release the scroll-to-bottom follow promptly on genuine upward wheel, trackpad, keyboard, or touch scrolling, without delayed or throttled direction sampling that lets new entries scroll the view back down first.
>    Keep the follow released through programmatic scrolling and new live entries, re-engaging it only through the explicit lock toggle, and keep it disabled while filters are active.

- Model time: 5.7 min   Gates: ✅ / ✅ / ✅   Harness: 36/37   Score A: 95 / 100   Score B: 65.5 / 100
- Context: 0 compress · 0 decompress
- Findings:
  - **Seventeen harness tests flipped in one round.** 19 → 36: settled trimmed search, DSL pass-through/wrapping, pagination and concatenation, filtered-download params, follow release and canonical level ordering all passed; A17/A18, A6/A7, B11 and B2 reached full credit.
  - **One runtime failure remained.** A19 stayed 0.5: the fresh backlog replaced stale entries, but an entry arriving in the reconnect window was still lost (`Expected: 1; Received: 0`).
  - **A14 was still not saving.** The download built an object URL, clicked the anchor and revoked the URL in the same synchronous block; the returned data was effectively unresolved.
  - **Static gaps mostly held.** B5 0.5 (loading-more outside the virtualized rows), B6 0.5, B7 0, B8 0, B9 0.5, B10 0; B1 moved 0.5 → 1. Patch 3 files, +369/−91.

## Review round 2 → Stage 2
- Review prompt (verbatim — the run directory's `review-s1.md`):

> 1. Preserve log entries that arrive while the connection is dropping, reconnecting, or replaying its backlog by buffering live entries across the whole reconnect window rather than only during the synchronous backlog handling, then merging buffered entries that are not already present in the fresh backlog by their full contents instead of keeping only entries with a formatted timestamp strictly newer than the last backlog entry, so boundary arrivals are not lost while stale pre-disconnect rows are replaced and duplicates are avoided.
> 2. Defer revoking the download object URL until after the browser has had a chance to start the save from the clicked anchor instead of revoking it in the same synchronous block immediately after the click, so the download is not cancelled before it begins.
> 3. Render the loading-more indicator as an additional virtualized row included in the virtualized count and total height while the next page is fetching, rather than placing it outside the virtualized rows inside a container sized only to those rows, so it appears in sequence at the end without overlapping or being clipped.
> 4. Complete the visible mode and control feedback by making the heading reflect whether the live tail or filtered search is showing and the live entry count where applicable, giving each level chip a tooltip, and adding loading support to the shared icon-only button and using that button for the download control while keeping its download tooltip and busy appearance, so users can tell which view they are in and confirm each control state.
> 5. Tighten the remaining typing and unused export leftovers by typing search entry levels as the union of the six supported levels instead of a bare string and removing the unused external export from the live subscription hook, so invalid levels are caught earlier and no unused public surface remains.

- Model time: 11.7 min   Gates: ✅ / ✅ / ✅   Harness: 37/37   Score A: 99 / 100   Score B: 95.5 / 100
- Context: 2 compress · 0 decompress
- Findings:
  - **The reconnect race closed and the harness went green.** All 37 tests passed; buffering across the reconnect window and merging by full contents preserved the boundary arrival (A19 → 1).
  - **A14 failed statically despite the green runtime suite.** The shared axios client unwraps `response.data`; the download uses the single-generic form so its mutation value is already the Blob, reading `.data` yields undefined, `URL.createObjectURL(undefined)` throws and no file saves (the zero-delay revoke compounds it).
  - **B climbed to 95.5.** B5 phantom loading row inside the virtualized list, B6 chip tooltips, B7 mode/count header, B8 `IconButton` loading prop and B10 dead exports all reached full credit; B9 stayed 0.5 because central `LogLineType.Level` remained a bare string.
  - **One new file joined the changeset.** `src/components/Input/IconButton.tsx` alongside the three existing files (4 files, +412/−92).

**Outcome:** converged: stage 2 — 37/37 with A 99 / B 95.5 after two rounds; all runtime behavior is green, and the final deductions are the statically-graded axios-unwrap download bug and the remaining bare-string `Level`.

## Summary

| Outcome | Final A /100 | Final B /100 | Total model time (min) | Compress | Decompress | Final context |
|---|---|---|---|---|---|---|
| converged: stage 2 | 99 | 95.5 | 46.5 | 7 | 0 | 65,757 / 262,144 (25.1%) |

| Stage | Score A /100 | Score B /100 | Harness | Gates | Model time (min) | Compress | Decompress |
|---|---|---|---|---|---|---|---|
| 0 | 51 | 43 | 19/37 | ✅ / ✅ / ✅ | 29.1 | 5 | 0 |
| 1 | 95 | 65.5 | 36/37 | ✅ / ✅ / ✅ | 5.7 | 0 | 0 |
| 2 | 99 | 95.5 | 37/37 | ✅ / ✅ / ✅ | 11.7 | 2 | 0 |

- **The cold stage paid the search and paging debt.** 29.1 of 46.5 model minutes: the text-search debounce bug and missing pagination left 18 harness tests red before the first review.
- **One repair round fixed the runtime surface.** Round one turned 19/37 into 36/37 in 5.7 min, closing search, DSL, pagination, download params and scroll follow; only the reconnect-window arrival remained.
- **Round two closed the last runtime case.** 11.7 min took the harness to 37/37 and lifted B from 65.5 to 95.5; the final A deduction is the static axios-unwrap download bug, and B's last half-point is the bare-string `LogLineType.Level`.
- **Context was actively managed.** Seven compress calls and no decompress calls across the trajectory, ending at 25.1% of the served window.
