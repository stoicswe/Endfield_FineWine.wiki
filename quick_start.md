# Endfield_FineWine — Quick Start

> **Welcome to Endfield_FineWine!** This guide gets Arknights: Endfield running on Apple Silicon macOS through a custom-patched CrossOver Wine. Follow the steps below to build, deploy, and launch the game.

> ⚠️ **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

## 📋 Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on **27.0** and **26.5** |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |

## 🛠️ Method 1: Using the Patcher.app (Recommended)

The easiest path — the patcher handles building, deploying, and bottle creation.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Run the patcher** and choose one of:
  - **Create Patched Copy…** — produces a patched CrossOver on its own (with a progress window).
  - **Automated Setup…** — does the whole fresh install: creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (never bundled; reads from a mounted Apple DMG), asks you to download the Gryphline installer, reviews bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle, and starts the installer.
3. **Once installed**, start the game from the Gryphline launcher with **Launch with DirectX 11** (dropdown next to the Start button). Do **not** start `Endfield.exe` directly with `scripts/launch-endfield.sh` — this is not supported and can stop at a black window on recent game builds.

> 💡 **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend (3.0 → 4). It is **not** loaded by DXMT. If using DXMT (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 is unnecessary — use TAAU or AMD FSR3 for upscaling on stock DXMT 0.80.

## 🛠️ Method 2: Manual Build and Installation

For a fully auditable deployment or custom configuration.

### 1. Clone and build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-step build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, …
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs). We swap only 3 core modules into CrossOver, which provides everything else.
- Full patch set and per-patch descriptions: [patches/README.md](../patches/README.md).

### 2. Deploy into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Manual:**

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath for cxcompatdb → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify before first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> ⚠️ **Why re-seal instead of stripping the seal?** A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed. The verified recipe ensures the app passes `codesign --verify --deep --strict` before first launch.

### 3. Create the bottle and install the game

> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it:

```bash

# Use CrossOver's GUI: Arknights Endfield → Install Application into Bottle

# Or via CLI:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Keep the default install location, log in, and let the launcher download the game.

> **Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install: it creates the patched copy, offers an optional **GPTK4 / D3DMetal 4** replacement, creates the bottle (name, backend, MSync and upscaler are editable), and starts the installer you downloaded.

> **To enable MSync:** `MSYNC=1` is the default. If the launcher crashes under Rosetta with leftover Wine processes, disable MSync: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh`.

> **To enable the Metal HUD overlay:** `METAL_HUD=1 ./scripts/create-bottle.sh` (or toggle it in the patcher app under **Tools → Metal HUD…**).

### 4. Run the game

Start the game from the Gryphline launcher, which also installs and updates it.

- **Open the launcher** from the patched CrossOver's bottle page (**Start**).
- **Choose "Launch with DirectX 11"** from the dropdown next to Start.

> **If the launcher's window closes immediately**, start the launcher through the `wine` command instead (its Chromium/QtWebEngine renderer crashes on the GUI path, unrelated to ACE):

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Direct game launch (unsupported):** Starting `Endfield.exe` directly, without the Gryphline launcher, is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only:

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Debug logging:** To capture a debug log from the launcher, add `--debugmsg` to the `wine` command (e.g. `--debugmsg err+all`). The script's `DEBUG=light ./scripts/launch-endfield.sh` (W
