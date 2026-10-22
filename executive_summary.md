# Executive Summary

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay. This document provides a comprehensive overview of the project, its technical approach, current status, and known limitations.

> **Status (2026-09-23): ✅ Working.** Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

---

## Project Overview

**Endfield_FineWine** is a community-driven compatibility project that enables *Arknights: Endfield* (Gryphline / Tencent) to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. The project addresses three independent compatibility layers:

1. **VMProtect / TenProtect ("tpshell") protector** (`EndfieldBase.dll`)
2. **ACE Anti-Cheat Expert** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — users bring their own licensed copies.

### Key Achievements

- ✅ **VMProtect/TenProtect protector** runs past Rosetta 2 exception handling
- ✅ **ACE anti-cheat fully passes** — kernel driver loads, user-mode components initialize
- ✅ **Unity engine loads and initializes** — `unityplayer.dll`, `GameAssembly.dll`
- ✅ **Graphics via Apple D3DMetal** — rendering through the D3DMetal backend
- ✅ **Login screen renders** — game is playable to account login
- ✅ **120 FPS on Max settings** (M4 Pro, DXMT + `-force-d3d11` + TAAU)

### Supported Configurations

| Hardware | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M4 (16 GB) | Low/Medium settings, DXMT + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

---

## The Problem

*Arknights: Endfield* was previously rated **"Installs, Will Not Run"** on macOS through CrossOver. CodeWeavers' own compatibility test showed the Gryphlink launcher rendering a single ~1 ms frame before ACE force-quit the app. The community consensus was that CrossOver + Endfield was impossible.

### Three Independent Layers Blocking Launch

| Layer | Component | Issue |
|---|---|---|
| **1** | VMProtect / TenProtect "tpshell" (`EndfieldBase.dll`) | Rosetta 2 raises illegal-instruction faults on multi-byte `0F 1F` NOPs; privileged `mov cr3` mis-classification causes `driver error 13` |
| **2** | ACE Anti-Cheat | Missing `ntoskrnl.exe` kernel exports; `KiUser*Dispatcher` probe detection |
| **3** | Graphics translation | DX12 → `vkd3d` white screen; Vulkan → MoltenVK swapchain bug; D3DMetal shim dependency |

### Why Linux Solved It First

The **dw-proton** (Dawn Winery) project made Endfield launch on Linux with four Wine patches:

1. **int3-stub hack** — spoofs `KiUserApcDispatcher`/`KiUserCallbackDispatcher` GetProcAddress calls
2. **ntoskrnl.exe em-backports** — implements 17 kernel functions ACE requires
3. **NtDelayExecution via QPC** — reimplements relative waits using high-resolution timers
4. **Gate the int3 hack** — limits to `Endfield.exe`/`EM-Win64-Shipping.exe` plus `PROTON_ENABLE_INT3_HACK=1`

On Linux, the game launches and is playable. macOS is harder due to the **Rosetta 2 translation layer** adding surface area the Linux fixes never had to survive.

---

## Technical Approach

### Two Novel Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

#### Fix 1: Rosetta faults on multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOPs; Rosetta erroneously raises `EXC_BAD_INSTRUCTION`, triggering infinite SEH recursive fault loop and stack overflow
- **Fix:** Decode the NOP instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past it
- **Result:** VMProtect executes smoothly without crashing

#### Fix 2: Rosetta mis-classifies privileged instruction (`mov cr3`)

- **Problem:** ACE kernel driver reads `CR3` control register as anti-VM probe; under Rosetta, this generates invalid-opcode fault instead of `#GP`, causing `driver error 13`
- **Fix:** In `segv_handler`, inspect faulting opcode with `is_privileged_instr()`; if privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior
- **Result:** ACE's anti-VM check passes completely

### Anti-Cheat Port (from Linux dw-proton)

Ported 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, and high-resolution QPC timing loops. The `stage2-dwproton/` patches add 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests.

### Graphics Translation Pipeline

**Recommended Configuration (October 2026):**

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **Mods (EFMI)** | ✅ Load and work |

> **GPTK4 (Game Porting Toolkit v4) is highly recommended.** Performance gains (120 FPS, 50% RAM reduction) were achieved with GPTK4 installed. Without it, significantly worse performance and shader translation issues may occur.

### Graphics Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS Under DXMT: Stock and Patched Builds

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. DLSS produces black screen due to NGX resource-parameter bug
- **DXMT with NGX fix (3Shain/dxmt#235):** DLSS upscaling works through MetalFX; enable `DXMT_ENABLE_NVEXT=1` and select DLSS in game graphics settings
- **FineWine 1.2.3 alone:** does not replace DXMT with a fixed build; DLSS remains broken

> **Important:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior.

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy:** GPTK4 patch improves Metal shader compilation, benefiting DXMT's direct pipeline
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper chains through DXMT's D3D11 implementation
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK)
5. **Dramatically lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to **50% reduction**

---

## Current Status

### ✅ Working Configuration

The project successfully gets Endfield to the login screen on macOS:

- ✅ VMProtect/TenProtect "tpshell" protector runs
- ✅ ACE anti-cheat fully passes — no more `driver error 13`
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal — login screen renders
- ✅ One non-fatal residual: ACE thread aborts on `PsGetProcessExitStatus` (dw-proton maintainer noted "isn't really related to the blocker")

### ⚠️ Known Issues and Limitations

| Issue | Status | Workaround |
|---|---|---|
| **Game update resets renderer to DX12** | Recurring | Re-select DirectX 11 via launcher dropdown or `-force-d3d11` flag |
| **White screen after game update** | Recurring | Run with `-force-d3d11`; do NOT overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (breaks `unityplayer.dll` init, error 1114) |
| **Vulkan mode black screen after swapchain recreation** | Fixed in patched MoltenVK 1.4.2 | Delete `vulkan_pso_cache.bin` and let game rebuild |
| **Launcher Chromium renderer crash** | Unresolved (Oct 2026) | Use direct `wine --cx-app` path; `scripts/launch-endfield.sh` bypasses launcher |
| **High Resolution Mode white screen** | Known issue (#2) | Leave High Resolution Mode off |
| **16 GB Mac memory pressure** | Serious | Quit background apps; cap FPS at 60; use TAAU/FSR3 instead of DLSS |
| **MacBook Air — OFF LIMITS** | Thermal throttling | Actively cooled Mac (Pro, Studio, mini) required |
| **ACE-CORE regression (Oct 2026)** | Fixed via downstream fork | `mary-ext/crossover-wine-endfield` patches: `dwproton/0004` (DriverInit return-address) + `macos/0007` (lsass.exe stub) |

### ❌ Issues Resolved in Later Updates

- **Stage 1 protector fault** (`0x6CD268` execute-fault loop): Fixed by `0F 1F` NOP-skip in `signal_x86_64.c`
- **ACE driver error 13** (`mov cr3` mis-classification): Fixed by privileged-instruction delivery fix
- **ntdll.so rpath → cxcompatdb → no D3DMetal:** Fixed by `@loader_path/../../../lib64` rpath injection
- **Game update renderer reset:** Documented and workarounded

---

## Future Directions

### Ongoing Research Areas

1. **EFMI / mod injection** — Getting 3DMigoto mods (character skins, texture replacements) working in the bottle
   - Related: [08-patcher-integration-plan.md](08-patcher-integration-plan.md), [07-load-ordering-and-chaining.md](07-load-ordering-and-chaining.md)
   - Standing assumption: XXMI fork honours `[System] proxy_d3d11` (verify via experiment L3)

2. **ACE-CORE driver hardening** — The Oct 2026 update introduced `ACE-CORE*.sys` with `KeBugCheckEx 0x65636157` ("Wace") and `0x65636154` ("Tace")
   - Downstream fork `mary-ext/crossover-wine-endfield` has patches: `dwproton/0004` (DriverInit return-address bits) + `macos/0007` (lsass.exe stub)
   - Remaining wall: `"Tace"` watchdog timeout — likely internal ACE virtualized self-check

3. **Rosetta 2 / CrossOver platform transition** — CrossOver is moving toward native arm64, which would eliminate the `#ifdef __x86_64__` int3 hack that makes Endfield launch
   - Pin to x86_64 CrossOver base for now; native arm64 port would require ARM equivalent of int3 stub

4. **Performance optimization on 16 GB Macs** — Memory is the limit, not GPU
   - Measured: ~11.8 GB `Endfield.exe` physical footprint on M3/24 GB
   - Key levers: lower texture quality, cap FPS, close background apps, use DXMT for ~50% RAM reduction

### Road