# Endfield_FineWine Installation Documentation

## Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on Apple Silicon macOS. This documentation covers the complete installation, build, and deployment process.

> ⚠️ **Important:** This project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must bring your own licensed copies of each.

> **Scope & ethics:** Own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention.

---

## System Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, or M4 series)
- **Intel-based Macs are not supported**

### macOS

- **macOS 15 (Sequoia) or newer** — tested on macOS 27.0 and macOS 26.5
- Rosetta 2 is required for x86_64 Wine under Apple Silicon

### CrossOver

- **CrossOver 26.3 specifically** (the swapped modules must match the build's Wine 11.0 ABI)
- Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)

### Dependencies

| Dependency | Requirement |
|---|---|
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Build tools** | `bison` (≥3.0), `mingw-w64`, `meson`, `pkg-config`, `flex`, `make` |

### Disk & Time

- **~5 GB** for the build tree
- **Build time**: ~20–60 minutes on a 10-core M4, longer on fewer cores
- 16 GB RAM recommended (24 GB tested and verified)

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation generates intense heat (~90°C+).

---

## Quick Start — Using the Patcher.app

The simplest method uses the [FineWine Patcher.app](https://github.com/stoicswe/Endfield_FineWine/releases):

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Choose "Automated Setup..."** — this:
  - Creates the patched CrossOver copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (requires mounted DMG)
  - Creates the bottle with Windows 11 64-bit, D3DMetal + DLSS + MSync
  - Starts the Gryphline installer
3. **Launch the game** from the Gryphline launcher with **"Launch with DirectX 11"** selected

> ⚠️ **Fresh installs: order matters.** Patch CrossOver first, then create the bottle and install the Gryphline launcher. Stock CrossOver launchers keep opening the stock app.

### Manual Build and Installation

For full control or auditability, follow the manual build process.

### 1. Clone and Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

**Notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs)
- Only 3 core modules are swapped into CrossOver

### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Re-seals the bundle with an ad-hoc signature
- Moves it to `/Applications/CrossOver_Endfield_Patch.app`

**Manual alternative:**
```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap the 3 patched modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for D3DMetal initialization

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 3. Create the Bottle and Install the Game

```bash

# Create the bottle with the patched app

./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install the Gryphline launcher

# 1. Download Windows launcher from endfield.gryphline.com

# 2. Use CrossOver → Arknights Endfield → Install Application into Bottle

# (or: /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe)

# 3. Keep default install location, log in, let launcher download the game

```javascript

> ⚠️ **Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install: creates patched copy, offers optional GPTK4/D3DMetal 4, creates bottle, starts installer.

### 4. Run the Game

**Primary method — through the launcher:**
1. Open the Gryphline launcher from the patched CrossOver's bottle page (**Start**)
2. Choose **"Launch with DirectX 11"** from the dropdown next to Start

**Direct launch (unsupported, for reference only):**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> ⚠️ **Not supported:** starting `Endfield.exe` directly with `scripts/launch-endfield.sh` can stop at a black window on recent game builds.

### 5. Debug Logging

```bash

# Light log (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# With debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Logs land in `~/endfield-debug/<timestamp>/cxlog.txt`.

---

## Graphics Backends & Configuration

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **MSync** | On (already configured by `create-bottle.sh`) |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |

> ⚠️ **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

### DLSS under DXMT

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. DLSS causes black screen until the NGX resource-parameter fix is included.
- **DXMT with the fix** (proposed in [3Shain/dxmt#235]): DLSS upscaling works through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy:** GPTK4 patch improves Metal shader compilation, benefiting DXMT
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper chains through DXMT's D3D11 implementation
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK)
5. **Dramatically lower memory usage:** ~8–12 GB RAM vs D3DMetal's ~16 GB — up to **50% reduction**

---

## Troubleshooting

### Common Failures & Fixes

| Issue | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files by hand, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Verify the swap paths and that you launched the *patched* app |
| **Bottle launcher opens stock CrossOver** | Delete stock app's launchers from `~/Applications/CrossOver/...` and re-create from `CrossOver_Endfield_Patch.app` |
| **Game runs but log shows `err:ntoskrnl:KeBugCheckEx`** | This may be harmless — `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks and a background watchdog waits 1 s, then bug-checks `ExitProcess()`-ing its `winedevice` host |
| **Launcher opens then immediately closes** | Use the direct `wine` path instead of the GUI's Start button: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **White/blank screen after game update** | Game reset renderer to DirectX 12 → **run in DirectX 11** via launcher's "Launch with DirectX 11" or `-force-d3d11` |
| **Black screen on later launches** | Delete game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `...\\Gryphline\\sdk_data\\...`) and log in again |
| **DLSS turns scene black** | CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug → use **TAAU** or **AMD FSR3**. DLSS works only with the fix proposed in [3Shain/dxmt#235] |

### Performance Issues on 16 GB Macs

- **Quit other apps** before playing — browsers, chat, Creative Cloud, AI assistants
- **Lower texture quality** first if large areas hitch or freeze (textures live in unified memory)
- **Cap frame rate** at 60 FPS for steadier pacing
- **Enable MSync** in bottle settings (already configured)
- **Watch for memory-pressure freeze:** if swap climbs past ~6 GB with free memory near zero, force-quit and relaunch

### MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal-throttling. **Actively cooled Mac (Pro, Studio, mini) is required.**

---

## NotProton Integration (Steam)

### Register FineWine in NotProton

```bash
./scripts/notproton-register.sh
```bash

The script:
1. Locates your patched CrossOver app
2. Verifies anti-cheat modules are present
3. Stages the runner into NotProton's directory
4. Creates the Steam compatibility tool entry

### Configure Steam

1. **Restart Steam** completely (`⌘Q`) and relaunch
2. **Select compatibility tool:** Right-click game → Properties → Compatibility → Force specific tool → select "CrossOver 26.3 - Endfield FineWine - Rosetta"
3. **Set launch options:** `-force-d3d11`
4. **
