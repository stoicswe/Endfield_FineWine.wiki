# Quick Start

Get **Arknights: Endfield** running on your Apple Silicon Mac. This guide covers the fastest path (using the pre-built patcher) and the manual build route.

---

## Table of Contents

1. [Using the Patcher.app](#using-the-patcherapp)
2. [Manual Build and Installation](#manual-build-and-installation)
3. [Creating the Game Bottle](#creating-the-game-bottle)
4. [Running the Game](#running-the-game)
5. [Performance Expectations](#performance-expectations)
6. [Troubleshooting](#troubleshooting)
7. [Next Steps](#next-steps)

---

## Using the Patcher.app

The fastest way to get started is with the pre-built **FineWine Patcher.app**. No compilation or manual configuration required.

### What you need

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel Macs are not supported. |
| **macOS** | 15 (Sequoia) or newer |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **The game** | A licensed copy of Arknights: Endfield via the [Gryphline launcher](https://endfield.gryphline.com) |
| **GPTK4** *(recommended)* | Apple's Game Porting Toolkit 4 for best performance — [download from Apple](https://developer.apple.com/games/game-porting-toolkit/) |

### Steps

1. **Download the patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

2. **Mount the GPTK DMG** (if you have it): Mount the *"Evaluation environment for Windows games …"* DMG from Apple's Game Porting Toolkit. The patcher can install GPTK4's D3DMetal into your CrossOver copy — it is never bundled or redistributed, only read from the copy you supply.

3. **Open FineWine Patcher.app** and follow the on-screen steps:
  - It will locate your CrossOver installation
  - Swap in the patched Wine modules (anti-cheat fixes)
  - Optionally install GPTK4 / D3DMetal
  - Create the game bottle
  - Re-seal the bundle with an ad-hoc signature

4. **Install the game**: Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com), install it into the "Arknights Endfield" bottle via CrossOver's GUI, log in, and let the launcher download the game files.

5. **Launch**: Open `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver), select the **Arknights Endfield** bottle, and start **GRYPHLINK**.

> **⚠️ Important:** Always launch through `CrossOver_Endfield_Patch.app` — the stock CrossOver app does not have the anti-cheat fixes and will fail.

---

## Manual Build and Installation

If you prefer to build from source or need a custom configuration, follow these steps.

### Dependencies

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

### Clone and Build

```bash

# 1. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step by step for finer control:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Deploy into CrossOver

```bash

# Swap the patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Optionally installs GPTK4's D3DMetal if `GPTK_DIR` is set
- Re-seals the bundle with an ad-hoc signature
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

For GPTK4 integration:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Manual Module Swap (for auditing)

If you prefer to do it by hand:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal), then ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## Creating the Game Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into the bottle:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver: **Arknights Endfield** → *Install Application into Bottle*
3. Select the downloaded `GRYPHLINK_<version>.exe`
4. Keep the default install location
5. Log in and let the launcher download the game

Alternatively, use the command line:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

---

## Running the Game

### From the Gryphline Launcher (recommended)

1. Open **`CrossOver_Endfield_Patch.app`** — not the stock `CrossOver`
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**

> **⚠️ Critical:** The plain **Start** button uses the default Vulkan renderer, which is experimental. Always use **"Launch with DirectX 11"** for reliable rendering.

### Direct Launch (alternative)

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Graphics Settings

| Setting | Recommended Value |
|---|---|
| **Renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | TAAU or AMD FSR3 |
| **DLSS** | ❌ **Do NOT enable** — causes black screen under DXMT |
| **GPTK4** | Highly recommended |

---

## Performance Expectations

Tested on an **Apple M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3:

| Configuration | Expected FPS |
|---|---|
| Max Settings, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** |
| Medium, D3DMetal fallback | ~60 FPS |
| Base M1/M2/M3/M4 (16 GB), Medium/Low | ~45–60 FPS |

**⚠️ MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling.

**Memory:** Expect ~8–12 GB RAM usage with GPTK4 (~50% reduction vs without). Close background applications (browsers, Discord, etc.) before launching.

See [docs/performance.md](performance.md) for the full breakdown.

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run:

```bash
./scripts/swap-into-crossover.sh
```bash

If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### White / blank screen

The game shipped an update that reset its renderer to Vulkan or DirectX 12. **Fix:** Run the game in **DirectX 11** — use the launcher's **"Launch with DirectX 11"** option or pass `-force-d3d11`.

### NVIDIA DLSS causes black screen

Do **NOT** enable NVIDIA DLSS in the graphics settings under DXMT. Use **TAAU** or **AMD FSR3** instead.

### "unityplayer.dll missing or corrupt" (error 1114)

A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

Leave **High Resolution Mode** off in the bottle's Advanced Settings.

### ACE "driver error 13"

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the *patched* app.

### Start programs from the CrossOver window

Do **not** use the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`. Those stubs' signatures don't verify, and macOS can report them as damaged. Always start from the main CrossOver window.

### Two copies of the game running

Quit both and start one. They fight over the same files.

### Something else?

Capture a failure log with `scripts/01-capture-failure.sh` and open an issue.

See [docs/troubleshooting.md](troubleshooting.md) for the complete troubleshooting guide.

---

## Next Steps

| Topic | Documentation |
|---|---|
| **Full installation guide** | [docs/installation.md](installation.md) |
| **Graphics & performance tuning** | [docs/performance.md](performance.md) |
| **16 GB Mac performance** | [docs/14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Technical architecture deep dive** | [docs/technical.md](technical.md) |
| **Troubleshooting** | [docs/troubleshooting.md](troubleshooting.md) |
| **Modding (EFMI/XXMI)** | [mod-injection/README.md](mod-injection/README.md) |

---

## License & Disclaimer

⚠️ These patches for Crossover are provided as-is. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches (Wine modifications):** [LGPL-2.1-or-later](patches/README.md)
- **dw-proton stage-2 patches:** retain their upstream authors' rights

See the [README](../README.md) for the full license and ethics statement.
