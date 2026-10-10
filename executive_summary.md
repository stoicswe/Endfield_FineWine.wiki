# Executive Summary

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay. This page serves as the comprehensive overview of the Endfield_FineWine project.

> **Status (2026-09-23): ✅ Working.** Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

---

## Project Overview

**Arknights: Endfield** (Gryphline / Tencent) was previously rated *"Installs, Will Not Run"* on macOS through CrossOver. The game uses **ACE — Anti-Cheat Expert** (a rebrand of TenProtect), **VMProtect/TenProtect** protector, and a **Unity IL2CPP** engine with renderers defaulting to **Vulkan** / **DirectX 12**. CodeWeavers officially does not support it, and the community consensus was that CrossOver + Endfield was impossible.

This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. The solution combines:

- **Two novel Rosetta 2 signal-handling fixes** for VMProtect/TenProtect NOP and privileged-instruction faults
- **Port of dw-proton anti-cheat patches** (17 ntoskrnl.exe backports, int3 dispatcher spoof, QPC timing loops)
- **Surgical module swap** of only 3 Wine modules into CrossOver (ntdll.so, kernel32.dll, ntoskrnl.exe)
- **Graphics backend configuration** (DXMT + `-force-d3d11` with GPTK4 highly recommended)

> **Important:** This project does **not** bypass anti-cheat; it adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted. Own the game; this is compatibility work (the same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention.

---

## Current Status

| Component | State |
|---|---|
| **Patched CrossOver app** (`CrossOver_Endfield_Patch.app`, v26.3) | ✅ Working, built by `scripts/swap-into-crossover.sh` |
| **Bottle** `Arknights Endfield` (win64) | ✅ Game runs, DX11 mode, `CX_GRAPHICS_BACKEND = d3dmetal` |
| **ACE anti-cheat** | ✅ Passes (stage-1 Rosetta fixes + dw-proton stage-2 patches) |
| **Graphics rendering** | ✅ Through Apple D3DMetal (DX11 via DXMT or D3DMetal) |
| **Login screen** | ✅ Renders and is reachable |
| **XXMI Launcher + EFMI** | ❌ Not installed in the bottle (modding research sub-package) |

> **Verified on:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, base M4 with 16 GB (playable, memory-limited).

---

## Key Technical Components

### 1. Rosetta 2 Bug Fixes (Stage 1)

Two core fixes in `dlls/ntdll/unix/signal_x86_64.c`:

| Fix | Problem | Solution |
|---|---|---|
| **NOP-skip** | VMProtect emits multi-byte `0F 1F` NOPs; Rosetta raises illegal-instruction fault → infinite SEH recursive fault loop → stack overflow | Decode `0F 1F` instruction length and advance `RIP` past it (it has zero side effects) |
| **Privileged-instruction delivery** | ACE driver reads `mov rbx, cr3` as anti-VM probe; Rosetta mis-classifies as `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `#GP` → ACE fails with "driver error 13" | In `segv_handler`, inspect faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior |

Both fixes are general CrossOver-on-Apple-Silicon bugs worth upstreaming to CodeWeavers (reference: WineHQ Bug 45083).

### 2. Anti-Cheat Port (Stage 2 — dw-proton)

Ported from Linux dw-proton (Dawn Winery) to CrossOver's Wine 11.0:

| Module | Contains |
|---|---|
| `ntdll.so` | Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof (defeats tpshell hooking) |
| `ntoskrnl.exe` | 17 backported NT kernel functions (guarded mutexes, process metadata, token ops) |

### 3. Graphics Backend Configuration

**Recommended setup** (October 2026):

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** (never NVIDIA DLSS — causes black screen) |
| **MSync** | Enabled (already configured by `create-bottle.sh`) |

> **120 FPS on Max settings** achieved on M4 Pro with DXMT + `-force-d3d11` + GPTK4.

> **Do NOT enable NVIDIA DLSS** in in-game settings — it causes a complete black screen under DXMT. Use TAAU or AMD FSR3 instead.

### 4. Deployment Pipeline

The complete workflow:

```bash

# 1. Build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → patch → configure → build (~20-60 min)

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh           # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then: CrossOver → Arknights Endfield → Install Application into Bottle

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# Select bottle → GRYPHLINK → dropdown next to Start → "Launch with DirectX 11"

# Or: ./scripts/launch-endfield.sh

```sql

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first.

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Build patched Wine

./scripts/swap-into-crossover.sh   # Deploy into CrossOver copy

./scripts/create-bottle.sh           # Create bottle, install Gryphline launcher

open /Applications/CrossOver_Endfield_Patch.app   # Run the game

# Set bottle backend to DXMT: CX_GRAPHICS_BACKEND=dxmt

# Launch with -force-d3d11 (dropdown next to Start → "Launch with DirectX 11")

# Set upscaling to TAAU or FSR3 (never DLSS)

```text

---

## Troubleshooting Overview

Common failures and fixes:

| Issue | Fix |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 — the swap needs a matching Wine ABI |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| **ACE "driver error 13" comes back** | Verify swap paths and that you launched the *patched* app, not stock CrossOver |
| **Start programs from CrossOver window**, not from `~/Applications/CrossOver/` stubs | Those stubs' signatures don't verify; use the patched app |
| **GRYPHLINK isn't listed in the bottle** | Re-register shortcuts: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **White/blank screen after game update** | Game reset renderer to Vulkan/DX12 — **run in DirectX 11** (launcher dropdown → "Launch with DirectX 11", or `-force-d3d11`) |
| **Vulkan mode: black screen after FPS/V-Sync change** | Force-close wineserver, install patched MoltenVK 1.4.2+, or play in DX11 |
| **Vulkan: bushes/grass render as stretched polygons** | Delete pipeline cache: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher |
| **High Resolution Mode renders white screen** | Leave it off (known issue #2) |
| **Black screen on later launches** | Delete game registry data via CrossOver → *Run Command* → `regedit`; reset in-game settings |
| **Freeze with sound still playing on 16 GB Mac** | Force-quit, free memory, relaunch — memory-pressure freeze (swap past ~6 GB) |
| **Two copies of game running** | Quit both and start one — they fight over same files |

See **[troubleshooting.md](troubleshooting.md)** for complete details.

---

## Graphics & Performance

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### GPTK4 (Highly Recommended)

- **Performance gains:** 120 FPS, ~50% RAM reduction (8–12 GB vs ~16 GB)
- **Installs:** Mount Apple "Evaluation environment for Windows games" DMG; use `GPTK_DIR` env var with `swap-into-crossover.sh`
- **macOS 27 required:** GPTK4 is macOS 27-era software; on macOS 26, stay on bundled D3DMetal 3.0
- **DLSS via MetalFX:** Only available through D3DMetal + GPTK4; DXMT supports TAAU/FSR3 only

> See **[graphics-performance.md](graphics-performance.md)** for full breakdown: per-chip FPS targets, thermal behavior, swap pressure, and optimization tips.

### Performance on 16 GB Macs

- **Memory is the limit, not the GPU.** Unified memory means game's 5–6 GB GPU allocations share the same pool as OS and other apps.
- **Quit other apps** (browsers, Discord,
