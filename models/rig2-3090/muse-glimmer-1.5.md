# Muse Glimmer 1.5 (Rig 2) - recommended configs

Updated: 2026-12-22 · [methodology](../../methodology.md)

`Q4_K` (`muse-glimmer` arch, native ctx 1048576, DFlash2 drafter). Model card: [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) (with `dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` and `mmproj-Muse-Glimmer-1.5-30B-INT4.gguf`). Served on [NevermindNilas/glimmer-turbo](https://github.com/NevermindNilas/glimmer-turbo).

Rig and setup: [../../rig2-3090.md](../../rig2-3090.md).

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Q4_K | 524288 | glimmer-turbo | DFlash2 | 1892 | **147.5** | 20540 MiB | q8_0 KV, `-b 1536 -ub 1536`, CPU vision encoder |

## Configs

### Q4_K 524288 - glimmer-turbo, DFlash2 drafter, q8_0 KV

    SPEC_TREE_N=32 SPEC_TREE_GROW=0.01,0.5,0.8,0.1 \
    llama-server --port PORT \
      -m <models>/Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
      --mmproj <models>/mmproj-Muse-Glimmer-1.5-30B-INT4.gguf \
      --model-draft <models>/dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
      --ctx-size 524288 -ngl 999 -ngld 999 -fit off \
      --cache-type-k q8_0 --cache-type-v q8_0 --flash-attn on \
      --no-mmproj-offload --threads 8 --parallel 1 \
      --spec-type draft-dflash --spec-draft-n-max 15 \
      -b 1536 -ub 1536 --jinja \
      --temp 1.0 --top-p 0.95 --top-k 64 --reasoning-effort xhigh

    # sampling (model default, pinned explicitly): temperature 1.0, top_p 0.95, top_k 64, reasoning_effort xhigh

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Q4_K | 524288 | glimmer-turbo | DFlash2 | ~60K | 1704 | **145.2** | 20544 MiB | |
| Q4_K | 524288 | glimmer-turbo | DFlash2 | ~120K | 1506 | **129.9** | 20544 MiB | |
