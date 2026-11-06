# Endfield_FineWine — Arknights: Endfield on Apple Silicon

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the "Installs, Will Not Run" rating by CodeWeavers and provides a near-native macOS gaming experience.

### Project Purpose

- **Primary Goal**: Run Arknights: Endfield on Apple Silicon Macs through CrossOver Wine
- **Key Challenge**: Endfield's anti-cheat (ACE) and VMProtect/TenProtect layers prevent execution on macOS
- **Solution**: Combines novel Rosetta 2 bug fixes, anti-cheat patches, and graphics translation optimizations

### Core Components

1. **Patched Wine**: Custom-built x86_64 Wine with anti-cheat compatibility fixes
2. **Graphics Translation**: DXMT (D3D11→Metal) and D3DMetal backends
3. **Anti-Cheat Support**: ACE kernel driver emulation and dispatcher spoofing
4. **Rosetta 2 Fixes**: Multi-byte NOP handling and privileged instruction classification

---

## Quick Start

### Prerequisites

- **Hardware**: Apple Silicon (M-series) Mac
- **macOS**: 15 (Sequoia) or newer
- **Rosetta 2**: Installed and active
- **CrossOver**: Licensed version 26.3 from codeweavers.com
- **Xcode CLT** and **Homebrew** installed

### Installation Steps

#### 1. Clone and Build Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all  # ~20-60 minutes
```bash

#### 2. Deploy to CrossOver

```bash
./scripts/swap-into-crossover.sh  # Creates CrossOver_Endfield_Patch.app
```bash

#### 3. Create Bottle and Install Game

```bash
./scripts/create-bottle.sh  # Creates "Arknights Endfield" bottle

# Install Gryphline launcher via CrossOver GUI or command line

```bash

#### 4. Run the Game

```bash

# From patched CrossOver app:

open /Applications/CrossOver_Endfield_Patch.app

# Or via direct wine command:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Technical Architecture

### Two Novel Rosetta 2 Bug Fixes

#### Fix 1: Multi-byte NOP Handling

**Problem**: VMProtect emits hundreds of thousands of `0F 1F` NOPs. Rosetta 2 incorrectly raises illegal instruction faults on some forms of these NOPs, causing infinite SEH exception loops.

**Solution**: In `dlls/ntdll/unix/signal_x86_64.c`, decode the instruction length and increment RIP past the instruction when `0x0F 0x1F` is encountered.

#### Fix 2: Privileged Instruction Classification

**Problem**: ACE kernel driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this causes a General Protection Fault (`#GP`), but Rosetta 2 generates an invalid opcode fault instead, causing ACE to fail with "driver error 13."

**Solution**: In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions, matching Linux behavior.

### Anti-Cheat Port (from dw-proton)

#### 1. ntoskrnl.exe Backports (17 kernel routines)

- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`

#### 2. KiUser*Dispatcher int3 Spoof

**tpshell** (VMProtect/TenProtect) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debuggers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

#### 3. NtDelayExecution via QPC Timing

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

### Surgical Module Swap Architecture

Instead of replacing the entire CrossOver app, we build a minimal 64-bit-only Wine and swap only three core modules:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation Pipeline

#### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **MSync** | Enabled |

#### Backend Comparison

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | **Recommended** |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | 🔶 OK | Functional but DXMT outperforms |
| **DXMT** | *(no flag)* | ⚠️ 2D only | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | N/A | White screen |

---

## Installation & Setup

### Requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta`) | The patched Wine is x86_64 |
| **CrossOver** | **26.3**, licensed | From codeweavers.com |
| **Xcode CLT** | `xcode-select --install` | |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher |

### Step-by-Step Installation

#### 1. Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all  # ~20-60 minutes
```bash

#### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh  # Recommended
```bash

#### 3. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh  # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher:
- Download from [endfield.gryphline.com](https://endfield.gryphline.com)
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
- Log in and let the launcher download the game

#### 4. Run the Game

Start from the Gryphline launcher with **Launch with DirectX 11**:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Debug Logging

To capture debug logs:
```bash

# Full log (heavy):

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Lightweight (errors only):

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Performance Considerations

### Hardware Specs & Real-World Performance

**Tested Machine**: Apple **M4 Pro** (MacBook Pro, 12-core CPU: 1P + 4E, 24 GB Unified Memory, macOS 27.0, CrossOver 26.2.0 / 26.3.0)

#### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M3 (base, 8-core) | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom quality, Volumetric Fog/Cloud high — i.e. the *harder* end | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:
1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool

### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher)
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider
- Enable **MSync** in the CrossOver bottle settings
- Quit background applications before playing

---

## Troubleshooting

### Common Failures and Solutions

#### Black Screen / White Screen Issues

- **White/blank screen**: Game reset renderer to DirectX 12 (fails under CrossOver 26.3)
  - **Fix**: Run game in DirectX 11 mode (`-force-d3d11` or launcher option)
  - **Alternative**: Use Vulkan renderer through patched MoltenVK

- **Black screen on later launches**: Delete registry data
  ```bash

# Delete game registry data and log in again

# via CrossOver → Run Command → regedit

```bash

#### DXMT DLSS Issues

- **Black scene with `NGX: missing evaluation parameter Color`**: CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer`
  - **Fix**: Use **TAAU** or **AMD FSR3** with that build
  - **Alternative**: Use DXMT with the NGX fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)

#### Launcher Crash

- **Gryphline launcher opens and immediately closes**: Chromium/QtWebEngine renderer crashes
  - **Workaround**: Start launcher through `wine` command instead of GUI
  - **Command**: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`

#### Anti-Cheat Issues

- **ACE "driver error 13"**: Patched modules aren't loading
  - **Fix**: Verify swap paths and launch patched app
  - **Solution**: Ensure all 3 patched modules are present

### Debug Logging

For comprehensive debugging:
```bash

# Full debug log

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Error-only log

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Mod Injection Research

### XXMI Launcher / EFMI Mod Loading

**Status**: Research only. No source-code changes planned yet.

#### How XXMI Launcher / EFMI Loads Mods

1. **Package Layout**: EFMI-PACKAGE-vX.Y.Z.zip unpacks into `<AppData>/XXMI Launcher/EFMI/`
2. **Injection Sequence**:
  - Start game process with `-force-d3d11`
  - Poll for `Endfield.exe` process
  - Inject XXMI `d3d11.dll` via `3dmloader.dll!Inject(pid, "<...>/EFMI/d3d11.dll")`
  - Wait for game window and verify injection

#### Load Ordering Challenge

3DMigoto's proxy mode terminates at `C:\\Windows\\system32\\d3d11.dll` (wined3d) instead of Metal backend. Solution: Use 3DMigoto's `[System] proxy_d3d11` chain option to point to CrossOver's backend `d3d11.dll`.

### Mod Chain Integration Plan

**Status**: ✅ IMPLEMENTED (2026-09-21)

#### Shell Script (`scripts/swap-into-crossover.sh`)

- Optional step 7 with environment variables:
  - `MOD_CHAIN=1` (opt-in)
  - `MOD_BOTTLE="Arknights Endfield"` (default)
  - `MOD_APP="$DEST_APP"` (patched app)
  - `MOD_CHAIN_MODE="path"|"copy"` (chain target)

#### App Integration (`patcher-app/`)

- `ModChain.swift` - Chain backend management
- `PatcherEngine.swift` - Mod chain application/revert
- `ContentView.swift` - UI for mod chain controls

---

## License

### Project Licenses

- **Original project tooling, scripts, documentation, and patcher UI**: [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`)**: Modifications to Wine, remain **LGPL-2.1-or-later** (Wine's license)
- **stage2-dwproton/ patches**: Origin from **dw-proton (Dawn Winery)** project, retain upstream authors' rights

### Source Availability

This repo's **source** does not include:
- Wine, CrossOver, Apple's GPTK, or the game
- Built artifacts (e.g., `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**)

---

## Credits

### Key Contributors

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — The Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — The foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — The Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app
- **WineHQ Bug 45083** reporters — The prior art that framed the Rosetta VMProtect problem

### Research Acknowledgments

- **macOS 27 Era**: GPTK4 is evaluation-only software — download it yourself; you may not redistribute it
- **Performance Testing**: Measured on Apple M4 Pro, M3, and 16 GB Macs
- **Community Contributions**: Based on extensive research and testing by the Endfield_FineWine community

---

## Contributing

### Upstream Contributions

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45
