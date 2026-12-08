<!-- Model-card template. Copy to models/<rig>/<model>.md and fill the placeholders. Keep the section order; if a section has no data, keep its heading and mark it ("not yet run" / "not applicable") rather than deleting it - the Notes heading is the exception: omit it when there is nothing model-specific to note.

Audience: someone who wants to pick a config and replicate it in one glance. Rule of thumb - a fact belongs here only if it is specific to THIS model/config. Global protocol -> methodology.md §Measurement methods. Prompt texts -> test-prompts.md. Both are linked once, at the top; a card never restates them.

Benchmark sections are heading + table only: no intro line, no closing comparison, no repeated protocol. Engine internals and build steps go to the private llm-workspace repo, not here.

Timing rows add `temperature: 0` only; reasoning effort and the rest of sampling stay at the served/config value.

Public file: no host / ssh / docker / absolute-path ops info. Use <models>/ style placeholders. Name engines explicitly ("moe-cache fork", "stock"), never "both". -->

# <Model> (Rig N) - recommended configs

Updated: <YYYY-MM-DD> · [methodology](../../methodology.md)

`<quant(s)>` (`<arch>`, native ctx <n>, <embedded MTP head | no MTP>). Model cards: [<org>/<repo>](https://huggingface.co/<org>/<repo>) (`<quant>`).

## Recommended configs

<!-- One row per recommended, usable config - the headline answer. "Config" is the quant/quant+ctx. Notes carry only a reader-facing caveat (ctx limit, drafter, a memory floor that must fit); benchmark plumbing (cache slots, hit rates, prompt-cache, pass counts) never goes on a card. Anything not recommended is not carried on the card. -->

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <quant> | <ctx> | <engine> | <MTP / DFlash2 / off> | <prefill> | **<decode>** | <VRAM> MiB | <cache N, `-b/-ub N`> |

## Configs

<!-- One subsection per row above. Give only the replication-critical caveats (a flag that must match, a YaRN rule). No rationale essays. -->

### <quant> <ctx label> - <engine>, <one-line summary>

    llama-server --port PORT \
      -m <models>/<file>.gguf \
      --ctx-size <ctx> -ngl all -fit off \
      <cache / engine flags> \
      --cache-type-k q8_0 --cache-type-v q8_0 --flash-attn on \
      --load-mode none --no-mmproj-offload --threads <n> --parallel 1 \
      <drafter flags; omit the line when there is no drafter> \
      -b <b> -ub <ub> \
      --temp <t> --top-p <p> --top-k <k> --min-p <m> --presence-penalty <pp> --repeat-penalty <rp>

## Notes

<!-- Only model-specific caveats a replicator must know (a flag that must match, an issues.md link, a non-obvious limit that would break or surprise a replication). Do not explain why a value was chosen or how it compares to alternatives - that is tuning/comparison data and belongs in tuning.md. Drop global/protocol facts - they live in methodology.md. -->

- <quirk or caveat>

## Long-context refactor benchmark

<!-- Keep this heading even before the runs exist (mark "not yet run"). The ~60K and ~120K tasks are described in test-prompts.md and run under the same protocol as the rows above. Every window is checked on the ~60K prompt; a window above 140k is additionally checked on the ~120K prompt - the one that exercises that window's prompt-side buffers. One row per prompt size run. Table only - no description line, no closing comparison. A Notes column is optional; if used it carries only what changes what the reader can run or expect (ctx, drafter, memory floor) - never benchmark plumbing (cache slots or hit rates, prompt-cache, pass counts). -->

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <quant> | <ctx> | <engine> | <MTP / DFlash2 / off> | ~60K | <prefill> | **<decode>** | <VRAM> MiB | <reader-facing caveat, or blank> |
| <quant> | <ctx> | <engine> | <MTP / DFlash2 / off> | ~120K | <prefill> | **<decode>** | <VRAM> MiB | <reader-facing caveat, or blank> |
