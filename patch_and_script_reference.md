# Patch & Script Reference

Complete reference for all patches, build scripts, and deployment tools in the Endfield_FineWine project.

---

## Overview

This document provides a comprehensive reference for every patch and script in the repository, organized by component and purpose. It serves as the definitive lookup for developers, contributors, and advanced users who need to understand, modify, or extend the compatibility layer.

---

## Patch Inventory

### Patch Directory Structure

```text
patches/
├── x64/                    # x86_64 Wine patches (Rosetta 2 path)
│   ├── stage1-macos/       # Rosetta 2 signal handling fixes
│   ├── stage2-dwproton/    # dw-proton ACE anti-cheat patches
│   └── moltenvk/           # MoltenVK patches for Vulkan
├── ARM/                    # ARM64 CrossOver patches
│   ├── stage1-macos/       # ARM-specific fixes
│   └── winemac-shim/       # Runtime shim for winemac.so
├── dxmt/                   # DXMT (D3D11→Metal) patches
├── moltenvk/               # MoltenVK patches
├── fex/                    # FEX emulator patches
├── runtime/                # Wine runtime patches (FineWine standalone)
├── dxvk/                   # DXVK patches
├── mtld3d/                 # mtld3d (D3D9→Metal) patches
├── gldirect/               # GLDirect patches
├── kosmickrisp/            # KosmicKrisp (Mesa Vulkan on Metal) patches
├── vkd3d-proton/           # vkd3d-proton patches
└── spike-32bit/            # 32-bit support spike patches
```text

---

### x64/stage1-macos — Rosetta 2 Signal Handling Fixes

These are the **two novel Rosetta 2 bug fixes** that unblock the VMProtect/TenProtect protector and ACE anti-cheat.

| Patch | File | Purpose |
|-------|------|---------|
| `0001-ntdll-signal-x86_64-skip-0f1f-nop.patch` | `dlls/ntdll/unix/signal_x86_64.c` | **Bug 1:** Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on (`EXC_BAD_INSTRUCTION`). VMProtect emits these pervasively (100k+ per launch). |
| `0002-ntdll-signal-x86_64-privileged-instr.patch` | `dlls/ntdll/unix/signal_x86_64.c` | **Bug 2:** When Rosetta 2 raises an invalid-opcode fault for privileged instructions (e.g., `mov rbx, cr3`), deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. Matches Linux behavior; allows ACE's anti-VM check to pass. |

**Applied to:** CrossOver 26.3 Wine 11.0 source (`build/wine-src`)

**Verification:** Both fixes are in `segv_handler` (`TRAP_x86_PRIVINFLT` case) alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks.

---

### x64/stage2-dwproton — ACE Anti-Cheat Patches (from dw-proton)

Ported from [dw-proton](https://dawn.wine/dawn-winery/dwproton) commit `b816be489` (release `11.0-7`). These implement the kernel APIs and dispatcher spoofs that ACE requires.

#### em-backports (ntoskrnl.exe) — 17 Kernel Functions

| Patch | Function | Type | Notes |
|-------|----------|------|-------|
| `0001` | `KeAcquireGuardedMutex` | Implement | FASTCALL calling convention |
| `0002` | `KeReleaseGuardedMutex` | Implement | Non-blocking acquire via `InterlockedCompareExchange` |
| `0003` | `PsGetProcessSessionId` | Implement | |
| `0004` | `PsGetProcessCreateTimeQuadPart` | Implement | |
| `0005` | `PsGetThreadProcess` | Implement | |
| `0006` | `KeRegisterBugCheckCallback` | Stub | |
| `0007` | `KeRegisterBugCheckReasonCallback` | Stub | |
| `0008` | `KeDeregisterBugCheckReasonCallback` | Stub | |
| `0009` | `MmGetVirtualForPhysical` | Semi-stub | |
| `0010` | `PsGetProcessImageFileName` | Implement | WineHQ bug 59411 blocker |
| `0011` | `SeLocateProcessImageName` | Implement | |
| `0012` | `PsReferencePrimaryToken` | Implement | |
| `0013` | `PsGetContextThread` | Implement | No arch guard |
| `0014` | `create_process_object` fix | Fix | In `ntoskrnl.c` |
| `0015` | `SeLocateProcessImageName` follow-up | Fix | |
| `0016` | `KeCapturePersistentThreadState` | Stub | Wine 11.21 implements this upstream |
| `0017` | `MmGetPhysicalMemoryRanges` | Implement | |
| `0018` | `PsGetProcessPeb` | Implement | |

**Files modified:** `dlls/ntoskrnl.exe/{ntoskrnl.c, ntoskrnl.exe.spec, _private.h, sync.c}`

#### misc-dw — Dispatcher Spoof & Timing

| Patch | File | Purpose | Arch Guard |
|-------|------|---------|------------|
| `0002-int3-stub-spoof.patch` | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` `GetProcAddress` calls. Defeats tpshell (VMProtect/TenProtect) dispatcher probe. | `#ifdef __x86_64__` |
| `0003-int3-gate.patch` | `dlls/kernel32/module.c` | Gates int3 hack to `Endfield.exe` or `EM-Win64-Shipping.exe`; force-enable via `PROTON_ENABLE_INT3_HACK=1`. | `#ifdef __x86_64__` |
| `0004-ntdelayexecution-qpc.patch` | `dlls/ntdll/unix/sync.c` | Reimplements relative `NtDelayExecution` waits using `NtQueryPerformanceCounter` + busy `select()`. "Some applications are very timing sensitive." | Portable |
| `0005-wdfldr-stub.patch` | `dlls/wdfldr.sys/` | WDF loader stub for `ace-base.sys` binding | Portable |
| `0006-wdfldr-wdfversionbind.patch` | `dlls/wdfldr.sys/` | Semi-implements `WdfVersionBind` | Portable |
| `0007-wdfldr-table.patch` | `dlls/wdfldr.sys/` | Populates `WdfDriverMiniportUnload` table | Portable |
| `0008-kegetcurrentirql.patch` | `dlls/ntoskrnl.exe/` | Stubs `KeGetCurrentIrql` | Portable |
| `0009-win32u-mouse.patch` | `dlls/win32u/` | Fixes `NtUserEnableMouseInPointer` | Portable |
| `0010-kernelbase-versionservice.patch` | `dlls/kernelbase/` | Timing HACK for `VersionService.exe` (process-gated) | Portable |
| `0011-ntdll-av-unwind.patch` | `dlls/ntdll/` | Stops unwinding on access violation | Portable |
| `0012-winex11-overlay.patch` | `dlls/winex11.drv/` | Skips overlay windows (X11-only, macOS-irrelevant) | X11-only |

**Key files:** `dlls/kernel32/module.c` (int3 hack), `dlls/ntdll/unix/sync.c` (QPC timing)

---

### x64/moltenvk — MoltenVK Patches

| Patch | Purpose |
|-------|---------|
| `0001` | `VK_KHR_acceleration_structure` — Bottom/top-level AS builds, updates, refits, clone, compact, device addresses, host commands, serialization |
| `0002` | `VK_KHR_ray_query` — Ray queries in ordinary shaders |
| `0003` | `VK_KHR_ray_tracing_pipeline` — Merges pipeline shaders into one compute shader on ray queries (SPIRV-Cross patch included) |
| `0004` | DLSS as MetalFX — `MTLFXTemporalScaler` (SR) + `MTLFXFrameInterpolator` (FG) via `nvngx.dll` → MoltenVK command |
| `0005` | `VK_EXT_transform_feedback` — Geometry shader emulation |
| `0006` | MetalFX spatial upscaling of small swapchains |
| `0007` | Reports features DXVK needs (geometry shaders, cull distance, 64-bit floats, depth clamping) when `FINEWINE_DXVK_FEATURES=1` |
| `0008` | Shader compilation activity counter for overlay |
| `0009` | HDR swapchains get HDR10 metadata so macOS tone-maps them |

**Built via:** `scripts/build-moltenvk.sh` → `build/moltenvk-out-finewine/`

---

### dxmt — DXMT (D3D11→Metal) Patches

| Patch | Purpose |
|-------|---------|
| `0001` | DXMT's DXGI passes D3D12 swap chains to Wine's `winedxgi.dll` |
| `0002` | Adds D3D12/Vulkan NGX entry points to `nvngx.dll` |
| `0003` | `DXMT_METALFX_SPATIAL_SWAPCHAIN=1` — MetalFX spatial upscaling of whole output |
| `0004` | Automatic MetalFX spatial upscaling when game renders smaller than window |
| `0005` | Reports Apple GPU ("Apple M3", vendor `106b`) instead of NVIDIA 6800 |
| `0006` | DLSS through MetalFX — `DXMT_ENABLE_NVEXT=1` enables `nvngx.dll` |
| `0007` | Wine's DXGI built a second time as `winedxgi.dll` for D3D12 with DXMT |
| `0008` | 32-bit pointer conversion on DXMT's Mac side |
| `0009` | Reports AMD Radeon Pro 5300M to `StarRail.exe` (matches Genshin/ZZZ) |
| `0010` | Tessellation workload splitting (Siliconium) |
| `0011` | Three-float typed buffer view fix (Mortal Kombat 11 faces) |
| `0012` | Texture sample count fallback (Black Ops III) |
| `0013` | Render target larger than depth buffer (Black Ops III) |
| `0014` | God of War depth prepass fix (white specks) |
| `0015` | NGX resource-pointer conversion fix (DLSS black screen) — **upstream PR #235** |
| `0016` | Shader compilation activity counter for overlay |
| `0017` | `nvngx.dll` reports `FrameInterpolation.Available` |
| `0018` | HDR frames keep brightness; tone-mapped to screen (no dimming) |
| `0019` | Shader overlay ABI v1 (pipeline counters) |

**Built via:** `scripts/build-dxmt.sh` → `lib/dxmt/` in runtime

---

### fex — FEX Emulator Patches

| Patch | Purpose |
|-------|---------|
| `0001` | x18 register reads → thread-specific data slot 6 (TEB) |
| `0002` | Writable/executable memory for translation cache (MAP_JIT) |
| `0003` | Reads of `0x7ffe0000` (shared data page) by x64 programs |
| `0004` | ARM64EC `RtlWalkFrameChain` missing `!func` check (world-load crash fix) |
| `0005` | rpmalloc commits pages in 64 KB pieces as blocks handed out |
| `0006` | Call-return stacks commit on fault |
| `0007` | Compile buffers commit on fault |
| `0008` | Compact block records (`FEX_COMPACTBLOCKRECORDS=1`) — sorted arrays vs hash sets |
| `0009` | Thread churn fix: free lookup tables after removing from fault handler list |
| `0010` | Hide CPUID hypervisor bit and vendor leaf (`FEX_HIDEHYPERVISORBIT=1`) |
| `0011` | 32-bit program support (4 GB window at 1 TB) |
| `0012` | x87 slow path & segment descriptor table inside 32-bit window |
| `0013` | x64 SMC check handler marked as running inside emulator |
| `0014` | Traps cover whole 16K host pages (SMC granularity fix) |
| `0015` | CPUID leaf 0x40000000 answers zero when hypervisor bit hidden |
| `0016` | Debug registers match Windows (copy protection) |

**Built via:** `scripts/build-fex.sh` → `lib/wine/aarch64-unix/xtajit64.dll` + `xtajit.dll` (WOW64)

---

### runtime/ — FineWine Standalone Runtime Patches

These patches apply to the **FineWine standalone app's Wine runtime** (not CrossOver). They add macOS integration features.

| Patch | Capability | Purpose |
|-------|------------|---------|
| `0001` | `msync` | MSync (Mach semaphore sync) |
| `0002` | — | ARM64: run without x18 or low memory (TEB in slot 6, shared page at `0x17ffe0000`) |
| `0003` | — | Writable/executable pages for generated code (fault-driven toggle) |
| `0004` | — | x64 programs read shared page at `0x7ffe0000` |
| `0005` | — | x18 repair in fault handler (third-party ARM64 code) |
| `0006` | — | DXMT DLL path via `WINEDLLPATH` |
| `0007` | — | Wine's DXGI built as `winedxgi.dll` for D3D12 with DXMT |
| `0008` | `gpuIdentity` | Reports Apple GPU (vendor `106b`) |
| `0009` | — | vkd3d private GUIDs for DLSS on D3D12 |
| `0010` | — | DXMT DXGI passes D3D12 to `winedxgi.dll` |
| `0011` | `gameMode` | Game loader bundle (`FineWine Game.app`) |
| `0012` | `fullScreenModes` | Full-screen Space, borderless window, exclusive |
| `0013` | — | Prefix alive marker (`.finewine-alive`) for shutdown |
| `0014` | — | VC++/DirectX redist stand-in (32-bit) |
| `0015` | — | Chromium draws in software (launcher fix) |
| `
