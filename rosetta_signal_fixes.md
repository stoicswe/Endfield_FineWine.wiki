# Rosetta Signal Fixes — How It Works

## Overview

The Rosetta signal fixes are essential compatibility patches that enable **Arknights: Endfield** to run on Apple Silicon macOS through CrossOver Wine. These fixes address two critical Rosetta 2 translation issues that prevent the game from launching, allowing the anti-cheat system to initialize properly and the graphics pipeline to function correctly.

## The Two Novel Rosetta 2 Bug Fixes

### Bug 1: Multi-byte NOP (`0F 1F`) Exception Handling

**Problem:** VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. However, under Rosetta 2, certain forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing an infinite SEH recursive fault loop.

**Technical Details:**
- **Location:** `dlls/ntdll/unix/signal_x86_64.c` in Wine's x86_64 Unix signal handler
- **Impact:** Infinite SEH recursive fault loop and stack overflow before the game even loads
- **Root Cause:** Rosetta 2 incorrectly translates multi-byte NOP instructions as exceptions

**Fix Implementation:**
```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (faulting_opcode == 0x0F1F) {
    decode_instruction_length(modrm, sib, displacement);
    RIP += instruction_length;  // Skip the NOP instruction
    return EXCEPTION_CONTINUE; // Continue execution
}
```javascript

**Result:** VMProtect executes smoothly without crashing, allowing the protector armor to function properly.

### Bug 2: Privileged Instruction (`mov rbx, cr3`) Misclassification

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Technical Details:**
- **Location:** `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`
- **Root Cause:** Rosetta 2 misclassifies privileged instructions as invalid opcodes
- **Impact:** ACE's anti-VM check fails, causing driver error 13

**Fix Implementation:**
```c
// Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (is_privileged_instr(faulting_opcode)) {
    deliver EXCEPTION_PRIV_INSTRUCTION;  // Match Linux behavior
    return EXCEPTION_CONTINUE;
}
```text

**Result:** ACE's anti-VM check passes completely, allowing the anti-cheat system to initialize successfully.

## Anti-Cheat Port (from Linux dw-proton)

The dw-proton project solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

### 1. `ntoskrnl.exe` Backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

- **Guarded mutex primitives:** `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- **Process and session metadata:** `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- **Token & security:** `PsReferencePrimaryToken`
- **Bug check callbacks:** `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- **Memory & thread tracking:** `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

### 2. `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

### 3. `NtDelayExecution` via QPC Timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

## Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

## Graphics Translation Pipeline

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
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won\'t load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT: stock and patched builds

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, preserving the original pointer. It addresses [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233), reported by LANCYPANCY; windlandneko supplied the PR and an Endfield A/B gameplay test on DXMT 0.80. See [FineWine #48](https://github.com/stoicswe/Endfield_FineWine/issues/48) for the discussion and test details.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. FineWine 1.2.3 updates Wine and MoltenVK while retaining the source CrossOver app's DXMT modules, so installing that release alone leaves this bug in place.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

## Technical Architecture Summary

The Rosetta signal fixes enable Endfield to run on Apple Silicon by:

1. **Fixing Rosetta 2's exception handling** for multi-byte NOP instructions and privileged instructions
2. **Porting dw-proton's anti-cheat patches** to CrossOver's Wine
3. **Performing surgical module swaps** to inject only the necessary fixes
4. **Ensuring proper graphics backend configuration** through rpath injection

This combination allows Endfield's VMProtect/TenProtect armor, ACE anti-cheat, and graphics pipeline to function correctly on macOS, achieving near-native gaming performance on Apple Silicon hardware.

## References

- [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) — Rosetta VMProtect problem
- [dw-proton / Dawn Winery](https://dawn.wine/) — Linux ACE/Endfield patches
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) — D3DMetal
- [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK) — Vulkan-on-Metal layer
- [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) — NGX resource-parameter fix

## Further Reading

For detailed implementation logs and research papers, see:
- [01 — ACE Anti-Cheat and Endfield Analysis](01-ace-anticheat-and-endfield.md)
- [02 — dw-proton ACE Patches Inventory](02-dwproton-ace-patches.md)
- [03 — CrossOver Wine Architecture on macOS](03-crossover-wine-architecture.md)
- [04 — Building CrossOver Wine from Source](04-building-crossover-wine.md)
- [05 — Swapping Modules into CrossOver](05-swapping-into-crossover.md)
- [06 — Graphics and GPTK Overview](06-graphics-and-gptk.md)
- [07 — Rosetta 2 and Windows Spoofing](07-rosetta-and-windows-spoofing.md)
- [10 — Milestone 1 Diagnostic Results](10-milestone-1-results.md)
- [11 — Linux vs macOS Execution Comparison](11-linux-vs-macos-comparison.md)
- [12 — Stage 1 Protector Fault Investigation](12-stage1-protector-fault.md)
- [13 — The Working Solution (Milestone 2 & 3)](13-working-solution.md)
- [14 — Performance Measurements on 16 GB Macs](14-performance-on-16gb-macs.md)
