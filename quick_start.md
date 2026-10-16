# Endfield_FineWine — Quick Start Documentation

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

> **⚠️ Important:** These patches are provided as-is. While they allow Endfield's anti-cheat to operate on macOS, you take on associated risks. This is compatibility work, not game modification or DRM circumvention.

---

## Quick Start

### Using the Patcher.app

**Recommended approach:** Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Key features of the patcher:**
- Installs Apple's GPTK4 / D3DMetal if you mount the *"Evaluation environment for Windows games …"* DMG
- Creates a double-clickable `Arknights Endfield.app` launcher that opens the Gryphline launcher through the direct wine path
- Handles code-signing and bundle sealing automatically

**Steps:**
1. Download the latest patcher from releases
2. Mount Apple's GPTK4 DMG (optional but recommended for performance)
3. Run the patcher and follow the guided setup
4. Launch the generated `Arknights Endfield.app` to start the game

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

#### Step-by-Step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver Wine source

./scripts/build-wine.sh fetch

# 3. Apply patches

./scripts/build-wine.sh apply

# 4. Configure for 64-bit

arch -x86_64 ./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```bash

#### Deployment into CrossOver

```bash

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

---

## Technical Architecture

### How It Works

Endfield_FineWine solves three independent compatibility layers:

1. **VMProtect/TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DX11)

### Key Innovations

#### Rosetta 2 Bug Fixes

Two novel Rosetta 2 signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP (`0F 1F`) fault**: Rosetta incorrectly faults on VMProtect's multi-byte NOPs. Fixed by decoding instruction length and skipping past the NOP.

2. **Privileged instruction misclassification**: Rosetta treats `mov rbx, cr3` as invalid opcode instead of General Protection Fault. Fixed by inspecting faulting opcode and delivering correct exception.

#### Anti-Cheat Port (from dw-proton)

Ported Linux ACE patches to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines)**: Guarded mutex primitives, process metadata, token & security functions, bug check callbacks, memory & thread tracking.

2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`)**: Spoofs `GetProcAddress` for dispatcher symbols to return int3 stubs, satisfying tpshell hooks.

3. **`NtDelayExecution` via QPC timing (`ntdll.so`)**: Replaces relative waits with high-resolution QueryPerformanceCounter spin loops.

#### Surgical Module Swap Architecture

Instead of replacing the entire CrossOver app, we swap only three core modules:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation Pipeline

#### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

#### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

---

## Installation & Setup

### Requirements

#### System Requirements

- **Mac**: Apple Silicon (M-series) - Intel not supported
- **macOS**: 15 (Sequoia) or newer
- **Rosetta 2**: Required for x86_64 Wine
- **CrossOver**: Version 26.3 (licensed)
- **Disk Space**: ~5 GB for build tree

#### Software Dependencies

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2
```bash

### Build Process

#### Step 1: Clone Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Build Patched Wine

```bash

# Build everything (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

#### Step 3: Deploy into CrossOver

```bash

# This creates /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh
```bash

#### Step 4: Create Bottle

```bash

# Creates "Arknights Endfield" bottle with Windows 11 64-bit settings

./scripts/create-bottle.sh
```javascript

#### Step 5: Install Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Log in and let the launcher download the game

### Running the Game

#### Method 1: Double-Click Launcher App

The installer creates `Arknights Endfield.app` next to the patched CrossOver. This opens the Gryphline launcher through the direct wine path.

#### Method 2: Direct Game Launch

```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Graphics Backend Selection

1. Open CrossOver → select **Arknights Endfield** bottle
2. Go to **Advanced Settings → Graphics**
3. Choose backend: `d3dmetal`, `dxmt`, or `dxvk`
4. Enable **MSync**
5. For DLSS: enable **DLSS (MetalFX)** with D3DMetal or DXMT with NGX fix

---

## Performance

### Hardware Specifications & Real-World Performance

**Tested on:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2.0 / 26.3.0.

#### Performance Targets

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

#### Key Performance Notes

- **CPU Utilization:** Expect CPU to be **completely maxed out** due to Rosetta 2 JIT translation overhead
- **Temperatures:** Expect chip to reach **~90 °C** under sustained play
- **Memory Pressure:** Gameplay performance is CPU and RAM bound, not GPU
- **Swap Pressure:** Even an M4 Pro experiences significant swap pressure under sustained play

### Optimization Tips

1. **Close background applications** before launching (browsers, Discord, etc.)
2. **Use `-force-d3d11`** launch flag (or select "Launch with DirectX 11" in launcher)
3. **Set in-game resolution** to 1080p or use 70–80% render scale to reduce GPU memory pressure
4. **Enable MSync** in CrossOver bottle settings
5. **Use TAAU** or **AMD FSR3** with stock DXMT 0.80 (DLSS needs NGX fix)

---

## Troubleshooting

### Common Issues and Solutions

#### "CrossOver.app is version X, expected 26.3"

**Problem:** The swap needs a matching Wine ABI.  
**Solution:** Install CrossOver 26.3.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.  
**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal it
3. If you edited files manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

#### Launcher opens and immediately closes

**Problem:** The launcher\'s Chromium/QtWebEngine renderer crashes on the GUI path.  
**Solution:** Use the double-clickable `Arknights Endfield.app` launcher instead of the CrossOver GUI Start button.

#### ACE "driver error 13" comes back

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.  
**Solution:** Verify swap paths and ensure you launched the *patched* app.

#### White / blank screen after game update

**Problem:** Game reset renderer to Vulkan/DX12, neither works well under CrossOver 26.3.  
**Solution:** Run the game in DirectX 11 mode:
- Use launcher\'s **Launch with DirectX 11** option
- Or launch with `-force-d3d11` flag

### Debug Logging

To capture debug logs:

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Or invoke wine directly with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --debugmsg "err+all,+seh" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### Performance on 16 GB Macs

**Memory-Pressure Freeze:**
- **Symptoms:** Game freezes while sound continues playing, main thread at ~100% CPU, GPU memory collapses from 5.4 GB to 0.4 GB
- **Solution:** Force-quit, free memory, relaunch
- **Prevention:** Close other apps before playing, monitor swap usage

**Settings that work on 16 GB:**
- Graphics Quality: Very Low → customized
- Resolution: 1800×1169 fullscreen
- FPS: 120, V-Sync off
- Texture Quality: Medium (main memory lever)
- Shadow Quality: Very Low
- Volumetric effects: Off/Low
- **DLSS:** Use DLAA (native-resolution AA) or FSR3 Native AA

---

## License

### Scripts and Documentation

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)

### Patches

- **Patches (`patches/`):** These are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights.

### Build Artifacts

- Built artifacts (e.g., `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

---

## Contributing

### Upstream Contributions

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

### Project Improvements

- PRs to improve build/deploy scripts
- Packaging improvements (e.g., a CXPatcher-style overlay)
- Testing on more chips/macOS versions

### Mod Support

This project supports **XXMI/EFMI modding** through the `[System] proxy_d3d11` chain option. See [mod-injection/](mod-injection/) for details.

---

## Quick Reference Commands

### Essential Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Capture debug logs

DEBUG=light ./scripts/launch-endfield.sh

# Reapply settings to existing bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts
