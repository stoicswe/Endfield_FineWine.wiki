# Executive Summary — Endfield_FineWine Wiki

> **Status (2026-09-23): ✅ Working.** Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14](14-performance-on-16gb-macs.md)).

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** (Gryphline / Tencent) to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project solves three independent compatibility layers:

1. **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) — anti-tamper exception handling
2. **ACE Anti-Cheat Expert** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`) — user-mode and kernel-mode anti-cheat
3. **Graphics translation pipeline** — DirectX 11/Vulkan → Apple's D3DMetal / Metal via DXMT or MoltenVK

The project was previously considered impossible: CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This repository is the first known working setup, plus the full engineering write-up of how it was found.

### What This Project Provides

- **Patched Wine modules** (3 core DLLs swapped into CrossOver): `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
- **Build and deployment scripts** for automating the entire workflow
- **Comprehensive documentation** covering every aspect of the compatibility layer
- **Graphics backend configuration** (DXMT, D3DMetal, DXVK options)
- **Optional GPTK4/D3DMetal 4 upgrade** for improved performance
- **Troubleshooting guides** for common failures

> **Important:** This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You bring your own licensed copies of each.

### Project Website

- **[endfield-finewine.web.app](https://endfield-finewine.web.app)** — official project site with releases and documentation

## Current Status

| Metric | Value |
|---|---|
| **Verified Hardware** | Apple M4 Pro (24 GB), M3 (24 GB), base M4 (16 GB) |
| **macOS Versions** | 27.0 (Sequoia), 26.5 (Tahoe) |
| **CrossOver Version** | 26.3.0 (specifically required for Wine ABI matching) |
| **Performance (M4 Pro, Max Settings)** | ~120 FPS using DXMT + `-force-d3d11` + TAAU |
| **Launch State** | Game reaches login screen and is playable |
| **Anti-Cheat** | ACE fully passes — no more `driver error 13` |
| **Graphics Backend** | Recommended: DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` |

### Key Achievements (2026)

| Milestone | Date | Description |
|---|---|---|
| **Stage 1 — Protector Fix** | 2026-07-14 | Rosetta 2 NOP-skip (`0F 1F`) + privileged-instruction fix in `signal_x86_64.c` — protector runs, ACE loads |
| **Stage 2 — dw-proton Port** | 2026-01-26 | int3 `KiUser*Dispatcher` spoof, ntoskrnl em-backports, QPC timing reimplementation |
| **ACE-CORE Regression Fix** | 2026-10-15 | Downstream fork (`mary-ext/crossover-wine-endfield`) solves `0x65636157` bugcheck + `lsass.exe` requirement |
| **Full Working Solution** | 2026-09-23 | Endfield launches, passes ACE, renders through D3DMetal to login screen |

## System Requirements

### Hardware

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M3 Pro or better |
| **Unified Memory** | 16 GB | 24 GB+ (for Max Settings ~120 FPS) |
| **Storage** | ~5 GB for build tree | — |

### Software

| Requirement | Version / Notes |
|---|---|
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from CodeWeavers) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The Game** | Licensed Arknights: Endfield, installed via Gryphline launcher |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation generates intense heat (up to ~90 °C), causing severe thermal throttling.

### Build Dependencies

```bash

# Install via Homebrew

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # must NOT be /usr/bin/bison
```html

> **Note:** The `cx-llvm` bottle is reported unavailable (GabLeRoux issue #51, May 2025). If unavailable, you must compile bundled `clang/llvm` from the CrossOver source tarball yourself.

## Quick Start — Getting the Game Running

### Using the Patcher.app (Recommended)

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Run Automated Setup…** — this does the whole fresh install:
  - Creates the patched CrossOver copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (requires mounted DMG)
  - Asks you to download the Gryphline installer
  - Creates the bottle with correct settings (Windows 11 64-bit, D3DMetal + DLSS + MSync)
  - Starts the Gryphline installer
3. **Launch the game** from the Gryphline launcher, choosing **Launch with DirectX 11** from the dropdown next to Start.

> **Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher. CrossOver stamps every program launcher with the creating app's bundle identifier, so a bottle or launcher made in the stock app keeps opening the stock CrossOver.

### Manual Build and Installation

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # builds patched Wine (deps → fetch → patch → configure → build)

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh   # deploys patched modules into /Applications/CrossOver_Endfield_Patch.app

# 3. Create the bottle

./scripts/create-bottle.sh         # creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# 4. Install the game

# - Download Windows Gryphline launcher from endfield.gryphline.com

# - Use CrossOver → Arknights Endfield → Install Application into Bottle

# - Log in, let launcher download the game

# 5. Run the game

# - Start from Gryphline launcher → choose "Launch with DirectX 11"

# - Or use: ./scripts/launch-endfield.sh

```yaml

> **Full requirements, manual deployment, bottle/Gryphline setup, and launch options:** see [installation.md](installation.md).

## Graphics Backend Configuration

### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended. DXMT is independent of D3DMetal/GPTK payload |
| **Launch Flag** | `-force-d3d11` | Required — Endfield defaults to Vulkan/DX12, which fail under CrossOver |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** | Performance gains (120 FPS, 50% RAM reduction) achieved with GPTK4 |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix | Stock DXMT 0.80 needs NGX fix for DLSS; use TAAU/FSR3 until fix is included |
| **MSync** | `1` (enabled by `create-bottle.sh`) | Mach-semaphore sync — keep enabled unless launcher crashes |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

> **DLSS under DXMT:** Stock CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing black screen. Use **TAAU** or **AMD FSR3** with that build. DLSS works through MetalFX when DXMT includes the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235).

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior. On macOS 26, stay on bundled D3DMetal 3.0.

### Selecting a Backend in CrossOver 26

CrossOver 26's Advanced Settings expose five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

- **GUI setting:** Advanced Settings → Graphics → select desired backend
- **`cxbottle.conf` keys:** `CX_GRAPHICS_BACKEND` (verified 2026-09)
- **MSync:** Enable in bottle settings (already configured by `create-bottle.sh`)
- **DLSS toggle:** D3DMetal + `D3DM_ENABLE_METALFX=1` or DXMT + `DXMT_ENABLE_NVEXT=1`

> **The `cxbottle.conf` keys (verified 2026-09 against CrossOver 26.3.0):**
> - `CX_GRAPHICS_BACKEND` → `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto
> - `D3DM_ENABLE_METALFX` → `1` (enables DLSS via MetalFX in D3DMetal)
> - `DXMT_ENABLE_NVEXT` → `1` (enables DLSS through MetalFX in DXMT)
> - `WINEMSYNC` → `1` (enables MSync)
> - `ROSETTA_ADVERTISE_AVX` → no key needed; CrossOver's `bin/wine` wrapper sets it to `1`

> **Performance notes:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to **50% reduction**, making the game viable on 16 GB machines with headroom to spare.

## Known Issues & Workarounds

### Common Failures and Fixes

| Issue | Cause | Fix |
|---|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken code-signature seal | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle |
| **White/blank screen after game update** | Game resets renderer to DirectX 12 | Run game with **DirectX 11** — launcher dropdown "Launch with DirectX 11", or `-force-d3d11` |
| **DLSS turns scene black** | DXMT 0.80 NGX resource-parameter bug | Use **TAAU** or **AMD FSR3**; or use DXMT build with [NGX fix](https://github.com/3Shain/dxmt/pull/235) |
| **Vulkan mode goes black after FPS change** | Stock MoltenVK 1.2.10 swapchain recreation bug | Upgrade to **MoltenVK 1.4.2** (default in `swap-into-crossover.sh`) |
| **Bushes/grass render oddly after MoltenVK update** | Stale Vulkan pipeline cache | Delete `vulkan_pso_cache.bin` manually and
