# Qwen4-35B-A3B (Rig 2) - recommended configs

Updated: 2026-12-17 · [methodology](../../methodology.md)

Two serving stacks: `UD-Q6_K_XL` (`qwen4exp_q4_lite`, native ctx 1,048,576, MTP) on [Strata](https://github.com/Niko1221/Strata), and `Qwen4-35B-A3B-HyperQwen` (`modelopt_mixed`, MTP) on the [syv-ai/HyperQwen](https://github.com/syv-ai/HyperQwen) vLLM container. UD-Q6_K_XL model card: [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (`UD-Q6_K_XL`, 2 shards); PLE table from the same repo's `engram/` folder, `Qwen4-35B-A3B-engram-Q8_0.gguf` (21,760,487,616 B), read straight from the file on this host. HyperQwen checkpoint: [syvai/Qwen4-35B-A3B-HyperQwen](https://huggingface.co/syvai/Qwen4-35B-A3B-HyperQwen) with its vision tower added.

## Recommended configs

| Config | ctx | engine | drafter | prefill t/s | decode t/s | VRAM | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q6_K_XL | 524288 | Strata | MTP | 5238 | **189.7** | 21356 MiB | `--kv int8`, `--kv-resident 16384`, `--prefill 4096`, `--vram-reserve-mib 2176`, CPU vision encoder |
| Qwen4-35B-A3B-HyperQwen | 262144 | vLLM | MTP | 6163 | **314.7** | 22170 MiB | `MODE=mtp`, `HOST_KV=3`, `MML=262144`, `KVM=650000000`, fp8 KV, `LOW_RAM=1`; prefix caching; vision tower CPU-offloaded (`--cpu-offload-gb 1 --cpu-offload-params visual`) |

## Configs

### UD-Q6_K_XL - Strata `q4_lite` shape engine, 524288

    {
      "exe": "<engine>/strata",
      "args": ["--pack", "<data>/packs/qwen4-35b-a3b-ud-q6_k_xl",
               "--native", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--native-dense-gguf", "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-trunk40.gguf",
               "--ple-gguf", "<models>/Qwen4-35B-A3B-engram-Q8_0.gguf",
               "--ple-io", "direct",
               "--expert-profile", "<data>/models/expert-profile-40x256.bin",
               "--expert-cache", "auto", "--prefill", "4096", "--vram-reserve-mib", "2176",
               "--kv", "int8", "--spec", "2",
               "--max-context", "524288", "--kv-resident", "16384",
               "--conversation-cache-mib", "2048", "--vision"],
      "cwd": "<engine>",
      "lib_dirs": ["<engine>"],
      "tokenizer": "<data>/packs/qwen4-35b-a3b-ud-q6_k_xl/tokenizer",
      "model_name": "qwen4-35b-a3b-ud-q6_k_xl",
      "arch": "qwen4exp_q4_lite",
      "effort": "high",
      "thinking": "on",
      "drafting": "off",
      "qwen4_mtp": "<data>/mtp/rt-qwen4",
      "qwen4_mtp_mode": "on",
      "qwen4_mtp_spec": 3,
      "vision": {"exe": "<engine>/strata-vision",
                 "mmproj": "<models>/mmproj-Qwen4-35B-A3B-BF16.gguf",
                 "model": "<models>/Qwen4-35B-A3B-UD-Q6_K_XL-00001-of-00002.gguf",
                 "gpu": false, "max_tokens": 4096, "min_tokens": 1024, "threads": 8},
      "answer_room": false,
      "sampling": {"temperature": 1.0, "top_p": 0.95, "top_k": 20,
                   "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0},
      "env": {"CUDA_DEVICE_ORDER": "PCI_BUS_ID", "STRATA_NO_ARENA_THP": "1"}
    }

`<engine>` is the `q4_lite` shape-engine directory from the installed Strata package, `<data>` is the Strata data root (the folder holding `packs/` and `mtp/`), and `<models>` is the llama-swap models folder. `qwen4_mtp` / `qwen4_mtp_mode` / `qwen4_mtp_spec` point at the MTP runtime; `drafting` stays `off` because the sidecar is configured by these keys.

Shard 1 (`-00001-of-00002.gguf`) is used only by the vision block and is not substituted for the text native.

### Qwen4-35B-A3B-HyperQwen - vLLM MTP, 262144, vision tower on CPU

    docker run --gpus all --ipc host \
      --env-file <env> \
      -e HOME=/cache \
      -v <models>:/models \
      -v <cache>:/cache \
      ghcr.io/syv-ai/hyperqwen-qwen4:latest serve \
      --max-num-batched-tokens 2048 \
      --enable-prefix-caching \
      --cpu-offload-gb 1 \
      --cpu-offload-params visual \
      --override-generation-config '{"temperature": 1.0, "top_p": 0.95, "top_k": 20, "min_p": 0.0, "presence_penalty": 0.0, "repetition_penalty": 1.0}'

    # env: MODE=mtp  MODEL=/models/Qwen4-35B-A3B-HyperQwen-vision
    #      HOST_KV=3  MML=262144  KVM=650000000  LOW_RAM=1
    #      VISION=1  VISION_IMAGES=1
    # sampling (model default, pinned explicitly): temperature 1.0, top_p 0.95, top_k 20

`MODEL` is the HyperQwen checkpoint with its vision tower added, under `<models>`; `<cache>` is the `/cache` mount. `HOST_KV=3` and `KVM=650000000` size the 262144-token KV split between host and card; `LOW_RAM=1` enables engram disk offload; `--cpu-offload-gb 1 --cpu-offload-params visual` keeps the 0.83 GiB vision tower in host RAM.

## Long-context refactor benchmark

| Config | ctx | engine | drafter | prompt | prefill t/s | decode t/s | VRAM |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~60K | 5074 | **185.8** | 21356 MiB |
| UD-Q6_K_XL | 524288 | Strata | MTP | ~120K | 4674 | **170.3** | 21356 MiB |
| Qwen4-35B-A3B-HyperQwen | 262144 | vLLM | MTP | ~60K | 6509 | **318.0** | 22202 MiB |
| Qwen4-35B-A3B-HyperQwen | 262144 | vLLM | MTP | ~120K | 5960 | **395.3** | 22270 MiB |
