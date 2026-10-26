# Swapping into CrossOver — Engineering Reference

> **Page:** `swapping_into_crossover.md`  
> **Section:** Engineering Reference  
> **Project:** Endfield_FineWine  
> **Last Updated:** 2026-09-23  

This document provides comprehensive engineering guidance for swapping a patched Wine build into CrossOver on Apple Silicon macOS. It covers the complete deployment pipeline, code-signing requirements, and troubleshooting for the Endfield_FineWine project.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Build the Patched Wine](#build-the-patched-wine)
4. [Deploy into CrossOver](#deploy-into-crossover)
5. [Create the Bottle and Install the Game](#create-the-bottle-and-install-the-game)
6. [Run the Game](#run-the-game)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)

---

## 1. Overview

The Endfield_FineWine project provides a custom-patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS. The core mechanism involves:

- Building a minimal 64-bit-only Wine from CrossOver 26.3 source
- Applying three surgical module patches (Rosetta 2 fixes, ACE anti-cheat spoofs, timing fixes)
- Swapping these modules into a copy of CrossOver.app
- Code-signing and sealing the modified bundle

This process is necessary because CrossOver's standard Wine cannot handle Endfield's VMProtect/TenProtect protector layer and ACE anti-cheat on macOS. The swapped modules provide:

| Module | Purpose |
|--------|---------|
| `ntdll.so` | Rosetta 2 signal handling: `0F 1F` NOP skip, privileged `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` |
| `kernel32.dll` | `KiUser*Dispatcher` int3 stub spoof to defeat tpshell environment probes |
| `ntoskrnl.exe` | 17 backported NT kernel functions for ACE driver compatibility |

> **Note:** Only these three modules are swapped; all other Wine components (graphics, audio, window management) remain stock CodeWeavers binaries.

---

## 2. Prerequisites

### Hardware & OS

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) |

### Software Dependencies

```bash

# Xcode CLT

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

brew install bison gnutls mingw-w64 pkg-config git make flex

# Verify bison version (must be ≥ 3.0)

which bison    # Must NOT be /usr/bin/bison
```bash

### Project Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Ensure you have the latest release patcher

# https://github.com/stoicswe/Endfield_FineWine/releases

```bash

---

## 3. Build the Patched Wine

### Single-Step Build

```bash
./scripts/build-wine.sh all
```python

This performs the full pipeline: dependencies → source fetch → patch application → configure → build.

### Step-by-Step (for troubleshooting)

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches

./scripts/build-wine.sh apply

# 4. Configure (64-bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5. Build Wine

./scripts/build-wine.sh build
```yaml

### Build Notes

- **No `cx-llvm` / `win32on64` needed:** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain
- **Minimal build:** No bundled fonts/TLS/graphics libs — only 3 core modules are swapped later
- **Patch set:** See `patches/README.md` for what each patch does
- **Build time:** ~20–60 min on a 10-core M4

---

## 4. Deploy into CrossOver

### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the bundle with an ad-hoc signature
4. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

### Manual (Audit-Friendly)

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

# ntdll.so needs CrossOver's lib64 rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle (keeps nested CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why Re-Seal Instead of Stripping the Seal?

- A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed by macOS
- Re-sealing preserves CodeWeavers' nested signatures and your app's entitlements
- Details: `05-swapping-into-crossover.md → Verified recipe`

### Patched Module Responsibilities

| Module | Location in CrossOver | Contains |
|--------|----------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## 5. Create the Bottle and Install the Game

### Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

> **Critical:** Create the bottle with the **patched** app, after patching. CrossOver writes the creating app's bundle identifier into launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app.

### Configure Bottle Settings (GUI)

After creating the bottle:
1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Set Graphics → **D3DMetal** (or DXMT for `-force-d3d11`)
4. Set DLSS → **on** (or TAAU/FSR3 on stock DXMT 0.80)
5. Set MSync → **on** (recommended)

### Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep the default install location
4. Log in and let the launcher download the game

> **Alternative:** The Patcher's **Automated Setup…** does the whole fresh install: creates the patched copy, offers optional GPTK4/D3DMetal 4, creates the bottle, and starts the installer.

### Bottle Configuration Keys (from `cxbottle.conf`)

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

---

## 6. Run the Game

### Launch Script

```bash
./scripts/launch-endfield.sh
```bash

### Direct Wine Invocation

```bash

# Easy path: launch via the script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Launcher vs. Direct Launch

| Method | When to Use |
|--------|-------------|
| **Gryphline launcher** (`Start` button) | Only for initial install/update. Launcher's Chromium/QtWebEngine renderer crashes on the GUI path — use the direct `wine` path instead |
| **Direct `Endfield.exe`** | After installation, start the game directly — the game has its own login screen, which skips the launcher entirely and adds `-force-d3d11` |
| **`scripts/launch-endfield.sh`** | Recommended: handles wineserver cleanup, graphics args, and debug logging |

### Debug Logging

```bash

# Light: Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full: the full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct invocation with debug channels:

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "Endfield.exe"
```bash

---

## 7. Troubleshooting

### Common Failures & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Swap needs a matching Wine ABI | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Patched bundle's signature seal is missing/broken | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| **ACE "driver error 13" comes back** | Patched `ntdll.so`/`ntoskrnl.exe` aren't loading | Verify the swap paths and that you launched the *patched* app |
| **Clicking a bottle's program opens the *stock* CrossOver** | CrossOver bakes the creating app's bundle identifier into launchers | Quit both apps, delete stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** |
| **Game runs, but log shows `KeBugCheckEx 65636154`** | Harmless for gameplay — ACE-CORE arms its process/thread/image callbacks | See `14-ace-core-regression.md §13.9` for details |
| **White/blank screen after game update** | Game reset renderer to DirectX 12, which fails under CrossOver 26.3 | Re-select DirectX 11 via launcher dropdown or `-force-d3d11` flag |
| **Game runs, but log shows `err:ntoskrnl:KeBugCheckEx 65636157`** | New ACE-CORE driver bugcheck — fixed by `ace-core/0001–0014` patches | Ensure `ace-core` patches are applied; see `14-ace-core-regression.md` |

### Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

- Nested binaries keep CodeWeavers' Developer ID signatures
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`

### Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both original `CrossOver.app` and `CrossOver_Endfield_Patch.app` interchangeable. To isolate the patched environment:

1. Change `CFBundleIdentifier` in `Contents/Info.plist` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length to stock)
2. Patch the seed launcher templates (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) to target `com.codeweavers.CrossOvEF`
3. Newly created app launchers from the patched CrossOver automatically target `com.codeweavers.CrossOvEF`

---

## 8. Related Documentation

| Document | Topic |
|----------|-------|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), optional GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures
