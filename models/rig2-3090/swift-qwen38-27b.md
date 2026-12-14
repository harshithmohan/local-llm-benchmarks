# Swift-1.5-Qwen3.8-27B (Rig 2) - recommended configs

Updated: 2026-11-27 · [methodology](../../methodology.md)

`Swift-1.5-INT4`, the Swift-1.5 fine-tune of Qwen3.8-27B, served as `Swift-1.5-INT4-fast` on the [syv-ai/HyperQwen](https://github.com/syv-ai/HyperQwen) vLLM container. Model card: [ukisai/Swift-1.5-Qwen3.8-27b-INT4](https://huggingface.co/ukisai/Swift-1.5-Qwen3.8-27b-INT4). The base `W4A16-AutoRound-fast` quant is a separate model: [qwen38-27b.md](qwen38-27b.md).

Rig and setup: [../../rig2-3090.md](../../rig2-3090.md).

## Recommended configs

Two contexts: int8 KV at 167936 read by the pth-flash-attn kernel (4 chained MTP drafts, `PTH_FA=1`) for the fastest decode - the deployed profile since 2026-11-05, measured on this checkpoint below - and KVarN 4/2-bit KV at the native 262144 (3 chained drafts) for long requests.

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Swift-1.5-INT4-fast | 167936 | vLLM | on | 1741 | **115.1** | 21036 MiB | `PTH_FA=1` int8 KV; 4 drafts, `MAX_SEQS=4`; pool pinned 6.8 GB (173,207 tokens); `EMBED_UVA=1`; accept 52.9% - measured on this checkpoint 2026-11-27 |
| Swift-1.5-INT4-fast | 262144 | vLLM | on | 1703 | **90.8** | 21878 MiB | KVarN k4v2 KV, 3 drafts; pool pinned 5.3 GB; `KVARN_FP16_DEQUANT=1`; `EMBED_UVA=1`; accept 53.9% |

All rows are served with `INT8_ACT=int8`.

## Configs

### Swift-1.5-INT4-fast at 167936 - vLLM, int8 KV, 4 MTP drafts (deployed)

    docker run --gpus all --ipc host \
      --env-file <env> \
      -v <models>:/app/models \
      ghcr.io/syv-ai/hyperqwen:latest single

    # env: MODEL=Swift-1.5-INT4-fast  CTX=long  MAX_LEN=167936  GPU_UTIL=0.88
    #      DRAFT_TOKENS=4  MAX_SEQS=4  PTH_FA=1
    #      EXTRA_ARGS=--kv-cache-memory=6800000000
    #      INT8_ACT=int8  EMBED_UVA=1
    # sampling (model default, from generation_config.json): temperature 1.0, top_p 0.95, top_k 20

### Swift-1.5-INT4-fast at 262144 - vLLM, KVarN 4/2-bit KV, 3 MTP drafts

    docker run --gpus all --ipc host \
      --env-file <env> \
      -v <models>:/app/models \
      ghcr.io/syv-ai/hyperqwen:latest single

    # env: MODEL=Swift-1.5-INT4-fast  CTX=huge  MAX_LEN=262144  GPU_UTIL=0.88
    #      EXTRA_ARGS=--kv-cache-memory=5300000000
    #      INT8_ACT=int8  KVARN_FP16_DEQUANT=1  EMBED_UVA=1
    # sampling (model default, from generation_config.json): temperature 1.0, top_p 0.95, top_k 20

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Swift-1.5-INT4-fast | 167936 | vLLM | on | ~60K | 1268 | **92.2** | 21036 MiB | `PTH_FA=1` int8 KV; accept 49.7% |
| Swift-1.5-INT4-fast | 167936 | vLLM | on | ~120K | 965 | **78.5** | 21036 MiB | `PTH_FA=1` int8 KV; accept 48.8% |
| Swift-1.5-INT4-fast | 262144 | vLLM | on | ~60K | 1283 | **51.3** | 21878 MiB | KVarN k4v2 KV; accept 35.4% |
| Swift-1.5-INT4-fast | 262144 | vLLM | on | ~120K | 1018 | **45.9** | 21878 MiB | KVarN k4v2 KV; accept 50.1% |
