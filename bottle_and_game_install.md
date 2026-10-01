# Endfield_FineWine — Installation Guide

**Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.  
This guide covers both the **Patcher.app** (recommended) and the **manual build** path.

> ⚠️ **Platform:** Apple Silicon Macs only (M-series). Intel Macs are **not supported**.  
> **License note:** This repo ships patches and scripts only — you must provide your own licensed copies of CrossOver, Apple's GPTK (optional), and the game.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [System Requirements](#system-requirements)
3. [Prerequisites](#prerequisites)
4. [Method A — Patcher.app (Easiest)](#method-a--patcherapp-easiest-)
5. [Method B — Manual Build & Install](#method-b--manual-build--install-)
6. [Verification](#verification)
7. [Uninstallation](#uninstallation)
8. [Troubleshooting — Common Install Issues](#troubleshooting--common-install-issues-)
9. [Related Documentation](#related-documentation)

---

## Quick Start

```bash

# 1. Clone

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build patched Wine

./scripts/build-wine.sh all

# 3. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle & install Gryphline launcher

./scripts/create-bottle.sh

# → then install the launcher via CrossOver GUI

# 5. Launch

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11"

```text

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[installation.md](installation.md)**.

---

## System Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4 series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **RAM** | 16 GB minimum (24 GB recommended; 16 GB is playable but memory-constrained — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)) |
| **Cooling** | Actively cooled Mac required — **MacBook Air is OFF-LIMITS** (no fans, ~90 °C thermals, heavy stuttering) |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Disk** | ~5 GB for the build tree |
| **Time** | Build ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner |

---

## Prerequisites

### 1. Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools & Homebrew

```bash
xcode-select --install

# Homebrew (Apple Silicon):

/bin/bash -c "$(curl -fsSL https://brew.sh)"
```bash

### 3. Verify CrossOver version

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Must be 26.3 — the swapped modules must match the build's Wine 11.0 ABI

```bash

---

## Method A — Patcher.app (Easiest)

Use the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. Download `FineWine Patcher.app` from the latest release.
2. Mount Apple's **"Evaluation environment for Windows games …"** DMG if you want GPTK4/D3DMetal (the patcher reads it — it is never bundled).
3. Run the patcher; it performs the module swap + re-seal automatically.
4. Create the bottle via CrossOver GUI (Windows 11 64-bit, D3DMetal + DLSS + MSync).
5. Install the Gryphline launcher into the bottle and log in.

> The patcher app bundles the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**). See [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

---

## Method B — Manual Build & Install

### Step 1 — Install build dependencies

```bash
brew install bison mingw-w64 meson pkgconfig
brew install freetype gnutls molten-vk sdl2
```bash

⚠️ **Critical:** Homebrew's `bison` must be ≥ 3.0 and **ahead of macOS's system bison (2.3)** on PATH, or `configure` dies with "Your bison version is too old" — often after a multi-hour build. Verify with `which bison` (must **not** be `/usr/bin/bison`).

### Step 2 — Clone and build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

Or step-by-step (useful if something needs attention):
```bash
./scripts/build-wine.sh deps       # Homebrew deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

Notes:
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only; this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs); we swap only 3 core modules into CrossOver.

### Step 3 — Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Manual alternative** (if you prefer to audit):
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

Patched modules swapped:
| Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

### Step 4 — Create the bottle & install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher:
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- CrossOver → **Arknights Endfield** → *Install Application into Bottle*
- Or via CLI:
  ```bash
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
- Keep the default install location, log in, let the launcher download the game.

### Step 5 — Run the game

**Recommended:** launch via `CrossOver_Endfield_Patch.app` (not stock CrossOver), select the **Arknights Endfield** bottle, double-click **GRYPHLINK**, then use the **dropdown next to Start → "Launch with DirectX 11"**.

Or directly:
```bash
./scripts/launch-endfield.sh            # handles wineserver cleanup, graphics args, debug logging

# or

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Debug logging:** `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only) or `DEBUG=1` (full CrossOver log). Do **not** use `WINEDEBUG` — CrossOver's wrapper overwrites it; pass channels with `--debugmsg` instead.

---

## Verification

After launch, confirm the game reaches the login screen. Verify the patched backend is active:

```bash

# Check the app verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check ntdll.so has the correct rpath

otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# With --debugmsg +process you should see:

# set_graphics_backend using d3dmetal as the graphics backend

```bash

Also see **[installation.md](installation.md)** → Debug logging and **[troubleshooting.md](troubleshooting.md)** for common post-install failures.

---

## Uninstallation

```bash

# Remove the patched CrossOver copy

rm -rf /Applications/CrossOver_Endfield_Patch.app

# Remove the bottle (optional)

rm -rf "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Restore original CrossOver DLL backups (if you kept them)

for f in ntdll.so kernel32.dll ntoskrnl.exe; do
  mv "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/$f.cxorig" \
     "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/$f" 2>/dev/null
done
```bash

---

## Troubleshooting — Common Installation Issues

| Symptom | Cause / Fix |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 — the swap needs a matching Wine ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137** | The bundle's signature seal is broken. Click **Cancel** (not *Move to Trash*), re-run `./scripts/swap-into-crossover.sh`. If you edited files by hand: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE "driver error 13" comes back** | Patched `ntdll.so`/`ntoskrnl.exe` aren't loading — verify swap paths and that you launched the *patched* app. |
| **Start programs from the CrossOver window**, not from per-program stubs in `~/Applications/CrossOver/` — those stubs' signatures don't verify. |
| **GRYPHLINK isn't listed in the bottle** | Re-register shortcuts: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **White/blank screen after a game update** | Game reset renderer to Vulkan/DX12. Use **"Launch with DirectX 11"** or `-force-d3d11`. Do **not** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` (error 1114). |
| **Vulkan black screen after FPS/V-Sync change** | MoltenVK swapchain bug. Kill wineserver: `CX_ROOT="$CXR" "$CXR/bin/wineserver" -k`. Install MoltenVK 1.4.2+ or play in DX11. |
| **Vulkan stretched polygons / blocky lines** | Stale pipeline cache. Delete `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` and relaunch. |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Usually from swapping graphics DLLs or
