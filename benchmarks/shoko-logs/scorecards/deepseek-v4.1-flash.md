# DeepSeek V4.1 Flash 1214 — scores

Model: `DeepSeek V4.1 Flash 1214`.

Parameter set: no quant (hosted model, `deepseek-v4.1-flash`), high reasoning level.

| Quant | Level | Outcome | Final A/B | Total model time (min) | Gates | Notes |
|---|---|---|---|---|---|---|
| — | high | converged: stage 1 | 100 / 100 | 15.5 | ✅ tscheck · ✅ lint · ✅ build | Converged in one round; all five review notes closed cold polish gaps and B rose 53 → 100 |

## Stage 0 — initial run
- Model time: 11.1 min
- Gates: ✅ tscheck · ✅ lint · ✅ build
- Harness: 33/37
- Score A: 99 / 100   Score B: 53 / 100
- Context: 4 compress · 0 decompress
- Findings:
  - **Ticket conformance landed cold at 99.** Every A line passed except A14: the download object URL was revoked synchronously right after the click, so the file could not outlive the click.
  - **All four harness failures were B checks.** Two B11 coalescing specs sent one request per keystroke (three requests and intermediate values), and two B2 follow specs failed wheel-up release and programmatic non-re-engagement.
  - **Several behaviors passed cold.** Canonical level ordering with a stable cache key (B1), live container-sized virtualizer `scrollRect` (B3), and the `IconButton` loading prop wired to `Button` (B8) all scored full.
  - **Polish gaps held B at 53.** B4 half (empty-tail spinner present, but reconnect did not clear the stale tail), B5 zero (no phantom loading-more row inside the virtualized list), B6 half (active chip styling but no tooltips), B7 zero (static `Logs` header), B9 half (`LogLineType.Level` remained a bare string), B10 zero (unused new exports `getLogMessageFilter` and `LogDownloadRequestType`), and B11 half (trimmed value but no debounce).
  - **Scope held.** Only 7 web-client files changed (+412/−68); the server checkout was untouched.

## Review round 1 → Stage 1
- Review prompt (verbatim — `review-s0.md`):

  > 1. Postpone revoking the download object URL until after the triggered download has had a chance to start, rather than revoking it synchronously in the same tick as the click, while still cleaning the URL up afterwards so downloads are not cancelled by an already-revoked link.
  > 2. Coalesce rapid typing in the search box behind a short debounce so only one search request is sent, carrying the settled trimmed final value, instead of one request per keystroke with intermediate values.
  >    Keep the text field itself responsive and make filter activation, clearing and download use that same settled value so rapid edits cannot send stale or superset searches.
  > 3. Rework live-tail follow release so a genuine upward wheel gesture promptly turns following off and it stays off, with no snap back to the bottom on new entries, and so programmatic scrolling never re-engages a released follow.
  >    Detect user upward scrolling directly rather than relying on slow throttled scroll-direction sampling, and leave re-enabling to the explicit follow toggle only.
  > 4. Complete the virtualized list states by counting a phantom loading-more row in the list while the next page is being fetched and by showing the loading spinner during the reconnect gap while a fresh backlog is pending.
  >    The phantom row must sit inside the virtualized count rather than as separate footer chrome, and the spinner must appear instead of stale entries or a blank tail during that gap.
  > 5. Finish the remaining presentation and hygiene gaps by making the heading reflect live-versus-searching mode with a live count or search hint, adding tooltips to the level chips, typing the log level as the defined level union instead of a plain string, and removing the newly added unused exports.
  >    Keep the existing active-chip styling and correct server parameters unchanged while making these changes.
- Model time: 4.5 min   Gates: ✅ / ✅ / ✅   Harness: 37/37   Score A: 100 / 100   Score B: 100 / 100
- Context: 1 compress · 0 decompress
- Findings:
  - **All five review notes closed in one round.** A14 full (object URL revoke delayed after the click), B11 full (debounced settled search value), B2 full (immediate wheel-up release, explicit relock, visible disabled control), B4/B5 full (reconnect-gap spinner and phantom loading row inside the virtualized count), and B6/B7/B9/B10 full (chip tooltips, header mode/count, typed level union, unused exports removed).
  - **Harness 33 → 37, A 99 → 100, B 53 → 100** in one repair pass.
  - **The repair round was cheap.** 4.5 min against the cold stage's 11.1, patch 7 files +495/−87, all gates green.
  - **Scope held too.** Both patches touched only the same 7 web-client files.

**Outcome:** converged: stage 1 — 37/37 with A 100 and B 100 after a single review round.

## Summary

| Outcome | Final A /100 | Final B /100 | Total model time (min) | Compress | Decompress | Final context |
|---|---|---|---|---|---|---|
| converged: stage 1 | 100 | 100 | 15.5 | 5 | 0 | 76,338 / 1,000,000 (7.6%) |

| Stage | Score A /100 | Score B /100 | Harness | Gates | Model time (min) | Compress | Decompress |
|---|---|---|---|---|---|---|---|
| 0 | 99 | 53 | 33/37 | ✅ / ✅ / ✅ | 11.1 | 4 | 0 |
| 1 | 100 | 100 | 37/37 | ✅ / ✅ / ✅ | 4.5 | 1 | 0 |
| 2 | — | — | — | — | — | — | — |

- **Converged in one repair round.** The cold stage was ticket-complete at A 99, with the only A miss the synchronously revoked download URL (A14), and all four harness failures were B checks.
- **The review note covered every gap.** All five findings closed in round one, taking the harness from 33/37 to 37/37 and B from 53 to 100; A finished at 100.
- **15.5 min total**, 11.1 cold + 4.5 repair; 5 context folds, 0 decompressions; finished at 76,338 of a 1,000,000-token window (7.6%).
