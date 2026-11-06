# Executive Summary

## Project History — Endfield_FineWine

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay. This document provides the executive summary of the project history, key milestones, and technical achievements.

---

## 1. Project Overview

### 1.1 What Is Endfield_FineWine?

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It enables **Arknights: Endfield** to run on Apple Silicon Macs through a **custom-patched CrossOver Wine**.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### 1.2 The Problem

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup, plus the full engineering write-up of how it was found.

### 1.3 Scope & Ethics

- **Compatibility work** (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention.
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. Key Milestones

### 2.1 Research Phase (July 2026)

| Milestone | Description | Status |
|---|---|---|
| **M0 — Environment Inventory** | Established the working environment: Apple M3, macOS 26.5.2, CrossOver 26.3.0 + 27.0 Preview, x86_64/Rosetta 2 | ✅ Done |
| **M1 — Capture the Real Failure Signature** | Discovered the actual blocker: a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll` (repeated execute-`c0000005` → colliding unwind → stack overflow), before ACE even loads | ✅ Done |
| **M1b — Launcher Path Verification** | Confirmed the same failure occurs through the Gryphline launcher path, not just direct `Endfield.exe` launch | ✅ Done |
| **M3 — Linux Baseline + Patch Bisect** | Identified the dw-proton patch set that makes Endfield launch on Linux: commit `b816be489` ("4 misc patches") | ✅ Done |

### 2.2 Implementation Phase (July–September 2026)

| Milestone | Description | Status |
|---|---|---|
| **Stage 1 — Rosetta 2 Bug Fixes** | Two novel discoveries in `signal_x86_64.c`: (1) `0F 1F` multi-byte NOP skip, (2) privileged instruction (`mov cr3`) classification fix | ✅ Solved |
| **Stage 2 — dw-proton ACE Patches Port** | Ported 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops from dw-proton | ✅ Done |
| **Stage 3 — Module Swap & Deployment** | Built minimal 64-bit-only Wine and swapped only 3 core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into CrossOver | ✅ Done |
| **Graphics Translation** | DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering | ✅ Working |

### 2.3 Working Solution (September 2026)

**2026-07-14: Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, to the login screen.**

This was universally considered impossible (CodeWeavers rated it "Installs, Will Not Run"; the community consensus was that CrossOver + Endfield could not work). It works.

---

## 3. The Two Novel Discoveries

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### 3.1 Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

### 3.2 Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

---

## 4. The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. These patches were ported to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Backported implementations and stubs for missing functions including `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`, `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`, and more.
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.
3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

---

## 5. The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), a **minimal 64-bit-only Wine** was built and only **three core modules** were swapped:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 6. Graphics Translation Pipeline

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT: stock and patched builds

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, preserving the original pointer. It addresses [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233), reported by LANCYPANCY; windlandneko supplied the PR and an Endfield A/B gameplay test on DXMT 0.80.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

---

## 7. Measured Performance

> **Tested Machine:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2.0 / 26.3.0. Also tested on M3 / macOS 26.5.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — see below | — |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling via MetalFX. FineWine 1.2.3 alone does not replace DXMT with a fixed build.

> [!IMPORTANT]
> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

---

## 8. ACE-CORE Regression (October 2026)

A late-2026 Endfield update replaced the ACE kernel driver **`ACE-BASE.sys` with a new `ACE-CORE<version>.sys`** (observed: `ACE-CORE106010071.sys`). The new driver's `DriverEntry` maps and enters, then calls `KeBugCheckEx 0x65636157` — i.e. ACE deliberately aborts.

**Status (2026-1