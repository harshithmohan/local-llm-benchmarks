# Qwen3.8-27B (Rig 2) - recommended configs

Updated: 2026-11-27 · [methodology](../../methodology.md)

`W4A16-AutoRound-fast` of Qwen3.8-27B, served on the [syv-ai/HyperQwen](https://github.com/syv-ai/HyperQwen) vLLM container. Model card: [dbirks/Qwen3.8-27B-W4A16-AutoRound](https://huggingface.co/dbirks/Qwen3.8-27B-W4A16-AutoRound). The Swift-1.5 fine-tune is a separate model: [swift-qwen38-27b.md](swift-qwen38-27b.md).

Rig and setup: [../../rig2-3090.md](../../rig2-3090.md).

## Recommended configs

Two contexts: int8 KV at 167936 read by the pth-flash-attn kernel (4 chained MTP drafts) for the fastest decode - the deployed profile since 2026-11-05 - and KVarN 4/2-bit KV at the native 262144 (3 chained drafts) for long requests.

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| W4A16-AutoRound-fast | 167936 | vLLM | on | 1769 | **131.8** | 21216 MiB | `PTH_FA=1` int8 KV on the pth-flash-attn kernel; 4 drafts, `MAX_SEQS=4`; pool pinned 6.8 GB (173,207 tokens); `EMBED_UVA=1`; accept 61.1% |
| W4A16-AutoRound-fast | 262144 | vLLM | on | 1705 | **88.1** | 22018 MiB | KVarN k4v2 KV, 3 drafts; pool pinned 5.3 GB; `KVARN_FP16_DEQUANT=1`; `EMBED_UVA=1`; accept 50.1% |

All rows are served with `INT8_ACT=int8`.

## Configs

### W4A16-AutoRound-fast at 167936 - vLLM, int8 KV, 4 MTP drafts (deployed)

    docker run --gpus all --ipc host \
      --env-file <env> \
      -v <models>:/app/models \
      ghcr.io/syv-ai/hyperqwen:latest single

    # env: CTX=long  MAX_LEN=167936  GPU_UTIL=0.88
    #      DRAFT_TOKENS=4  MAX_SEQS=4  PTH_FA=1
    #      EXTRA_ARGS=--kv-cache-memory=6800000000
    #      INT8_ACT=int8  EMBED_UVA=1
    # sampling (model default, from generation_config.json): temperature 1.0, top_p 0.95, top_k 20

### W4A16-AutoRound-fast at 262144 - vLLM, KVarN 4/2-bit KV, 3 MTP drafts

    docker run --gpus all --ipc host \
      --env-file <env> \
      -v <models>:/app/models \
      ghcr.io/syv-ai/hyperqwen:latest single

    # env: CTX=huge  MAX_LEN=262144  GPU_UTIL=0.88
    #      EXTRA_ARGS=--kv-cache-memory=5300000000
    #      INT8_ACT=int8  KVARN_FP16_DEQUANT=1  EMBED_UVA=1
    # sampling (model default, from generation_config.json): temperature 1.0, top_p 0.95, top_k 20

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| W4A16-AutoRound-fast | 167936 | vLLM | on | ~60K | 1287 | **131.9** | 21216 MiB | `PTH_FA=1` int8 KV; accept 78.0% |
| W4A16-AutoRound-fast | 167936 | vLLM | on | ~120K | 978 | **71.0** | 21216 MiB | `PTH_FA=1` int8 KV; accept 40.5% |
| W4A16-AutoRound-fast | 262144 | vLLM | on | ~60K | 1307 | **73.8** | 22018 MiB | KVarN k4v2 KV; accept 64.2% |
| W4A16-AutoRound-fast | 262144 | vLLM | on | ~120K | 1013 | **45.4** | 22018 MiB | KVarN k4v2 KV; accept 48.6% |
