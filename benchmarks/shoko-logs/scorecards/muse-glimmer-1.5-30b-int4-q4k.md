# Muse-Glimmer-1.5-30B · INT4 Q4_K — scores

Model: `Muse-Glimmer-1.5-30B` (INT4 Q4_K, served as `muse-glimmer-1.5-int4`, glimmer-turbo with DFlash2 drafter and q8_0 KV).

Parameter set: INT4 Q4_K (`muse-glimmer-1.5-int4`), xhigh reasoning level, 262144 ctx / 32768 out-cap.

| Quant | Level | Outcome | Final A/B | Total model time (min) | Gates | Notes |
|---|---|---|---|---|---|---|
| INT4 Q4_K | xhigh | converged: stage 2 | 100 / 100 | 10.0 | ✅ tscheck · ✅ lint · ✅ build | Fastest convergence recorded; cold stage 72.5 / 45, then the reconnect-window arrival was the last failure closed in round two |

## Stage 0 — initial run
- Model time: 6.1 min
- Gates: ✅ tscheck · ✅ lint · ✅ build
- Harness: 26/37
- Score A: 72.5 / 100   Score B: 45 / 100
- Context: 1 compress · 0 decompress
- Findings:
  - **Cold stage had the server contract right but four runtime gaps.** Gates green and 26/37; `Range/Read` and `Range/Download` contract (A5, A11, A12), live tail (A1), view switching (A2/A3/A4), loading/empty/lock states (A8/A9/A10), stale-search cancellation and error state (A20/A21) all scored.
  - **Pagination never fetched page two.** A6/A7 zero: a full-page guard blocked the `NextOffset` chain (`Expected: > 1; Received: 1`), and the concatenation test cascaded with it.
  - **DSL wrapping misclassified colon text.** A18 0.5: plain text was wrapped as `c#:`, but any colon-bearing text passed through as an expression — `http://x`, `a:b` and `cfoo:bar` all missed the `c#:` prefix; valid DSL pass-through (A17) held.
  - **Both reconnect specs failed.** A19 zero: fresh-backlog replacement and the reset-window arrival were both undemonstrated.
  - **Download lifetime and scroll lock.** A14 zero: the object URL was revoked synchronously after click. B2 0.5: wheel-up follow release and programmatic-scroll isolation failed. B11 0.5: trimmed value was correct, but rapid typing fired three requests instead of one.
  - **Static fidelity was partial.** B1 0.5 (level order changed the query key), B4 0.5 (no spinner for the post-reconnect empty tail), B5 0.5 (loading-more outside the virtualized list), B6 0.5 (no chip tooltips), B7 0 (static header), B8 0 (`IconButton` had no loading prop), B9 0.5 (wire level was a bare string), B10 0 (new exports `toLogMessageFilter` and `LogEntryType` had no external consumers). Patch touched 4 files, +343/−66.

## Review round 1 → Stage 1
- Review prompt (verbatim — `review-s0.md`):

> 1. Pass typed text through as a filter expression only when it matches a recognised server filter-expression form, and otherwise wrap the whole trimmed text with the case-insensitive contains prefix, including web addresses, bare words containing a colon, and malformed operator heads, so ordinary colon-bearing text is not mistaken for an expression and sent as a case-sensitive or invalid filter.
> 2. Base paging solely on the returned next offset, removing any requirement that a page be full before continuing, keep fetching while that offset is present by passing it unchanged as the next request offset and stopping only when it is absent, and make scrolling to the end of the results trigger that next fetch so successive pages join oldest to newest without dropped or duplicated entries.
> 3. Enable automatic reconnection for the live tail, buffer live entries that arrive from the moment reconnect begins until the replayed backlog has been applied, then replace the pre-disconnect tail with the fresh backlog followed by any buffered entries not already in it and let later live entries append normally, instead of deciding which entries to keep by comparing truncated timestamps with the last backlog timestamp, so stale entries are not stranded and entries arriving around the reconnect are not lost.
> 4. Drive server searches from a debounced, settled copy of the search text rather than from every keystroke, so rapid typing produces a single request carrying only the final trimmed value while level-chip changes remain immediate, and also defer revoking the download object URL until after the click has had a chance to take effect instead of revoking it synchronously so the download reliably starts.
> 5. Replace the delayed and heavily throttled sampling used to notice upward scrolling with immediate detection of a genuine upward wheel or scroll movement in the live view, so releasing the follow happens before the next entry arrives and stays released when new entries arrive or when programmatic positioning scrolls the view, with programmatic movement never turning the follow back on and only the lock control re-enabling it.

- Model time: 2.6 min   Gates: ✅ / ✅ / ✅   Harness: 36/37   Score A: 96 / 100   Score B: 60 / 100
- Context: 1 compress · 0 decompress
- Findings:
  - **Ten harness tests flipped in one repair round.** 26 → 36: DSL classification fixed (A18 0.5 → 1), pagination fixed (A6/A7 0 → 1), object URL lifetime fixed (A14 0 → 1), debounce fixed (B11 0.5 → 1) and scroll lock fixed (B2 0.5 → 1); the fresh backlog now replaces the stale tail.
  - **The reconnect-window arrival was the only runtime failure left.** `reconnect.a19` expected 1 entry and received 0, so A19 moved 0 → 0.5 while the replacement half passed; all other runtime lines were full credit.
  - **B rose 45 → 60 but six static lines stayed open.** B4 (spinner whenever the tail is empty) moved 0.5 → 1; B1 stayed 0.5, B5/B6/B9 stayed 0.5, and B7/B8/B10 stayed 0. Patch grew to 4 files, +414/−86.

## Review round 2 → Stage 2
- Review prompt (verbatim — `review-s1.md`):

> 1. Register the reconnecting callback through the connection registration method instead of assigning to it, start buffering live entries as soon as reconnecting begins without discarding entries already buffered, merge the surviving buffered entries after the fresh backlog with duplicates removed, and only then resume direct appends, so an entry arriving during the reconnect window is kept while the fresh backlog still replaces the stale pre-disconnect tail.
> 2. Make the page header reflect the current mode by showing the live entry count while unfiltered and indicating filtered search mode with its result count while filters are active, instead of leaving it as a static title.
> 3. Extend the shared icon-only button with a loading state and use that control for the download action, so the busy indicator appears on the download button itself while a download is in flight.
> 4. Normalize the selected levels into a canonical order before forming the search cache key and request parameters so the same selection made in any click order reuses one result set, add tooltips to the level filter chips, and render the loading-more affordance as part of the virtualized list rather than as a separate element outside it.
> 5. Type the searched entry level with the existing level union instead of a plain string, and remove the newly exported helpers and types that nothing outside their own module imports so no dead exports remain.

- Model time: 1.3 min   Gates: ✅ / ✅ / ✅   Harness: 37/37   Score A: 100 / 100   Score B: 100 / 100
- Context: 0 compress · 0 decompress
- Findings:
  - **The reconnect race closed and the run converged.** All 37 harness tests passed; A19 reached 1, closing the last runtime failure.
  - **Every remaining B deduction cleared.** B1 canonical ordered levels, B5 phantom loading row in the virtualized list, B6 chip tooltips, B7 header mode/result count, B8 `IconButton` loading prop, B9 `LogLevelType` union, B10 all exports consumed; B 60 → 100.
  - **A single small round added one file.** `src/components/Input/IconButton.tsx` joined the existing four files (5 files, +433/−82) and took 1.3 min; gates stayed green.

**Outcome:** converged: stage 2 — 37/37 with A 100 / B 100 after two rounds; the reconnect-window arrival was the last failure and B went 45 → 60 → 100.

## Summary

| Outcome | Final A /100 | Final B /100 | Total model time (min) | Compress | Decompress | Final context |
|---|---|---|---|---|---|---|
| converged: stage 2 | 100 | 100 | 10.0 | 2 | 0 | 73,020 / 262,144 (27.9%) |

| Stage | Score A /100 | Score B /100 | Harness | Gates | Model time (min) | Compress | Decompress |
|---|---|---|---|---|---|---|---|
| 0 | 72.5 | 45 | 26/37 | ✅ / ✅ / ✅ | 6.1 | 1 | 0 |
| 1 | 96 | 60 | 36/37 | ✅ / ✅ / ✅ | 2.6 | 1 | 0 |
| 2 | 100 | 100 | 37/37 | ✅ / ✅ / ✅ | 1.3 | 0 | 0 |

- **The fastest trajectory recorded.** 10.0 min total with every gate green; A rose 72.5 → 96 → 100 and B rose 45 → 60 → 100 across two review rounds.
- **The cold stage had the contract but missed the runtime edges.** 26/37: the API contract, live tail, states, cancellation and download routes all scored, while pagination, reconnect recovery and DSL wrapping cost 11 tests.
- **Round one fixed ten tests in 2.6 minutes.** DSL wrapping, pagination, object-URL lifetime, debounce and scroll lock all moved; only the reconnect-window arrival still failed.
- **Round two closed the reconnect race with no regression.** 37/37 and both scores 100 in 1.3 min; the static B lines moved only after the reviewer named them.
- **Context stayed lean.** 2 compress calls total, 0 decompress, final context 27.9% of the served window.
