# Next phase | AI inference benchmarking

**Status: proposed, no inference measurements yet.** The verified 19.18 GB/s result is a CUDA peer-copy measurement, not an NCCL or llama.cpp result.

First re-run the full post-reboot integrity check. Confirm the desired llama.cpp revision supports the chosen split modes and was built with NCCL where required; check that its CUDA runtime is compatible with the pinned driver. Record model hash, quantization, context length, prompt and generation lengths, batch sizes, GPU clocks and power limits, temperature, and software revisions. Keep the same model and settings across modes; use a dense model supported in tensor mode and fitting both cards.

| Trial | Split mode | Communication configuration |
|---|---|---|
| A | Layer | Existing/default transport |
| B | Tensor | NCCL with P2P disabled (`NCCL_P2P_DISABLE=1`) |
| C | Tensor | NCCL P2P enabled; `NCCL_P2P_LEVEL=PHB`; default read setting |
| D | Tensor | As C; additionally test `NCCL_P2P_READ_ENABLE=1` if supported by the installed NCCL version |

The PHB setting is appropriate to test for the observed topology. Read-mode benefits reported on other platforms are not assumed here. Validate the actual communication path with NCCL debug logs. Disabling NCCL P2P affects NCCL traffic, not necessarily every CUDA transfer in an application. For a true pre-patch baseline, use the supported fallback procedure only if the extra driver swap is justified and revalidate afterward.

Suggested sequence: warm-up, five measured runs per mode, prompt processing at 512 and 2048 tokens, generation at 128 tokens, then a representative long-context workload. Use the same compatible KV cache types and flash-attention settings for all comparable runs. Record median and range of prompt and generation tokens/s, wall time, peak VRAM per GPU, power and any driver errors. Compare NCCL all-reduce bandwidth separately using upstream nccl-tests. Check application outputs for correctness and re-run integrity checks after driver/kernel changes.

No predicted percentage improvement is recorded. Tensor splitting raises inter-GPU synchronization demand, so performance may improve or regress compared with layer splitting on PCIe Gen 3.
