# Linux vs macOS Comparison — Endfield_FineWine Project History

## Executive Summary

This document provides a comprehensive comparison of running **Arknights: Endfield** on Linux versus macOS through CrossOver Wine, documenting the technical differences, failure points, and solution paths for each platform. The comparison is based on research conducted from mid-2026 through the project's working solution milestone.

**Key Finding:** The macOS and Linux failure points are **fundamentally different**. Linux failures occur after ACE loads (stage 2), while macOS fails at stage 1 — the VMProtect/TenProtect protector (`EndfieldBase.dll`) before ACE even initializes. This distinction is critical for understanding why the same dw-proton patches behave differently on each platform.

> **Status (2026-09-23):** ✅ Endfield runs on Apple Silicon macOS under custom-patched CrossOver Wine (M4 Pro 24 GB, macOS 27.0, CrossOver 26.3.0). Linux support via dw-proton is also functional. Both paths are viable but require different patch sets.

---

## High-Level Comparison

| Aspect | Linux (dw-proton) | macOS (CrossOver + FineWine) |
|--------|-------------------|------------------------------|
| **Failure Point** | Stage 2: ACE kernel driver (`ACE-BASE.sys`) — missing ntoskrnl exports / timing issues | Stage 1: VMProtect/TenProtect protector (`EndfieldBase.dll`) — Rosetta 2 exception handling loop |
| **Primary Blocker** | `unimplemented function ntoskrnl.exe.<X>, aborting` (clean single-thread abort) | `EXCEPTION_ACCESS_VIOLATION (c0000005) execute-fault` at `0x6CD268` → collided unwind → stack overflow (273×) |
| **dw-proton Patches Required** | 4 patches (int3 spoof, ntoskrnl em-backports, NtDelayExecution QPC, gate) | 2 Rosetta 2 fixes + 4 dw-proton patches (after stage 1 clears) |
| **Known Working Config** | GE-Proton 10-31, dw-proton 11.0-14 | CrossOver 26.3 + patched Wine + GPTK4 (optional) |
| **Game Renderer** | DXVK + MoltenVK (Vulkan path) or D3DMetal (DX11) | DXMT (`-force-d3d11`) or D3DMetal (DX11 forced) |
| **Performance (M4 Pro)** | ~120 FPS Max settings (DXMT + `-force-d3d11`) | ~120 FPS Max settings (DXMT + `-force-d3d11`) |
| **Memory Usage** | ~8–12 GB RAM | ~8–12 GB RAM |
| **Rosetta Requirement** | None (native x86_64 Linux) | Required (x86_64 Wine under Rosetta 2 on Apple Silicon) |
| **CodeSigning Complexity** | Low (standard Linux install) | Medium (ad-hoc signing, quarantine removal, bundle re-sealing) |

---

## Detailed Technical Comparison

### Stage 1: The VMProtect Protector (`EndfieldBase.dll`)

#### Linux (dw-proton)
- **Status:** Passes naturally on working dw-proton installations
- **Mechanism:** The protector executes its exception-based control flow correctly under Linux Wine
- **Key Insight:** No special Rosetta handling needed (native Linux x86_64)
- **Reference:** WineHQ bug 59411 shows ACE loading successfully (`\\Device\\ACE-BASE` created), DXVK initializing on GPU, only *then* a clean `unimplemented function … aborting` — this is the stage 2 blocker, not stage 1

#### macOS (CrossOver)
- **Status:** **Fails** — repeated execute-fault at constant address `0x6CD268` → collided unwind loop → stack overflow (273×) → process relaunch
- **Root Cause:** Rosetta 2 translates x86_64 instructions to arm64, and some multi-byte `0F 1F` NOPs (VMProtect's pervasive NOPs) erroneously raise `EXCEPTION_ILLEGAL_INSTRUCTION` instead of being treated as no-ops
- **Two Novel Fixes Required:**
  1. **NOP-skip:** Decode `0F 1F` multi-byte NOP length and advance `RIP` past it (fixes ~23,000 NOPs per launch)
  2. **Privileged-instruction handling:** When `mov rbx, cr3` generates an invalid-opcode fault under Rosetta, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

> **Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c`** (`segv_handler` case) and are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect-protected game.

### Stage 2: The ACE Anti-Cheat (`ACE-BASE.sys` + user-mode)

#### Linux (dw-proton)
- **Status:** Fully functional after patch application
- **Patches Applied (4):**
  1. **int3-stub hack:** `dlls/kernel32/module.c` — return naked `int3` (`0xCC`) stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat ACE's environment probe
  2. **ntoskrnl em-backports:** 17 kernel function implementations/stubs (`KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, etc.)
  3. **NtDelayExecution QPC:** `dlls/ntdll/unix/sync.c` — relative waits via `NtQueryPerformanceCounter` + busy-select
  4. **Gate:** `needs_int3_hack()` matching process name `Endfield.exe`/`EM-Win64-Shipping.exe` or `PROTON_ENABLE_INT3_HACK=1`

#### macOS (CrossOver + FineWine)
- **Status:** Functional **after** stage 1 is cleared
- **Additional Patches Required (beyond the 4 dw-proton patches):**
  - The same 4 dw-proton patches apply, but only after the Rosetta 2 stage-1 fixes clear the protector loop
  - `PsGetProcessExitStatus` stub to silence one residual ACE-thread abort (non-fatal)
  - `lsass.exe` stub for ACE-CORE driver initialization (Oct 2026 regression fix)
  - MDL/section-view implementations for `ACE-CORE*.sys` driver compatibility

> **Critical Path Order:** Stage 1 must be resolved first. The macOS build pipeline applies Rosetta fixes → swap patched modules → deploy → test → only then apply dw-proton patches. Reversing this order yields no result (the game never reaches ACE initialization).

---

## Platform-Specific Considerations

### Linux Advantages
- **No Rosetta overhead** — pure x86_64 execution
- **Simpler code-signing** — standard package manager installs
- **Well-documented dw-proton patches** — community-validated
- **Lower memory pressure** — no unified memory contention
- **Native performance** — no translation layer

### Linux Disadvantages
- **Requires x86_64 hardware** (or compatible VM)
- **Graphics stack:** DXVK + MoltenVK has known swapchain recreation bugs (fixed in 1.4.2+)
- **Vulkan path:** Requires newer MoltenVK than CrossOver 26.2 ships
- **No GPTK4/D3DMetal 4** — Apple's toolkit is macOS-exclusive

### macOS Advantages
- **Apple Silicon native** — M-series chips handle the translation workload
- **D3DMetal / DXMT options** — direct D3D→Metal paths with good performance
- **GPTK4 integration** — optional D3DMetal 4 upgrade for enhanced features
- **Unified memory architecture** — can be limiting but also offers flexibility
- **Retail hardware** — no need for x86_64-specific VMs

### macOS Disadvantages
- **Rosetta 2 translation overhead** — every x86_64 instruction translated at runtime
- **Code-signing complexity** — ad-hoc signatures, quarantine removal, bundle re-sealing required
- **Two-stage failure model** — must clear stage 1 (protector) before stage 2 (ACE) matters
- **Thermal constraints** — actively cooled Macs required (MacBook Air OFF-LIMITS)
- **Graphics backend complexity** — DXMT, D3DMetal, Vulkan/MoltenVK all have different behaviors

---

## Performance Comparison (Reference Hardware)

### M4 Pro (24 GB, macOS 27.0, CrossOver 26.3)

| Metric | DXMT + `-force-d3d11` | D3DMetal (GPTK4) | DXVK + MoltenVK |
|--------|----------------------|-------------------|-----------------|
| **Max FPS** | ~120 FPS | ~60–80 FPS | ~45–60 FPS |
| **RAM Usage** | 8–12 GB | ~16 GB | ~10–14 GB |
| **GPU Utilization** | 50–65% | 55–70% | 60–85% |
| **Shader Stutters** | Occasional (cache warm-up) | More frequent | Moderate |
| **DLSS/FSR** | TAAU/FSR3; DLSS with NGX fix | MetalFX DLSS | FSR3 only |
| **Mod Support (EFMI)** | ✅ Working | ✅ Working | ⚠️ Limited |

### Base M3 (8-core, 24 GB, macOS 27.2)

| Metric | DXMT + `-force-d3d11` | D3DMetal (GPTK4) |
|--------|----------------------|-------------------|
| **Max FPS (capped 60)** | ~60 FPS stable | ~60 FPS stable |
| **RAM Usage** | ~11.8 GB | ~11.8 GB |
| **GPU Utilization** | 67–99% | 54–66% |
| **Momentary Freezes** | Shader compilation stutters | Pipeline-compilation stutters |
| **Memory Pressure** | Lower (DXMT half RAM) | Higher |

> **DXMT vs D3DMetal:** DXMT (DirectX 11 → Metal) uses ~half the RAM of D3DMetal and outperforms it in FPS, but lacks DLSS on stock CrossOver 26.3 (needs NGX fix from 3Shain/dxmt#235). D3DMetal (via GPTK4) enables DLSS through MetalFX but consumes more memory.

---

## Known Issues Per Platform

### Linux Issues
| Issue | Status | Workaround |
|-------|--------|------------|
| `unimplemented function msimg32.dll.AlphaBlend` (GE #433) | Fixed in dw-proton 11.0-14 | Use dw-proton; not an issue on dw-proton |
| MoltenVK 1.2.10 swapchain recreation bug | Fixed in 1.4.2+ | Use `MVK_VER=1.4.2` or patched MoltenVK |
| FSR3 artifacts near Recycling Stations | Known | Use TAAU or lower settings |
| No DLSS on stock DXMT 0.80 | Known (NGX parameter bug) | Use TAAU/FSR3; DLSS with NGX fix |

### macOS Issues
| Issue | Status | Workaround |
|-------|--------|------------|
| Stage 1 protector loop (`0x6CD268` execute-fault) | ✅ Fixed (Rosetta 2 NOP-skip + privileged-instr fix) | Apply `patches/stage1-macos/` to Wine build |
| ACE `KeBugCheckEx 0x65636157` (DriverInit return-address check) | ✅ Fixed (int3 hack + em-backports) | Apply dw-proton patches after stage 1 |
| ACE `KeBugCheckEx 0x65636154` ("Tace") — watchdog timeout | ✅ Fixed (MDL/section-view impls + Ob callbacks) | Port `ace-core/0010` + `0007` |
| Gryphline launcher Chromium crash (`0xe0000008`) | ⚠️ Unresolved | Use `scripts/launch-endfield.sh` (direct path) |
| Black screen after FPS/V-Sync change (Vulkan) | Fixed in MoltenVK 1.4.2+ | Upgrade MoltenVK or use DX11 path |
| White screen from D3D DLL tampering | ⚠️ Do not overwrite | Restore stock DLLs; use backend config only |
| Memory-pressure freeze on 16 GB Macs | Documented | Quit background apps; cap FPS at 60 |

---

## Migration Path: What Works Where

### Linux Workflow (dw-proton)
1. Install Endfield through Heroic/Lutris with dw-proton 11.0-14+
2. Launch via `GFXARGS=-force-d3d11` or default Vulkan (with MoltenVK 1.4.2+)
3. Mods (EFMI) work via standard XXMI/3DMigoto injection
4. Performance: ~120 FPS on M-series Mac via Linux VM, or native x86_64 hardware

### macOS Workflow (FineWine)
1. **Build patched Wine:** `./scripts/build-wine.sh all` (under `arch -x86_64`)
2. **Deploy to CrossOver:** `./scripts/swap-into-crossover.sh`
3. **Create bottle:** `./scripts/create-bottle.sh` (DXMT + `-force-d3d11` + MSync)
4. **Install game:** Gryphline launcher via CrossOver GUI
5. **Launch:** Double-click `Arknights Endfield.app` or use `scripts/launch-endfield.sh`
6. **Optional GPTK4:** Mount Apple GPTK DMG; run `GPTK_DIR="/path" ./scripts/swap-into-crossover.sh`

> **Important:** The macOS workflow requires two distinct phases:
> - **Phase 1:** Rosetta 2 fixes (stage 1 protector) — without these, game never launches
> - **Phase 2:** dw-proton ACE patches (stage 2)