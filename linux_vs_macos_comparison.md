# Linux vs macOS Comparison

> **Project History** — Comparative analysis of running Arknights: Endfield on Linux (via dw-proton) versus macOS (via patched CrossOver on Apple Silicon). This page synthesizes findings from the research phase and documents the architectural, behavioral, and performance differences between the two platforms.

---

## Overview

Arknights: Endfield uses ACE (Anti-Cheat Expert) anti-cheat, which presents different challenges on Linux versus macOS. While the game is known to work on Linux through dw-proton, the macOS path required novel discoveries — particularly around Rosetta 2's handling of x86_64 exceptions. This page compares the two platforms side by side.

| Aspect | Linux (dw-proton) | macOS (CrossOver + FineWine) |
|---|---|---|
| **Wine base** | dw-proton 11.0 (Wine 11.0 fork) | CrossOver 26.3 (Wine 11.0 fork) |
| **CPU translation** | Native x86_64 | x86_64 under Rosetta 2 → arm64 |
| **Graphics backend** | DXVK → Vulkan → native | D3DMetal / DXMT → Metal |
| **Sync mechanism** | esync / fsync | MSync (Mach semaphores) |
| **32-bit support** | WoW64 (multi-lib) | win32on64 (custom Clang) |
| **Anti-cheat patches** | dw-proton stage 2 | dw-proton stage 2 + stage 1 (Rosetta fixes) |
| **Status** | ✅ Working | ✅ Working (with caveats) |

---

## 1. Execution Environment Differences

### 1.1 CPU Architecture

```text
Linux (x86_64 native):
  Endfield.exe → Wine (x86_64) → Linux kernel → x86_64 CPU

macOS (Apple Silicon):
  Endfield.exe → Wine (x86_64) → Rosetta 2 → arm64 CPU
```python

The most significant difference: on macOS, every x86_64 instruction goes through Rosetta 2's JIT translation. This introduces:

- **Timing perturbations** — ACE's timing-sensitive checks may behave differently
- **Exception handling differences** — Rosetta 2 synthesizes CPU fault signals in ways that diverge from hardware x86_64
- **Instruction-level quirks** — Certain x86_64 instructions (e.g., multi-byte NOPs, privileged register accesses) are mis-handled by Rosetta 2

> [!IMPORTANT]
> The two Rosetta 2 bug fixes discovered in this project (`0F 1F` NOP skip and `mov cr3` privileged-instruction classification) have **no Linux equivalent** — they are purely macOS-specific issues.

### 1.2 Wine Fork Divergence

| | CrossOver (macOS) | Proton/dw-proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | D3DMetal, DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **App hacks** | CrossOver-specific | Proton/dw-proton-specific |

This divergence means dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. The port required careful rebasing.

---

## 2. Anti-Cheat Patch Comparison

### 2.1 Shared Patches (Both Platforms)

These dw-proton patches work identically on both Linux and macOS:

| Patch | File | Purpose |
|---|---|---|
| **int3-stub spoof** | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` |
| **`NtDelayExecution` QPC** | `dlls/ntdll/unix/sync.c` | Reimplements relative waits using QueryPerformanceCounter |
| **17 ntoskrnl em-backports** | `dlls/ntoskrnl.exe/` | Implements missing NT kernel functions ACE's driver calls |

> [!NOTE]
> The int3-stub hack is guarded by `#ifdef __x86_64__`, which is satisfied on both platforms: native x86_64 Linux and x86_64-under-Rosetta macOS.

### 2.2 macOS-Only Patches

These patches were discovered during the macOS port and have no Linux equivalent:

| Patch | File | Purpose |
|---|---|---|
| **`0F 1F` NOP skip** | `dlls/ntdll/unix/signal_x86_64.c` | Decodes multi-byte NOP length and advances RIP; prevents Rosetta from faulting on VMProtect's NOPs |
| **`mov cr3` privileged fix** | `dlls/ntdll/unix/signal_x86_64.c` | Delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` for privileged register access |

### 2.3 Linux-Only / macOS-Irrelevant

| Patch | Status |
|---|---|
| **wintrust signature bypass** | Removed from dw-proton; targets `winex11.drv` / `winewayland.drv` — irrelevant on macOS (uses `winemac.drv`) |
| **X11 overlay HACK** | X11-only; moot on macOS |

---

## 3. Failure Mode Comparison

### 3.1 Linux Failure (dw-proton fixes)

On stock Linux Wine without dw-proton patches, the game fails **late** — after the protector runs and ACE loads:

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

This is a **clean, single-threaded abort** — Wine's missing-export relay catches it and drops into the debugger. The protector (`EndfieldBase.dll`) runs fine on Linux.

### 3.2 macOS Failure (Before FineWine)

On stock CrossOver for macOS, the game fails **early** — before ACE even loads:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```text

This is an **exception-dispatch loop** inside `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper layer. The protector jumps to a constant unmapped address `0x6CD268`, faults, and its own SEH handler re-enters itself ~273 times until the stack overflows.

**Key difference:** On Linux the protector runs fine and the failure is a clean missing-export abort. On macOS the protector itself crashes — this is the stage-1 fault that required the Rosetta NOP fix.

---

## 4. Graphics Backend Comparison

### 4.1 Linux (dw-proton)

```text
Endfield (DirectX 11) → DXVK → Vulkan → native Vulkan driver → GPU
Endfield (DirectX 12) → vkd3d → Vulkan → native Vulkan driver → GPU
Endfield (Vulkan)     → native Vulkan → GPU
```text

### 4.2 macOS (CrossOver)

```text
Endfield (DirectX 11) → DXMT / D3DMetal → Metal → Apple Silicon GPU
Endfield (DirectX 12) → D3DMetal → Metal 4 (with GPTK4) → Apple Silicon GPU
Endfield (Vulkan)     → MoltenVK → Metal → Apple Silicon GPU
```text

| Backend | Linux | macOS | Notes |
|---|---|---|---|
| **DX11** | DXVK → Vulkan | DXMT / D3DMetal → Metal | ✅ Recommended on both |
| **DX12** | vkd3d → Vulkan | D3DMetal → Metal 4 (GPTK4) | ⚠️ macOS needs GPTK4 |
| **Vulkan** | Native Vulkan | MoltenVK → Metal | ⚠️ macOS needs MoltenVK 1.4.2+ |

---

## 5. Performance Comparison

### 5.1 Linux

- **CPU:** Native x86_64 execution — no translation overhead
- **GPU:** Direct Vulkan access — minimal driver overhead
- **RAM:** ~8–12 GB typical for Endfield
- **Thermals:** Depends on Linux hardware (generally better than passively cooled Macs)

### 5.2 macOS (M4 Pro, 24 GB)

- **CPU:** x86_64 under Rosetta 2 — significant JIT translation overhead pegs CPU at ~100%
- **GPU:** Metal API — efficient but unified memory means GPU VRAM (5–6 GB) shares system RAM
- **RAM:** ~8–12 GB with DXMT, ~16 GB with D3DMetal
- **Thermals:** ~90 °C sustained on actively cooled Macs; MacBook Air is **off-limits** (no cooling)
- **Performance:** ~120 FPS on Max settings with DXMT + `-force-d3d11`

> [!WARNING]
> MacBook Air is **OFF-LIMITS** — no active cooling means severe thermal throttling under sustained Rosetta translation load.

---

## 6. Platform-Specific Troubleshooting

### 6.1 Linux-Specific

| Issue | Solution |
|---|---|
| `d3d11.dll is missing expected entry point` | Set `WINEDLLOVERRIDES="d3d11=n,b;d3dcompiler_47=n,b"` |
| Flat body mesh on mods | `d3dcompiler_47=native,builtin` override |
| Launcher needs Wine 9.22+ | Use dw-proton (Wine 11.0) or newer |

### 6.2 macOS-Specific

| Issue | Solution |
|---|---|
| White/blank screen after update | Game reset to Vulkan/DX12 → force DirectX 11 (`-force-d3d11`) |
| NVIDIA DLSS → black screen | Use TAAU or FSR3 instead (DLSS unsupported under DXMT) |
| `unityplayer.dll` error 1114 | Don't overwrite D3D DLLs with GPTK copies |
| Launcher crashes (QtWebEngine) | Use `scripts/launch-endfield.sh` to start game directly |
| Memory-pressure freeze (16 GB) | Close background apps; lower Texture Quality first |

---

## 7. Key Decisions for Porting

### 7.1 Why the macOS Port Needed Novel Fixes

The macOS port was **not** a simple matter of applying dw-proton patches to CrossOver. Three factors made it harder:

1. **Rosetta 2 exception handling** — The `0F 1F` NOP fault and `mov cr3` misclassification are Rosetta-specific bugs with no Linux analog
2. **Wine fork divergence** — CrossOver's `win32on64` + `winemac.drv` fork differs significantly from Proton's WoW64 + X11/Wayland fork
3. **Graphics stack** — macOS uses Metal (via D3DMetal/DXMT) rather than native Vulkan

### 7.2 What Translated Cleanly

- The int3-stub `KiUser*Dispatcher` spoof (x86_64-only, Rosetta satisfies the guard)
- The `NtDelayExecution` QPC reimplementation (portable C)
- The 17 ntoskrnl em-backports (portable C)

### 7.3 What Required New Work

- The two Rosetta 2 signal handling fixes in `signal_x86_64.c`
- The `LC_RPATH` injection for `cxcompatdb.so` → D3DMetal loading
- The module swap + re-seal pipeline for CrossOver bundles

---

## 8. Summary Table

| Concern | Linux | macOS |
|---|---|---|
| **Protector (stage 1)** | ✅ Passes | ⚠️ Needs Rosetta NOP fix |
| **ACE anti-cheat (stage 2)** | ⚠️ Needs dw-proton patches | ⚠️ Needs dw-proton + Rosetta fixes |
| **Graphics** | DXVK/Vulkan (mature) | D3DMetal/DXMT/Metal (mature) |
| **Performance** | Excellent (native) | Good (Rosetta overhead) |
| **Memory** | ~8–12 GB | ~8–16 GB (unified memory) |
| **Thermals** | Hardware-dependent | MacBook Air excluded |
| **Modding (EFMI)** | ✅ Working | ⚠️ Experimental (DXMT + overrides) |
| **Build complexity** | Moderate | High (custom Clang, win32on64) |
| **Distribution** | Prebuilt dw-proton | Custom-patched CrossOver bundle |

---

## See Also

- **[13-working-solution.md](13-working-solution.md)** — The full working solution and patch set
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** — The macOS-specific protector fault and its resolution
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** — The dw-proton patch inventory
- **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** — Rosetta 2 detection surface and Wine spoofing
- **[14-ace-core-regression.md](14-ace-core-regression.md)** — The ACE-CORE regression and fix
- **[performance.md](performance.md)** — Hardware specs and real-world performance
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes
