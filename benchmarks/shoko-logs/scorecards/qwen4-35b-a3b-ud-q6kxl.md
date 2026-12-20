# Qwen4-35B-A3B · UD-Q6_K_XL — scores

Model: `Qwen4-35B-A3B`.

Parameter set: UD-Q6_K_XL (`qwen4-35b-a3b-ud-q6_k_xl`), xhigh reasoning level, 524288 ctx / 32768 out-cap.

Served by Strata 0.2.35 (engine 0.1.84, `q4_lite`, MTP K3, `--kv int8` with 16384 resident, bench profile `--prompt-cache 0`) via direct `strata serve` on Rig 2; vision on, thinking on. No llama.cpp fallback exists for `qwen4exp`.

| Quant | Level | Outcome | Final A/B | Total model time (min) | Gates | Notes |
|---|---|---|---|---|---|---|
| UD-Q6_K_XL | xhigh | converged: stage 2 | 100 / 77 | 62.1 | ✅ tscheck · ✅ lint · ✅ build | cold stage ticket-conformant except pagination and the download lifetime; two repair rounds closed pagination, the reconnect race and the scroll lock while B stayed capped by static polish |

## Stage 0 — initial run
- Model time: 48.1 min
- Gates: ✅ tscheck · ✅ lint · ✅ build
- Harness: 31/37
- Score A: 83 / 100   Score B: 54 / 100
- Context: 4 compress · 0 decompress
- Findings:
  - **The cold stage built the ticket's core.** Gates green and 31/37; server-side search and the six multi-select level chips (A4), the `Range/Read` params with empties omitted (A5), clear/reset (A9), the filter-disabled lock control (A10), both download routes and their params (A11, A12), DSL pass-through and `c#:` wrapping (A17, A18), stale-search cancellation and the search error state (A20, A21) scored full.
  - **Pagination never requested page two.** A6/A7 zero: a short-page guard in `getNextPageParam` returned no next param below the 200-row page size, so the continuation `NextOffset` was never followed and the concatenation test cascaded.
  - **The reconnect window dropped its racing entry.** A19 0.5: the fresh backlog replaced the stale tail, but a `Log` arriving before the replay was overwritten (`Expected 1 Received 0`).
  - **The download URL died on the click.** A14 zero: the object URL was revoked synchronously after activating the temporary anchor.
  - **Polish and scroll lock were partial.** B scored 54: the follow released on the delayed wheel check instead of promptly, programmatic scrolling re-engaged it, and the lock control was hidden rather than visible-disabled while filtering (B2 0.5); the reconnect-reset spinner (B4), loading-more indicator outside the virtualizer (B5), chip tooltips (B6) and `Level` union (B9) were half; the header stayed static (B7 0), `IconButton` gained no loading prop (B8 0), and three newly exported types had no consumer (B10 0).

## Review round 1 → Stage 1
- Review prompt (verbatim — the run directory's `review-s0.md`):

  > 1. Fix search pagination by removing the short-page condition that blocks following the server continuation, so the next page is fetched with an offset exactly equal to the previous non-null NextOffset whenever scrolling approaches the end, fetching stops only when NextOffset is null, and successive pages join oldest to newest with no dropped or duplicated entries.
  > 2. Preserve live entries that arrive during the reconnect backlog window by buffering them until the fresh backlog has replaced the stale tail, then appending buffered entries that are not already present in that backlog in arrival order, so reconnect replaces pre-disconnect entries without losing entries received around the reconnect.
  > 3. Stop revoking each download object URL synchronously immediately after activating the temporary download link, and instead defer revocation until the browser has had time to start the download while still revoking it afterwards, so the saved file is delivered reliably and URLs are not leaked.
  > 4. Replace the delayed throttled scroll-direction sampling for the live tail with immediate release of scroll-follow on a genuine upward user wheel gesture, so releasing the follow promptly prevents later pinning from returning the viewport to the bottom, while programmatic and virtualizer-driven scrolling never re-engages a released follow and only the explicit lock control can do so.
  > 5. Keep the scroll-to-bottom lock control rendered but disabled and unusable for as long as any search or level filter is active, instead of removing it from the page, and make it usable again with its previous toggled state when the filters are cleared.

- Model time: 6.6 min   Gates: ✅ / ✅ / ✅   Harness: 35/37   Score A: 88 / 100   Score B: 65.5 / 100
- Context: 1 compress · 0 decompress
- Findings:
  - **Four of the five notes landed.** A14 → full (delayed revoke), A19 → full (reset-window entries buffered and merged after the fresh backlog), and B2 → full: wheel-up releases promptly, programmatic scrolling no longer re-engages the follow, and the lock control stays visible-disabled while filtering. B4 → full (empty-tail spinner covers the reset).
  - **Pagination still missed the runtime tests.** A6/A7 stayed zero and the harness stayed red on both pagination specs: the guard was gone, but the next-page request was only armed from the container scroll event, so scrolling the virtualized list to its end never fetched page two (35/37).
  - **The static polish tail did not move.** B5 0.5, B6 0.5, B7 0, B8 0, B9 0.5 and B10 0 remained; B 54 → 65.5 came entirely from the behavioural fixes.

## Review round 2 → Stage 2
- Review prompt (verbatim — the run directory's `review-s1.md`):

  > 1. Load the next search page from the virtualized list reaching its end, not only from a container scroll event, so the following page is requested when the last rendered rows reach the bottom of the viewport and also when the rows loaded so far do not fill the viewport and therefore cannot be scrolled.
  >    Use the continuation offset returned by the previous page for that request, fetch only while a further page exists and no page fetch is already in flight, stop when the returned offset is empty, and append the new rows after the existing ones in server order with no dropped or duplicated rows.
  > 2. Keep the loading-more indication inside the virtualized rendering as a sentinel row counted only while more pages remain, keep it distinct from the first-load, empty, and error states, and keep scroll-to-bottom pinning disabled while filters are active and restored for the live tail when filters are cleared.
  > 3. Remove any newly added exported types that nothing consumes so no dead code is left behind, while keeping the existing type checks, lint, and build passing.

- Model time: 7.4 min   Gates: ✅ / ✅ / ✅   Harness: 37/37   Score A: 100 / 100   Score B: 77 / 100
- Context: 2 compress · 0 decompress
- Findings:
  - **The pagination repair went green.** The next page is now fetched from the sentinel row reaching the end of the virtualized list, with offset `NextOffset`, stops at null, and concatenates pages in order — both pagination specs pass and the harness is 37/37, A 88 → 100.
  - **The sentinel row took B5 to full.** The loading-more indicator now lives inside the virtualizer as a phantom row counted only while more pages remain, distinct from first-load, empty and error states; scroll-to-bottom pinning stays disabled while filters are active and restored for the live tail on clear.
  - **Dead exports were removed.** The unused exported types (`LogFilters`, `LogSearchPage`, `LogDownloadRequest`) were unexported, B10 0 → 1.
  - **Final B stayed at 77 from static fidelity only.** Chip tooltips missing (B6 0.5), header still static `Logs` (B7 0), `IconButton` not extended with a loading prop (B8 0), and the `Level` type left a bare string (B9 0.5).

**Outcome:** converged: stage 2 — 37/37 with A 100 / B 77 after two rounds; cold stage A 83 / B 54, repairs closed pagination, the reconnect race and the scroll lock, and the final B cap is the static polish tail.

## Summary

| Outcome | Final A /100 | Final B /100 | Total model time (min) | Compress | Decompress | Final context |
|---|---|---|---|---|---|---|
| converged: stage 2 | 100 | 77 | 62.1 | 7 | 0 | 26,528 / 524,288 (5.1%) |

| Stage | Score A /100 | Score B /100 | Harness | Gates | Model time (min) | Compress | Decompress |
|---|---|---|---|---|---|---|---|
| 0 | 83 | 54 | 31/37 | ✅ / ✅ / ✅ | 48.1 | 4 | 0 |
| 1 | 88 | 65.5 | 35/37 | ✅ / ✅ / ✅ | 6.6 | 1 | 0 |
| 2 | 100 | 77 | 37/37 | ✅ / ✅ / ✅ | 7.4 | 2 | 0 |

- **The cold stage did the heavy lifting.** 48.1 of 62.1 model minutes; A 83 / B 54 with the ticket's search, download, DSL and error surfaces in place, held back by one pagination guard, one reconnect race and the download lifetime.
- **Round one fixed behaviour, round two fixed pagination.** One 6.6-minute round closed A14, A19 and all of B2, taking A 83 → 88 and B 54 → 65.5; the pagination trigger itself needed a second 7.4-minute round, which also moved the loading-more indicator inside the virtualizer (B5) and removed the dead exports (B10).
- **Ticket conformance finished at 100.** Final harness 37/37; the remaining B gap is four static fidelity items the ticket never asked for (chip tooltips, header mode, `IconButton` loading, `Level` union).
