# Building CrossOver Wine for Endfield_FineWine

## Overview

This documentation guides you through building a custom-patched CrossOver Wine for running **Arknights: Endfield** on Apple Silicon macOS. The process involves compiling Wine from source, applying compatibility patches, and deploying the result into a CrossOver application bundle.

**Note:** This documentation assumes you have an Apple Silicon Mac (M-series), macOS 15 (Sequoia) or newer, and a licensed copy of CrossOver 26.3.

---

## Prerequisites

### Hardware

- Apple Silicon Mac (M1, M2, M3, or M4 series)
- macOS 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5

### Software

- **CrossOver 26.3** licensed from [CodeWeavers](https://www.codeweavers.com/crossover)
- **Rosetta 2** required for x86_64 Wine under Apple Silicon
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Xcode Command Line Tools**
  ```bash
  xcode-select --install
```bash
- **Homebrew** package manager
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Dependencies

Install required build tools via Homebrew:
```bash
brew install bison flex mingw-w64 pkg-config git make
```bash

> ⚠️ **Critical:** Ensure `bison` version ≥ 3.0. Homebrew's system `bison` (v2.3) will cause configure to fail. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

---

## Repository Setup

Clone the Endfield_FineWine repository:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

The repository contains:
- `patches/` — Wine patches (LGPL-2.1-or-later, dw-proton provenance)
- `scripts/` — Build, swap, bottle, and launch scripts
- `docs/` — Engineering reference documentation
- `project-information/` — Detailed technical write-ups

---

## Building the Patched Wine

### One-Step Build

The simplest approach uses the provided build script:

```bash
./scripts/build-wine.sh all
```bash

This performs all steps automatically: dependency installation, source fetching, patch application, configuration, and compilation.

### Step-by-Step Build

For auditing or troubleshooting, build manually:

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only Wine under Rosetta 2 host

./scripts/build-wine.sh configure

# 5. Build Wine (make -j, ~10 min on 10-core M4)

./scripts/build-wine.sh build
```yaml

**Build notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). We swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md)

---

## Deploying into CrossOver

### Scripted (Recommended)

The swap script automates module replacement, code-signing, and launcher creation:

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
5. Creates a double-clickable **`Arknights Endfield.app`** beside it that launches the game directly

### Manual Deployment

If you prefer to do it by hand (e.g., to understand or audit it):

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify it BEFORE the first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

Prefer a GUI? The [FineWine Patcher.app](../patcher-app/README.md) does the same module swap + re-seal without any developer tools.

---

## Creating the Bottle and Installing the Game

### Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into it:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or run `wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`)
3. Keep the default install location, log in, and let the launcher download the game

> **Prefer the GUI for the bottle too?** Create a *Windows 11 64-bit* bottle named `Arknights Endfield` and set Graphics → D3DMetal, DLSS → on, MSync → on. `UPDATE=1 ./scripts/create-bottle.sh` re-applies the settings to an existing bottle.

### Troubleshooting Bottle Creation

- If the launcher crashes under Rosetta with leftover Wine processes, disable MSync:
  ```bash
  MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
- If the Gryphline launcher's Chromium renderer crashes (known issue — see [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)), use the direct `wine --cx-app` path instead of the GUI's Start button.

---

## Running the Game

### Double-Click the Launcher

Double-click **`Arknights Endfield.app`** next to the patched CrossOver. This opens the Gryphline launcher through the direct wine path (the launcher's Chromium renderer crashes under the GUI's Start button, but stays up via this path).

### Direct Game Launch (Skip the Launcher)

Once installed, start the game directly (bypasses the launcher entirely):

```bash

# Using the launch script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Why an alias at all?** The launcher's Chromium web UI crashes when started from the CrossOver app's bottle **Start** button, but it stays up when started via the direct `wine --cx-app` path this app uses — [docs/15](project-information/15-launcher-qtwebengine-crash.md).

### Debug Logging

To capture a debug log:

```bash
DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only — cheap enough to leave on while playing
DEBUG=1 ./scripts/launch-endfield.sh        # The full CrossOver log — heavy
```bash

Or pass channels with `--debugmsg` on a direct `bin/wine` call:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+loaddll,+module" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

---

## Graphics Backend Configuration

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |

> ⚠️ **GPTK4 (Game Porting Toolkit v4) is highly recommended.** The performance gains documented here (120 FPS, ~50% less RAM) were achieved with the GPTK4 patch installed. Without GPTK4, you may see significantly worse performance and shader translation issues. Mount the Apple "Evaluation environment for Windows games" DMG and use the patcher or `swap-into-crossover.sh` to install it.

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT: Stock and Patched Builds

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. FineWine 1.2.3 updates Wine and MoltenVK while retaining the source CrossOver app's DXMT modules, so installing that release alone leaves this bug in place.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

For a stock installation, follow the upstream PR and CrossOver release notes for inclusion of the fix.

---

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3 specifically.

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

If you edited files inside the patched app by hand, re-seal it:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify
