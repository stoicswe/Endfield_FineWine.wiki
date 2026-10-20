# Endfield_FineWine — Patch & Script Reference

## Overview

This page serves as the comprehensive reference for all patches and scripts used in the Endfield_FineWine project. It documents the modifications to CrossOver's Wine build, the scripts for building, deploying, and running the game, and provides practical examples for users and contributors.

> **Status (2026-09-23):** ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## Table of Contents

1. [Patches](#patches)
2. [Scripts](#scripts)
3. [Build Pipeline](#build-pipeline)
4. [Deployment](#deployment)
5. [Launch & Runtime](#launch--runtime)
6. [Troubleshooting](#troubleshooting)
7. [Contributing](#contributing)

---

## Patches

The project applies a carefully curated set of patches to CrossOver's Wine 11.0 source. These patches address three independent layers that previously blocked Endfield on macOS:

### Stage 1 — Rosetta 2 Bug Fixes (`patches/stage1-macos/`)

Two novel Rosetta 2 signal-handling fixes are required to get past the VMProtect/TenProtect protector (`EndfieldBase.dll`):

| Patch | File | Purpose |
|-------|------|---------|
| **NOP-skip** | `dlls/ntdll/unix/signal_x86_64.c` | Decode multi-byte `0F 1F` NOPs and skip them past `RIP`. VMProtect emits these pervasively; Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on them. |
| **Privileged instruction fix** | `dlls/ntdll/unix/signal_x86_64.c` | When `mov rbx, cr3` generates an invalid-opcode fault under Rosetta, deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE's anti-VM check passes. |

**Applied via:** `git apply` in `scripts/build-wine.sh`

### Stage 2 — dw-proton ACE Port (`patches/stage2-dwproton/`)

Ported from the Linux dw-proton (Dawn Winery) project to enable ACE anti-cheat:

| Patch Category | Functions Covered |
|---------------|-------------------|
| **ntoskrnl.exe em-backports** (17 functions) | `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `KeRegisterBugCheckCallback`, etc. |
| **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) | Returns naked `int3` (`0xCC`) stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat tpshell environment probes. |
| **`NtDelayExecution` QPC reimplementation** (`ntdll.so`) | Relative waits computed via `NtQueryPerformanceCounter` + busy-`select()` loop. |
| **Wintrust bypass** (historical, removed) | Previously hid `winex11.drv`/`winewayland.drv` from ACE signature checks; removed from tree, macOS-irrelevant (CrossOver uses `winemac.drv`). |

**Applied via:** `scripts/build-wine.sh` between `misc` and `stage1-macos` patch sets.

### How to Apply Patches Manually

```bash

# From the Endfield_FineWine root

cd build/wine-src

# Apply stage 1 (Rosetta fixes)

git apply ../patches/stage1-macos/0001-rosetta-nop-skip.patch
git apply ../patches/stage1-macos/0002-priv-instr-fix.patch

# Apply stage 2 (dw-proton ACE port)

git apply ../patches/stage2-dwproton/0001-em-backports.patch
git apply ../patches/stage2-dwproton/0002-int3-spoof.patch
git apply ../patches/stage2-dwproton/0003-ntdelay-qpc.patch
```bash

> **Note:** Patches are automatically applied by `scripts/build-wine.sh all`. Manual application is only needed for auditing or custom builds.

---

## Scripts

The project provides a suite of shell scripts for building, deploying, and running the game. All scripts are located in the `scripts/` directory.

### Build Scripts

| Script | Purpose |
|--------|---------|
| `build-wine.sh` | Full build pipeline: deps → fetch source → apply patches → configure → build |
| `build-wine.sh deps` | Install Homebrew dependencies (bison, mingw-w64, meson, pkg-config, etc.) |
| `build-wine.sh fetch` | Download CrossOver 26.3 Wine source (~142 MB) |
| `build-wine.sh apply` | Apply all 24 verified patches |
| `build-wine.sh configure` | Configure 64-bit-only Wine under `arch -x86_64` (Rosetta host) |
| `build-wine.sh build` | `make -j` to compile Wine |

**Typical usage:**
```bash
./scripts/build-wine.sh all          # One-shot build (20-60 min)

# Or step by step:

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

### Deployment Scripts

| Script | Purpose |
|--------|---------|
| `swap-into-crossover.sh` | Copy CrossOver, swap patched modules, re-seal bundle, create launcher alias |
| `create-bottle.sh` | Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync) |
| `make-launcher-app.sh` | Create double-clickable `Arknights Endfield.app` launcher |

**Swap script usage:**
```bash
./scripts/swap-into-crossover.sh     # Scripted (recommended)

# Or manual:

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# ... swap modules, re-seal, verify

```bash

**Bottle creation:**
```bash
./scripts/create-bottle.sh           # Creates bottle with D3DMetal + MSync

# With GPTK4:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
```bash

**Launcher app creation:**
```bash
./scripts/make-launcher-app.sh       # Creates Arknights Endfield.app
./scripts/make-launcher-app.sh --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" --gfxargs "-force-d3d11"
```bash

### Launch Script

| Script | Purpose |
|--------|---------|
| `launch-endfield.sh` | Launch the game with proper graphics args, debug logging, and wineserver cleanup |

**Usage:**
```bash
./scripts/launch-endfield.sh                          # Standard launch
DEBUG=1 ./scripts/launch-endfield.sh                  # Light debug logging
DEBUG=light ./scripts/launch-endfield.sh              # Only Wine errors

# With GFXARGS:

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

# With DXMT backend:

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

**Debug logging:**
```bash

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh > cxlog.txt 2>&1

# Lightweight: only error channels

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" > wine.log 2>&1
```python

---

## Build Pipeline

The build pipeline produces a minimal 64-bit-only Wine binary that is then swapped into CrossOver. Only three core modules are replaced:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**All other libraries** (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### rpath Fix for D3DMetal

The patched `ntdll.so` must carry `@loader_path/../../../lib64` rpath so `cxcompatdb.so` can find `libgnutls.30.dylib` for D3DMetal initialization:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

Without this, `cxcompatdb.so` silently fails, falling back to wined3d and producing error `80004005` (DirectX device creation failure).

---

## Deployment

### Scripted (Recommended)

The `swap-into-crossover.sh` script automates the entire deployment:

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the three patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the bundle
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher

### Manual Deployment

For audit or custom workflows:

```bash

# 1. Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Patch ntdll.so rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Creating the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep default install location, log in, let launcher download the game

---

## Launch & Runtime

### Starting the Game

**Recommended method:** Double-click `Arknights Endfield.app` (created by the installer).

This opens the Gryphline launcher via the direct `wine --cx-app` path, avoiding the Chromium renderer crash that occurs with the CrossOver GUI's *Start* button.

### Direct Game Launch (skip launcher)

Once installed, launch directly:

```bash
./scripts/launch-endfield.sh
```bash

Or invoke wine directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Graphics Backend Selection

Set the bottle's graphics backend via CrossOver GUI or `cxbottle.conf`:

| Backend | Flag | When to Use |
|---------|------|-------------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | **Recommended.** Thinnest translation layer, best FPS (120 fps on M4 Pro). TAAU/FSR3 upscaling. No DLSS on stock DXMT 0.80. |
| **D3DMetal** | `-force-metal` or `-force-d3d11` | Good fallback. GPTK4 upgrades D3DMetal 3.0 → 4.0 (Metal 4, frame-gen, HDR). |
| **DXVK** | `-force-d3d11` + Vulkan path | Experimental. Via MoltenVK. Shader compilation stutter. No DLSS. |
| **D3DMetal (GPTK4)** | GPTK4 installed + `-force-d3d11` | Optional advanced upgrade. 120 FPS, ~50% less RAM on 16 GB Macs. |

**DLSS under DXMT:** Stock CrossOver 26.3's DXMT 0.80 has an NGX resource-parameter bug → black screen. Use TAAU or FSR3
