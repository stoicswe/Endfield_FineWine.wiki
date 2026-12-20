# FineWine — The Working Solution

## Overview

This page documents the complete working solution for running **Arknights: Endfield** on Apple Silicon Macs using FineWine. The solution enables the game to launch past the anti-cheat system, load the Unity engine, and render through Apple's graphics stacks.

**Status**: ✅ Working — Arknights: Endfield reaches the login screen on macOS under a custom-patched CrossOver Wine.

> **Last updated**: 2026-12-10

---

## 1. The Problem

Arknights: Endfield uses **ACE — Anti-Cheat Expert** (Tencent's anti-cheat, rebranded from TenProtect). On macOS through CrossOver, the game fails to launch:

- CodeWeavers' compatibility test shows the Gryphlink launcher rendering **a single ~1 ms frame and then the app is force-quit** by ACE
- CodeWeavers rates it "Installs, Will Not Run" and officially does not work on anti-cheat issues

The failure occurs in two distinct stages:

### Stage 1 — The Protector Fault (Critical Path)

Inside `EndfieldBase.dll` (Tencent **TenProtect "tpshell"** runtime = VMProtect-style anti-tamper that runs **before** ACE):

- VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch)
- Rosetta 2 raises an illegal-instruction fault on them
- CrossOver's `handle_cet_nop` had no `0F 1F` case
- **Result**: Exception loop → collided unwind → stack overflow → game relaunches → loop

### Stage 2 — The ACE Driver Check

After Stage 1 clears, ACE's kernel driver (`ACE-BASE.sys`) probes `ntoskrnl.exe` for unimplemented functions:

- Missing exports: `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.
- Timing-sensitive `NtDelayExecution` checks
- `KiUser*Dispatcher` detection via `GetProcAddress`

---

## 2. The Complete Solution

The working solution combines fixes from both stages:

### Stage 1 Fixes (Rosetta 2 Bug Fixes)

Two Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:

#### Fix 1: `0F 1F` NOP Skip

| Problem | Fix |
|---------|-----|
| VMProtect emits multi-byte `0F 1F` NOPs; Rosetta 2 faults on them | Decode the instruction length (prefixes, ModRM, SIB, displacement) and move `RIP` past it |

**Code location**: `patches/x64/stage1-macos/0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch`

```c
// In handle_cet_nop, add case 0x1F:
case 0x1F:
    // Decode multi-byte NOP length and advance RIP past it
    // Safe: 0F 1F /0 NOP has zero side effects
```text

#### Fix 2: Privileged Instruction Classification

| Problem | Fix |
|---------|-----|
| ACE kernel driver reads `mov rbx, cr3` (CR3, ring-0 only) as anti-VM probe | On Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` |

**Code location**: Same patch file, additional logic in `segv_handler`

### Stage 2 Fixes (dw-proton Port)

Four patches ported from dw-proton to CrossOver 26.3 Wine:

| Patch | Purpose |
|-------|---------|
| `int3-stub` (`dlls/kernel32/module.c`) | Return naked `int3` (`0xCC`) stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` |
| `em-backports` (`dlls/ntoskrnl.exe`) | Implement/stub kernel functions ACE calls (18 functions) |
| `NtDelayExecution` QPC (`dlls/ntdll/unix/sync.c`) | Reimplement relative waits using `NtQueryPerformanceCounter` |
| Wintrust bypass (removed) | Previously hid `winex11`/`winewayland` from ACE |

---

## 3. Technical Architecture

### Module Swap Strategy

Rather than rebuilding the entire CrossOver app (which bundles proprietary components), the project builds a **minimal 64-bit-only Wine** and swaps **only the modules the patches change**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub `lsass.exe`: stock CrossOver has none and ACE-CORE requires one |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE's kernel objects |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | Various | Launcher window transparency and Dock icons |

All other libraries (graphics, audio, fonts, TLS) stay stock CodeWeavers binaries.

### Graphics Pipeline

Once ACE passes, the game renders through one of three backends:

| Backend | Flag | Status |
|---------|------|--------|
| **DXMT** | `-force-d3d11` + `CX_GRAPHICS_BACKEND=dxmt` | ⭐ Recommended. Best performance, lower memory use |
| **D3DMetal** | `-force-metal` | Works, but lower FPS than DXMT |
| **DXVK** | `-force-d3d11` + Vulkan → MoltenVK | Works, but extra hop, no DLSS |

**Recommended configuration**: `DXMT (`-force-d3d11`) + TAAU upscaling

---

## 4. Step-by-Step Implementation

### Building the Patched Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # download CrossOver 26.3.0 source
./scripts/build-wine.sh apply      # apply 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only configure under Rosetta
./scripts/build-wine.sh build      # make -j, build swapped modules
```bash

### Deploying into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Or manual

./scripts/swap-into-crossover.sh --help
```text

The script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in patched Wine modules
3. Adds `lib64` rpath to `ntdll.so` (needed for D3DMetal)
4. Installs MoltenVK 1.4.2
5. Changes bundle identifier to `com.codeweavers.CrossOvEF`
6. Re-seals the bundle with ad-hoc signature
7. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

### Creating the Bottle and Installing the Game

```bash

# Create bottle with DXMT backend

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Or with MSync off (if launcher crashes)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Install Gryphline launcher

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe

# Launch the game

# From the patched app: Use the Gryphline launcher → "Launch with DirectX 11"

# Or directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## 5. Performance

### Measured Performance (October 2026)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|--------|---------------------------|----------------------|
| **RAM use** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max-settings FPS** | Playable but lower | **120 FPS** |
| **Shader stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with NGX fix |
| **Mod support** | ✅ | ✅ |

### 16 GB Macs

- Endfield fits, but memory is the limit, not the GPU
- Unified memory means game's 5–6 GB GPU allocations share pool with OS
- **Quit other apps** before playing (browsers, chat, Creative Cloud)
- **Texture Quality** is the main memory lever (Low or Medium on 16 GB)
- **Shadows, Scene Details, Vegetation Density** add draw calls (bottleneck)
- **DLSS works** through MetalFX with the NGX fix; otherwise use TAAU or FSR3

### MacBook Air

- **Not recommended** — no fan, thermal throttles quickly
- Expect ~90°C under sustained load, frame rates drop after minutes
- Use cooling pad or hard, flat surface

---

## 6. Troubleshooting

### Common Failures

| Symptom | Fix |
|---------|-----|
| "CrossOver_Endfield_Patch is damaged and can't be opened" | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| ACE "driver error 13" | Check swap paths, launch patched app |
| Bottle/launcher opens stock CrossOver | Delete stock launchers from `~/Applications/CrossOver/` and re-create from patched app |
| Program stubs reported as damaged | Start programs from CrossOver window, not per-program app stubs |
| `11` error with two `msync:` lines | Normal wineserver startup output; status `11` = SIGSEGV crash |
| GRYPHLINK not listed in bottle | Re-register: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| Launcher opens then immediately closes | Start through `wine --cx-app` instead of bottle's Start button |
| Game runs but log shows `KeBugCheckEx 65636154` | Harmless — ACE-CORE arms callbacks, watchdog fires after 1s |
| White/blank screen after game update | Reset renderer to DirectX 11 via launcher's "Launch with DirectX 11" |
| DXMT turns white after resolution change | Use Fullscreen Window; avoid changing V-Sync |
| Enabling DLSS turns scene black | Use TAAU or FSR3 with stock DXMT 0.80; fixed DXMT needs NGX resource-parameter fix |
| Vulkan: logged out with every app closed | Delete `vulkan_pso_cache.bin` and let it rebuild |
| Black screen on later launches | Delete registry data `HKCU\Software\Gryphline\Endfield` and log in again |

### Debug Logging

```bash

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only requested channels

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

---

## 7. Related Documentation

### Core Documentation

| Page | What it covers |
|------|----------------|
| [installation.md](installation.md) | Requirements, building, deploying, bottle setup, running the game |
| [graphics-performance.md](graphics-performance.md) | Renderers, backends, GPTK4, DLSS |
| [performance.md](performance.md) | FPS targets per Mac tier, thermals, swap pressure |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured behavior on 16 GB Macs |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [technical.md](technical.md) | Full architecture: Rosetta fixes, anti-cheat port, module swap, graphics paths |

### Engineering Write-ups

| Page | What it covers |
|------|----------------|
| [project-information/13-working-solution.md](project-information/13-working-solution.md) | The full story of the fix that made Endfield run |
| [project-information/12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) | Tracing the protector fault to Rosetta faulting on `0F 1F` NOP |
| [project-information/02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | Patch-level inventory of dw-proton ACE patches |
| [project-information/04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) | Building CrossOver's Wine from source on Apple Silicon |
| [project-information/11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) | Linux failure vs. macOS failure comparison |

### Mod Injection Research

| Page | What it covers |
|------|----------------|
| [mod-injection/README.md](mod-injection/README.md) | XXMI Launcher / EFMI research under FineWine |
| [mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md) | Layering answer for mod→backend chain |
| [mod-injection/08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md) | Integration plan for mod-chain support |

### Other Relevant Pages

- [project-information/19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md) — CrossOver ARM experimental
- [project-information/21-metal4-and-ray-tracing.md](project-information/21-metal4-and-ray-tracing.md) — Metal 4 and ray tracing assessment
- [project-information/48-proton-update-2026-12.md](project-information/48-proton-update-2026-12.md) — Proton's fixes up to December 2026
- [project-information/
