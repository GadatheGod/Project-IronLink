# Project IronLink

**Reviving a legacy HP Z640 for multi-GPU AI: verified PCIe peer-to-peer communication on dual RTX 3090s without NVLink.**

![Platform](https://img.shields.io/badge/platform-HP%20Z640-334155) ![GPU](https://img.shields.io/badge/GPU-2%C3%97%20RTX%203090-76B900) ![Integrity](https://img.shields.io/badge/integrity-264%2F264%20PASS-15803d) ![PCIe](https://img.shields.io/badge/PCIe%20P2P-19.18%20GB%2Fs-15803d)

**Case study date:** 3 December 2026 · **Status:** persistent driver verified after reboot; exhaustive integrity test passed during trial loading. This is an independent, single-machine experiment, not an HP or NVIDIA supported configuration.

## Disclaimer — Read before attempting

> [!WARNING]
> This independent experimental case study is provided for educational and informational purposes only, **AS IS**, without express or implied warranties of any kind, including fitness for a particular purpose, accuracy, reliability or compatibility. It is not an official HP, NVIDIA or Ubuntu procedure and is not endorsed by those organizations.
>
> Modifying BIOS/UEFI firmware, SPI flash protections, hardware jumpers, PCIe settings, boot configuration or GPU kernel drivers can permanently brick a motherboard, prevent booting, destabilize the system, corrupt data, weaken security, damage hardware or affect warranty and vendor support. Disabling IOMMU or Secure Boot and holding driver packages can increase security exposure. Results from this specific workstation do not guarantee success elsewhere.
>
> **Proceed entirely at your own risk.** Independently verify all instructions, hardware revisions, firmware images and software versions. Make tested offline backups, ensure a viable external SPI recovery method and a known-good boot configuration, and do not use an experimental setup for critical workloads without independent validation. A successful capability check is not proof of data integrity.
>
> To the maximum extent permitted by applicable law, the repository owner, authors and contributors disclaim liability for losses, damage, data corruption, downtime, warranty consequences or other claims arising from use, misuse or reliance on this material. Nothing in this notice excludes liability that cannot lawfully be excluded.
>
> Third-party projects and trademarks belong to their respective owners. Their own licenses and terms apply. This repository documents an integration experiment; it does not claim ownership of upstream firmware modifications or driver patches.

## Executive summary

The objective was to make two 24 GiB RTX 3090 cards communicate directly over PCIe on an existing HP Z640, avoiding a rigid NVLink bridge and new hardware expenditure. The original system could run multi-GPU AI workloads, but NVIDIA's P2P queries rejected direct peer access. The firmware provided only 256 MiB BAR1 per GPU, and the stock driver also restricted P2P.

The successful solution combined a machine-specific UEFI modification, 32 GiB BAR1 apertures on both cards, an existing IOMMU-off configuration, an exact-version NVIDIA open-driver upgrade and a community dynamic-BAR1 P2P patch. A GCC/Clang split build resolved a compiler incompatibility with XanMod. Actual peer transfers passed byte-content verification, and the patched modules were subsequently installed persistently with the stock DKMS modules retained for fallback.

## Measured outcomes

| Metric | Before | After |
|---|---|---|
| GPU BAR1 aperture | 256 MiB each | 32 GiB each (128×) |
| PCIe peer read/write | CNS; later GNS on stock 615 | OK both directions |
| GPU 0 → GPU 1 bandwidth | Not measured | 10.24 GB/s |
| GPU 1 → GPU 0 bandwidth | Not measured | 10.17 GB/s |
| Simultaneous bidirectional bandwidth | Not measured | **19.18 GB/s** |
| Integrity cases | Not run | **264/264 passed** |
| Verified transfers | Not run | 2,112 |
| Aggregate copied volume | Not run | 1,403.6 GiB (~1.37 TiB) |
| Largest test allocation | Not run | 4 GiB |
| Persistence | Not applicable | Patched modules verified after reboot |
| Additional hardware expenditure | — | ₹0 for this experiment (existing workstation/GPUs) |

The bandwidth is measured decimal GB/s from `cudaMemcpyPeerAsync`, using 256 MiB transfers × 20 with content checking. It is **not** an NCCL all-reduce result or a tokens-per-second benchmark. PCIe 3.0 x16 has a theoretical link rate of about 15.75 GB/s per direction after encoding overhead, before transaction overhead. The observed aggregate result is approximately 61% of the nominal 31.5 GB/s full-duplex link rate; the root complex may impose additional limits.

## Architecture

```mermaid
flowchart LR
    A[RTX 3090 A<br/>24 GiB VRAM<br/>32 GiB BAR1] <-->|PCIe 3.0 x16| R[CPU root complex<br/>Xeon E5-2680 v4]
    R <-->|PCIe 3.0 x16| B[RTX 3090 B<br/>24 GiB VRAM<br/>32 GiB BAR1]
    A <-.->|Logical peer reads and writes| B
```

The dashed connection represents logical P2P, not a physical bridge. Direct peer transactions traverse the PCIe fabric without host-RAM staging for the tested peer operations. The 64 GiB total BAR aperture is address space, **not** additional VRAM or RAM, and P2P does not automatically turn the two cards into a single 48 GiB CUDA device.

## Tested platform

| Component | Configuration |
|---|---|
| Workstation | HP Z640, board 212A rev 1.01 (reported) |
| CPU / chipset | Xeon E5-2680 v4 / Intel C610-X99 (Wellsburg) |
| RAM | 64 GB (reported) |
| GPUs | 2 × ASUS Turbo GeForce RTX 3090, GA102, 24 GiB each |
| PCIe | Separate CPU root ports, 02:00.0 and 03:00.0; Gen 3 x16 capability; PHB topology |
| OS / kernel | Ubuntu 26.04; `7.2.1-x64v2-xanmod1` |
| Firmware | HP M60 v02.62 → v02.61 → machine-specific modified v02.61 |
| NVIDIA | 595.112.07 open → 615.71.09 open → patched 615.71.09 |
| Compiler | GCC 15 for core; Clang/LLD 21.1.8 for Linux kernel interface |
| CUDA | Toolkit 12.8 and 13.5 installed; final driver reports CUDA UMD 13.4 |
| NCCL | 2.32.7 (reported installed; not benchmarked) |
| IOMMU / Secure Boot | Off / disabled in tested configuration |
| Boot image | initramfs-tools; stock NVIDIA modules excluded from early boot |
| Patch revision | `13533a2e3beb2bfed640f3552d5072f81fe37319` |

## Why it was difficult

1. The small BAR1 aperture prevented the selected full-aperture dynamic-BAR1 approach from satisfying its memory-mapping prerequisite.
2. Firmware descriptor permissions, PR0 protection and SMM write protection complicated BIOS modification. They were addressed separately; successful probing alone was not treated as flash verification.
3. Even after allocating 32 GiB per card, the stock NVIDIA driver still reported P2P as unsupported.
4. GCC could not compile the Clang-built XanMod kernel interface; using Clang for everything exposed an atomic-pointer compilation error in the patched core. Building the two parts separately solved both errors without editing the patch.
5. The desktop and LACT held GPU device handles during the trial driver swap. SSH allowed the graphical session to be stopped safely for the swap.
6. Stock NVIDIA modules in initramfs could bypass the persistent module-selection override; the early-boot inclusion hook was disabled for the tested system.

## Documentation

- [Engineering case study and reproducibility notes](docs/case-study.md): chronology, observed errors, build commands, integrity gate, persistent installation and recovery.
- [Selected test evidence](evidence/verification.txt): sanitized excerpts from the operator's terminal output.
- [Benchmark results](evidence/benchmark.csv): machine-readable measured results.
- [Next-phase benchmark plan](docs/ai-benchmark-plan.md): proposed controlled NCCL and llama.cpp comparisons, not claimed results.

## Credits and references

This case study documents integration and troubleshooting, not authorship of the upstream firmware or driver patches.

- [bibikalka1 — HP Z440/Z640/Z840 BIOS modification](https://github.com/bibikalka1/HP_Z440_Z640_Z840_BIOS_mod)
- [xCuri0 — ReBarUEFI](https://github.com/xCuri0/ReBarUEFI)
- [Cinderella-Man — geforce-dynbar1-p2p](https://github.com/Cinderella-Man/geforce-dynbar1-p2p/tree/13533a2e3beb2bfed640f3552d5072f81fe37319)
- [Cinderella-Man — P2P setup guide](https://github.com/Cinderella-Man/how-to-enable-p2p-on-nvidia-gpus/blob/main/docs/procedure.md)
- [flashrom](https://flashrom.org/), [NVIDIA open kernel modules](https://github.com/NVIDIA/open-gpu-kernel-modules), [Linux LLVM build guide](https://docs.kernel.org/kbuild/llvm.html)
- [NCCL documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/), [llama.cpp](https://github.com/ggml-org/llama.cpp)

## Scope, safety and limitations

This is a retrospective engineering record, **not a universal flash-ready recipe**. Firmware modification can permanently prevent POST; use independently verified backups and an external recovery programmer before attempting it. No BIOS image, machine-specific identifiers, complete private logs, firmware keys or upstream binaries are distributed here. Secure Boot and IOMMU were disabled in the experiment, and version holds delay driver security updates. The kernel/driver combination is deliberately version-specific. A new kernel or driver requires a compatible rebuild and renewed integrity testing. The post-reboot setup check passed but explicitly did not move data; a second full post-reboot integrity run is still outstanding in the supplied record. No AI inference speedup, reliability across other boards or universal P2P support is claimed.
