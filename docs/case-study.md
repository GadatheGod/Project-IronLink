# Engineering case study | Project IronLink

**Test date:** 3 December 2026. Evidence is from the workstation operator's terminal outputs and troubleshooting conversation, not an independent lab replication. Earlier firmware details are recorded from the session's troubleshooting history. The full raw compatibility report remains on the workstation.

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

## 1. Objective and acceptance criteria

Enable direct CUDA GPU-to-GPU reads and writes on two RTX 3090s without NVLink, preserve normal graphical operation, verify data rather than trusting capability flags, and persist the working driver. The eventual AI goal is to improve multi-GPU inference; no speedup is asserted until comparable inference benchmarks exist.

## 2. Root-cause isolation

The original cards were on CPU root ports with PHB topology. The first diagnostics showed `CNS` (chipset not supported) for read and write. Disabling IOMMU did not resolve that status. The original firmware high MMIO window was reported as 2 GiB with 256 MiB BAR1 on each card. Switching the BIOS PCIe MMIO assignment mode to 64-bit was not sufficient by itself. The selected driver patch requires BAR1 at least as large as each GPU's VRAM. As BAR sizes are powers of two, 24 GiB VRAM requires a 32 GiB aperture for this method.

The two obstacles were independent: firmware address allocation and stock-driver P2P policy. The final results confirm both needed to be addressed on this system. The `CNS` code alone did not prove that the chipset was physically unable to route peer traffic.

## 3. Firmware engineering

The stock M60 v02.62 firmware was backed up and the system downgraded to the official v02.61 image. The 16 MiB Winbond W25Q128.V SPI flash was read repeatedly using flashrom 1.6.0. The modification was based on the upstream HP Z workstation BIOS modification project's v03 script and a matching reference image. Machine-specific firmware was retained where outside the intended patch ranges; no modified firmware is redistributed.

The observed protection sequence was:

| Stage | Observation |
|---|---|
| E1 ME Flash Override | Descriptor master-section restrictions lifted; PR0 and SMM remained |
| S3 deep suspend/resume | SMM write warning disappeared; PR0 remained |
| E14 boot-block configuration | PR0 warning disappeared after moving the E49 password jumper as documented for the board |
| Another S3 cycle | Neither SMM nor PR0 warning was reported; SPI configuration registers still reported locked |

These observations are specific to this board. They are not instructions to move unidentified jumpers. Disconnect **all** power sources before physical changes, identify the actual board revision and consult the upstream guide and official service documentation. A warning disappearing does not guarantee that a write is safe or that the modified firmware boots.

### Local integrity controls

The initial and fresh backups, and candidate, were each 16,777,216 bytes. The fresh backup differed from the earlier v02.61 dump in 24,810 bytes, but the validation script showed zero changes inside all seven intended patch ranges. The final image was based on the fresh backup with the candidate ranges merged. This comparison tests consistency, not executable correctness.

For context, the observed BIOS-region write procedure used `flashrom -p internal -c W25Q128.V --ifd -i bios -w <machine-specific-image>`; the subsequent separate `-v` verification returned `VERIFIED`. This is recorded for traceability, **not provided as a command to run on another machine**. The experiment proceeded without an external SPI programmer, a significant recovery risk that should not be repeated. The actual write log and full binary contents are not included in this public record. The verified flash, successful POST and later BAR size changes are the evidence of the outcome.

After shutdown and restoration of jumpers, the modified v02.61 BIOS successfully POSTed. ReBarState was compiled with CMake and used to set an EFI variable. The first test used one GPU to reduce resource demand. Observed BAR1 progression was 256 MiB → 512 MiB (value 9) → 1 GiB (10) → 32 GiB (15). Intermediate 2–16 GiB sizes were not tested. The 32 GiB jump was an accepted risk, not recommended as a default. After reconnecting the second GPU, both reported 32 GiB simultaneously. No further BIOS flash was needed.

## 4. Driver prerequisites and exact version

The upstream `which-setup.py` checker recognized both cards as Ampere 8.6, CPU-connected PCIe 3.0 x16, IOMMU off, and full BAR1. Stock 595.112.07 returned CNS; stock 615.71.09 returned GNS (GPU not supported). This change in reported reason did not itself enable peer access.

APT defaulted to 615.78.08, but the tested patch revision required matching 615.71.09 userspace and kernel modules. A version-specific pin was used in `/etc/apt/preferences.d/nvidia-p2p-615`:

```text
Package: nvidia-* libnvidia-* xserver-xorg-video-nvidia-*
Pin: version 615.71.09-0ubuntu0.26.04.2
Pin-Priority: 1001
```

An APT simulation confirmed all 21 new NVIDIA packages selected the desired version; only the old 595 driver stack was removed. Secure Boot was disabled. DKMS built stock 615.71.09 for XanMod and both installed generic kernels. The separate `gpu_unlock` module was retained. Package versions and availability are time-dependent; do not copy a stale pin onto a different distribution without checking.

## 5. Compiler failure and successful mixed build

The target kernel was built with Debian Clang/LLD 21.1.8; Ubuntu Clang/LLD 21.1.8 was installed. A default GCC build failed in the Linux interface with:

```text
cc: error: unrecognized command-line option '-mstack-alignment=8'
cc: error: unrecognized command-line option '-mretpoline-external-thunk'
```

A full LLVM build then failed in `virt_mem_allocator_gh100.c` at `portAtomicIncrementS32(&nv_dynbar1_rm_p2p_refused)` because the C11 Clang atomic builtin expected an atomic-qualified pointer. Rather than editing the atomic code or bypassing compiler diagnostics, the core was built with GCC and the Linux interface with Clang. This is the key reproducibility contribution of this case study.

The following build commands worked at the tested revision (they compile local files, not install modules):

```bash
git clone https://github.com/Cinderella-Man/geforce-dynbar1-p2p.git
cd geforce-dynbar1-p2p
git checkout 13533a2e3beb2bfed640f3552d5072f81fe37319
# Requires matching kernel headers, GCC/G++, binutils, Clang/LLVM 21 and build dependencies.
make clean LLVM=1 CC=clang-21
make -j"$(nproc)" CC=gcc CXX=g++ LD=ld AR=ar OBJCOPY=objcopy \
  kernel-open/nvidia/nv-kernel.o_binary \
  kernel-open/nvidia-modeset/nv-modeset-kernel.o_binary > build_core.log 2>&1
# Check the exit status before continuing.
make -C kernel-open modules -j"$(nproc)" LLVM=1 CC=clang-21 LD=ld.lld \
  AR=llvm-ar NM=llvm-nm OBJDUMP=llvm-objdump OBJCOPY=llvm-objcopy \
  STRIP=llvm-strip > build_kernel.log 2>&1
# Verify successful exit and all five artifacts.
for f in kernel-open/*.ko; do
  modinfo "$f" | grep -E '^(version|vermagic):'
done
(cd kernel-open && sha256sum nvidia*.ko > SHA256SUMS)
```

Both compilation steps exited 0. BTF was skipped because vmlinux was unavailable; this did not block the test. All five modules reported 615.71.09 and `7.2.1-x64v2-xanmod1 SMP preempt mod_unload`.

## 6. Live trial before persistence

Follow the upstream procedure for live loading and inspect its scripts at the pinned revision. The local `contrib/config.sh` identified the two GPU BDFs and absolute `kernel-open` build directory. The tested per-device configuration was:

```text
# /etc/modprobe.d/zz-geforce-bar1-resize.conf
options nvidia NVreg_RegistryDwordsPerDevice="pci=0000:02:00.0;RMForceStaticBar1=0;pci=0000:03:00.0;RMForceStaticBar1=0;"
```

SSH from a separate device was used to maintain access while stopping the display manager. The stock driver automatic reload mechanisms were temporarily managed according to the upstream guide, including the persistence service and udev override. LACT (`lactd`) was the final process holding both GPU nodes; stopping it released those handles. It may temporarily reset applied fan/power settings, so monitor temperature and power during any test. Do not force-unload in-use modules.

The test used `sudo env P2P_ENABLE=1 contrib/p2p-load.sh --dry-run` followed by `--yes` after the preview. Both peer matrices reported OK. GNOME was restored with `sudo systemctl start display-manager`; P2P still reported OK. The important integrity gate was `sudo contrib/p2p-check.sh --integrity`.

## 7. Validation results

The integrity test exercised 264 cases, 2,112 transfers, both directions, varied patterns, offsets and allocations up to 4 GiB. It reported 1,403.6 GiB copied, including push, pull, store and load checks, and ended `ALL PASS`. One pair was tested, none skipped. Copy bandwidth with contents checked was 10.24 GB/s A→B, 10.17 GB/s B→A and 19.18 GB/s bidirectional. See the [sanitized evidence](../evidence/verification.txt).

This is stronger evidence than `nvidia-smi` capability flags alone; it remains a finite test rather than a guarantee of all future workloads.

## 8. Persistent installation and boot issue

`lsinitramfs` initially showed five stock NVIDIA DKMS modules in the boot image. The OS used initramfs-tools, not Dracut. The existing boot image was backed up; the executable bit on `/usr/share/initramfs-tools/hooks/framebuffer-nvidia` was disabled if present, and `update-initramfs -u -k "$(uname -r)"` regenerated the boot image. The `gpu_unlock.ko` remained included. The installer preflight then passed the early-boot check. Package upgrades may restore the hook; this is a local workaround, not a general distribution recommendation.

The upstream dry-run checked the exact versions, hashes, GSP firmware and fallback. All matching NVIDIA 615 packages were held, as recommended by the installer, to prevent userspace/kernel version mismatches. The final installer used `contrib/p2p-install.sh --yes` and installed into `updates/p2p/`, preserving stock `updates/dkms/`. A kernel-specific `depmod` override selects the patched modules. The installer supplied `NVreg_EnableResizableBar=0` and `uvm_disable_hmm=1` as driver parameters. The first does not disable the PCIe BAR1 firmware allocation: the final checker still observed 32 GiB per device. Temporary service/udev changes were to be restored; the record confirms the final desktop and driver operation, not each cleanup command individually.

After reboot, the checker verified the patched module paths and module resolution, both BAR1 apertures, both P2P matrices and zero Xid, AER, DMAR or initialization-failure lines in the current boot log. Dynamic BAR1 refusal and gate-trip counters were zero. It ended `SETUP OK, DATA NOT CHECKED` because this was a configuration check. The earlier exhaustive integrity pass is valid trial evidence; repeat `--integrity` after reboot before treating the persistent installation as fully requalified.

## 9. Recovery and ongoing maintenance

- Keep original machine-specific SPI dumps on independent media; do not publish them. BIOS failures may need external SPI recovery even if flashrom verification passed.
- Preserve a known-working boot entry and initramfs backup. SSH is useful for display-only failure, but cannot recover failed POST or a kernel hang.
- For driver rollback, inspect and use the upstream `contrib/p2p-fallback.sh --dry-run` / `--yes` procedure at the tested revision. Verify stock module resolution before reboot. Restore the original framebuffer hook permissions and rebuild initramfs if reverting the early-boot workaround. Do not delete preexisting local udev overrides.
- The pinned and held driver packages forego newer security fixes. Plan an upgrade window, release holds/pins only as part of a coordinated driver migration, rebuild for the target kernel, and repeat byte-integrity testing. The experiment disabled IOMMU and Secure Boot; consider their security implications before use in a shared or production system.
- This configuration does not require an NVLink bridge, but it is not bandwidth-equivalent to NVLink. Neither 64 GiB of address aperture nor 48 GiB of distributed VRAM should be advertised as a single unified GPU allocation.

## 10. Conclusion

The machine progressed from unsupported peer communication to a verified working CUDA peer path, with persistent module selection after reboot. The mixed compiler build and initramfs-tools workaround are especially useful to other operators on Clang-built kernels. The next experiment is a controlled NCCL and llama.cpp benchmark, not a further firmware modification.
