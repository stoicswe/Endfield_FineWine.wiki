# Swapping into CrossOver — Engineering Reference

**Page:** `05-swapping-into-crossover.md`  
**Section:** Engineering Reference  
**Project:** Endfield_FineWine  
**Last Updated:** 2026-09-23  

---

## Overview

This page documents the **surgical module-swap technique** used to inject patched Wine modules into a CrossOver application bundle on Apple Silicon macOS. The goal is to replace three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with patched equivalents that enable **Arknights: Endfield** to pass its anti-cheat checks and reach the login screen.

The patched Wine is **x86_64** (running under Rosetta 2), not native arm64. This is intentional — the load-bearing anti-cheat patches (notably the `KiUser*Dispatcher` int3 spoof) are guarded by `#ifdef __x86_64__` and only compile into an x86_64 build.

> **⚠️ Key Principle:** We do **not** rebuild the entire CrossOver app. Instead, we build a minimal 64-bit-only Wine from source and swap **only the three patched modules** into an existing CrossOver 26.3 copy. CrossOver provides D3DMetal, fonts, TLS, and all other libraries.

---

## 1. Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **CrossOver** | **26.3** specifically (licensed, from CodeWeavers) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk** | ~5 GB for the build tree |
| **Time** | Build ~10 min on 10-core M4; swap + sign ~2 min |

---

## 2. Build the Patched Wine

The build is performed via the project's shell scripts. The recommended single-command approach:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # deps → fetch → patch → configure → build (~20–60 min)
```bash

### Step-by-Step (for auditing or troubleshooting)

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps       # bison, mingw-w64, meson, pkg-config, ...

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch      # downloads ~142 MB source tarball

# 3. Apply all 24 patches

./scripts/build-wine.sh apply      # git apply all patches (verified clean)

# 4. Configure (64-bit only, under Rosetta host)

./scripts/build-wine.sh configure  # --enable-win64, arch -x86_64

# 5. Build

./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

**Notes:**

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only. A 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the unavailable patched CrossOver clang.
- The patch set and what each patch does: [`patches/README.md](../patches/README.md).
- **#1 documented failure:** `bison` must be ≥ 3.0 and ahead of macOS system bison (2.3) on PATH, or configure dies with "Your bison version is too old."

---

## 3. Deploy into CrossOver — Scripted (Recommended)

The script automates the entire swap, re-sign, and verify flow:

```bash
./scripts/swap-into-crossover.sh
```javascript

**What this does (in order):**

1. Copies `/Applications/CrossOver.app` into a staging folder (must be **26.3**, matching the build).
2. Swaps in the **3 patched modules**:
  - `x86_64-unix/ntdll.so` — Rosetta NOP-skip + QPC timing
  - `x86_64-windows/kernel32.dll` — `KiUser*Dispatcher` int3 spoof
  - `x86_64-windows/ntoskrnl.exe` — 17 em-backported kernel functions
3. Adds the `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for `cxcompatdb.so` → `libgnutls.30.dylib` loading).
4. Re-signs each swapped file with `codesign --force --sign -`.
5. Re-seals the outer bundle ad-hoc: `codesign --force --sign - --preserve-metadata=entitlements`.
6. Verifies the bundle: `codesign --verify --deep --strict`.
7. Moves the result into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Why re-seal instead of stripping the seal?

See the [Verified Recipe](#verified-recipe-2026-09-crossover-2620--macos-270--m4) below. Stripping the seal on a bundle that later gets launched triggers Gatekeeper to re-attach `com.apple.provenance` xattr, which then causes **every binary inside to be SIGKilled** (exit 137) on first launch.

---

## 4. Deploy into CrossOver — Manual

For auditing or customization, the manual steps mirror the script:

```bash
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

# ntdll.so needs CrossOver's lib64 rpath, then ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle (keeps CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Module Responsibilities

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes (0F 1F NOP-skip, privileged-instruction → `PRIV_INSTRUCTION`), `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (defeats tpshell environment probe) |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports (ACE kernel calls) |

---

## 5. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or run `wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`).
3. Keep the default install location, log in, and let the launcher download the game.

> **Prefer the GUI for bottle settings too?** Create a *Windows 11 64-bit* bottle named `Arknights Endfield` and set Graphics → D3DMetal, DLSS → on, MSync → on. `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to an existing bottle.

---

## 6. Run the Game

### Recommended: Via the Gryphline Launcher

1. Open **`CrossOver_Endfield_Patch`** (not the stock `CrossOver`).
2. Select the **Arknights Endfield** bottle.
3. Double-click **GRYPHLINK**.
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**. This passes `-force-d3d11`; the plain **Start** button uses the default Vulkan renderer (experimental, needs newer MoltenVK).

### Or Start `Endfield.exe` Directly

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

```bash

# Light: only errors (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full: heavy CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

---

## 7. Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

### The Problem: Stripping the seal fails

If you strip the code signature (remove `Contents/CodeResources` + `Contents/_CodeSignature`) and launch the bundle, macOS attaches `com.apple.provenance` xattr to the bundle on first launch. This causes **every binary inside to be SIGKilled** (exit 137), and a *"CrossOver_Endfield_Patch is damaged and can't be opened"* dialog appears. After that first failure, macOS also tags the bundle with `com.apple.macl` and blocks further edits.

### The Working Solution: Ad-hoc re-sign the outer bundle only

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app   # "resource fork..."

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

**Why this works:**

- Nested binaries keep CodeWeavers' Developer ID signatures.
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver PE files have none; the bundle seal covers them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature ("Software Signing") when copied with `ditto --noextattr`.
- **Do not launch the bundle before it verifies** — a failed first launch leaves it tagged and read-only.

---

## 8. Troubleshooting Guide

### Common Failures and Fixes

| Symptom | Cause | Fix |
|---|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Swap script version mismatch | Install CrossOver **26.3** from CodeWeavers; the swap needs a matching Wine ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** (repeated) | Bundle seal broken + provenance xattr | Delete the bundle, re-run `swap-into-crossover.sh` from a clean state. Do **not** manually edit files inside the patched app. |
| **"binaries killed with exit 137"** | Missing ad-hoc signature or quarantine xattr | Run the verified re-sign recipe: `codesign --force --sign - --preserve-metadata=entitlements ...` then `xattr -drs com.apple.quarantine ...` |
| **ACE "driver error 13" comes back** | Patched modules not loading | Verify the swap paths and that you launched the **patched** app (`CrossOver_Endfield_Patch.app`),
