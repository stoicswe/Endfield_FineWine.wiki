# Building CrossOver Wine — Engineering Reference

> **Scope:** Build the patched Wine from source on Apple Silicon, deploy it into a licensed CrossOver copy, and verify the result. This is the engineering reference for the manual build path; the [FineWine Patcher.app](../patcher-app/README.md) automates the same steps.

---

## Table of Contents

1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Build Dependencies](#build-dependencies)
4. [Source Acquisition](#source-acquisition)
5. [Build Process](#build-process)
6. [Patches Applied](#patches-applied)
7. [Deployment into CrossOver](#deployment-into-crossover)
8. [Verification](#verification)
9. [Troubleshooting](#troubleshooting)
10. [Build Script Reference](#build-script-reference)

---

## Overview

The patched Wine is a **64-bit-only x86_64** build that runs under Rosetta 2 on Apple Silicon. It is intentionally minimal — no bundled fonts, TLS libraries, or graphics libraries — because only **three core modules** are swapped into the stock CrossOver app:

| Module | Path in CrossOver | What It Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

All other libraries (D3DMetal, MoltenVK, fonts, TLS) remain stock CodeWeavers binaries.

> **Why a minimal build:** CrossOver already provides everything else. A minimal build keeps the compile time manageable (~20–60 min) and avoids conflicts with CrossOver's proprietary graphics stack.

---

## System Requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel Macs are **not** supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | The swapped modules must match the build's Wine 11.0 ABI |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB | For the build tree and downloaded sources |
| **Build Time** | ~20–60 min | Longer on fewer cores; ~1.5–2.5 h cold on CI runners |

---

## Build Dependencies

Install the following via Homebrew before starting the build:

```bash

# Toolchain

brew install bison flex pkg-config meson mingw-w64

# Runtime libraries (needed for minimal build)

brew install freetype gnutls

# Optional but recommended

brew install molten-vk        # For Vulkan/MoltenVK support
brew install sdl2             # For audio backend
```bash

### Critical: Bison Version

The #1 documented build failure is **bison**. Homebrew's bison must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or `configure` dies with *"Your bison version is too old"* — often after a multi-hour build.

```bash

# Verify bison is correct BEFORE starting the build

which bison

# Must NOT be /usr/bin/bison

```bash

If `which bison` returns `/usr/bin/bison`, ensure the Homebrew bison takes precedence:

```bash
export PATH="/opt/homebrew/bin:$PATH"
which bison  # Should now show Homebrew's bison
```bash

### Toolchain Verification

```bash

# Confirm all tools are present and correct

bison --version | head -1
flex --version
pkg-config --version
meson --version
mingw-w64-x86_64-gcc --version | head -1
```yaml

---

## Source Acquisition

### Download CrossOver 26.3 Source

The source tarball is obtained from CodeWeavers' servers. Note: the directory listing returns HTTP 403 to automated fetches — use a browser.

```bash

# The current release source tarball

# https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

```python

**Important findings (verified 2026-07-14):**

1. **`cx-llvm` is gone.** The Homebrew `gcenx/wine/cx-llvm` bottle is no longer available (confirms [GabLeRoux issue #51](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues/51)).
2. **The tarball does NOT bundle `clang`/`llvm`.** The `sources/` directory contains: `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — no `clang`, no `llvm`.
3. **We don't need `win32on64` at all.** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run 32-bit guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm` blocker entirely.

### Clone and Prepare

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# The build script handles source download and git-init automatically

# Source is fetched into build/wine-src

```bash

---

## Build Process

### One-Shot Build

```bash

# Single command: deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

### Step-by-Step Build

For debugging or auditing, run each stage separately:

```bash

# Step 1: Install dependencies

./scripts/build-wine.sh deps

# Step 2: Download CrossOver 26.3 Wine source (~142 MB), git-init it

./scripts/build-wine.sh fetch

# Step 3: Apply all patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# Step 4: Configure (64-bit-only, under arch -x86_64 / Rosetta host)

./scripts/build-wine.sh configure

# Step 5: Build

./scripts/build-wine.sh build
```yaml

### Build Output

The patched Wine is built into `build/wine-build64/` with the following structure:

```text
build/wine-build64/
├── dlls/
│   ├── ntdll/
│   │   └── ntdll.so              ← The patched ntdll (Rosetta fixes + QPC timing)
│   ├── kernel32/
│   │   └── x86_64-windows/
│   │       └── kernel32.dll      ← The patched kernel32 (int3 spoof)
│   ├── ntoskrnl.exe/
│   │   └── x86_64-windows/
│   │       └── ntoskrnl.exe      ← The patched ntoskrnl (17 em-backports)
│   └── ...
└── ...
```html

### Build Dashboard

The build scripts render a live dashboard in the terminal showing:
- Step checklist with progress indicators
- Progress bars for each step
- Scrolling tail of each step's log
- Full logs written to `build/<step>.log`

For CI or piped output, set `NO_UI=1` to force plain log output:

```bash
NO_UI=1 ./scripts/build-wine.sh all
```python

---

## Patches Applied

The build applies **24 patches** from three families:

### Stage 1: macOS Rosetta Fixes (`patches/stage1-macos/`)

| Patch | File | Purpose |
|---|---|---|
| `0F 1F` NOP-skip | `dlls/ntdll/unix/signal_x86_64.c` | Decodes multi-byte NOP length and skips it when Rosetta faults |
| `mov cr3` privileged fix | `dlls/ntdll/unix/signal_x86_64.c` | Delivers `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions |

**Root cause:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (~23,000 per launch). Rosetta 2 raises an illegal-instruction fault on them, causing Wine's SEH handler to loop and stack-overflow. The fix adds a `case 0x1F` to `handle_cet_nop()` that decodes the NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it.

### Stage 2: dw-proton ACE Patches (`patches/stage2-dwproton/`)

| Patch Family | Files | Purpose |
|---|---|---|
| `em-backports` | `dlls/ntoskrnl.exe/` | 17 `ntoskrnl.exe` kernel functions ACE's driver calls |
| `misc-dw` | `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c` | `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing |
| `ace-core` | `dlls/ntoskrnl.exe/` | 7 new `ntoskrnl.exe` imports for `ACE-CORE*.sys` driver |

### Patch Application Order

The patches are applied in this specific order by `scripts/build-wine.sh`:

1. **`misc`** — General Wine fixes
2. **`stage2-dwproton`** — dw-proton ACE patches (em-backports, int3 spoof, QPC timing)
3. **`stage1-macos`** — Our Rosetta 2 signal fixes
4. **`ace-core`** — ACE-CORE driver support (new imports, `lsass.exe` stub, MDL implementations)

---

## Deployment into CrossOver

### Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so` for D3DMetal loading
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the signature before moving it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Manual Deployment

If you prefer to audit or understand each step:

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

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

# 3. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle ad-hoc (keeps CodeWeavers' nested signatures + entitlements)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### GPTK4 Integration (Optional)

For best performance, install Apple's Game Porting Toolkit 4 (D3DMetal 4) into the patched app:

```bash

# Mount the "Evaluation environment for Windows games 4.x" DMG from Apple's developer site

# Then point the swap script at the DMG's redist/lib/external folder:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or copy the folder first:

# cp -r "/Volumes/<GPTK VOL>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external

# Then rebuild without the DMG mounted

```html

> **Note:** GPTK4 is **macOS 27-era software**. On macOS 26, stay on the bundled D3DMetal 3.0. GPTK4 is never bundled or redistributed — you must download it yourself from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/).

---

## Verification

### 1. Verify the Patched App

```bash

# Check the bundle verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Confirm the swapped modules are in place

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Should be: ... x86_64 Mach-O shared library

# Verify the rpath was injected

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so \
  | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

```bash

### 2. Verify the Wine Build

```bash

# Check the patched Wine version

arch -x86_64 build/wine-build64/dlls/wine/wine.exe --version 2>/dev/null || \
  file build/wine-build64/dlls/ntdll/ntdll.so

# Verify patches are present in the source tree

grep -r "handle_cet_nop" build/wine-src/dlls/ntdll/unix/signal_x86_64.c
grep -r "int3_stub" build/wine-src/dlls/kernel32/module.c
```bash

### 3. End-to-End Test

```bash

# Create the bottle

./scripts/create-bottle.sh

# Install the Gryphline launcher into the bottle via CrossOver's GUI

# Then launch the game

./scripts/launch-endfield.sh
```text

Expected log output confirming the patches are active:

```text
set_graphics_backend using d3dmetal as the graphics backend
```bash

---

## Build Script Reference

### `scripts/build-wine.sh`

| Stage | Command | Description |
|---|---|---|
| Dependencies | `./scripts/build-wine.sh deps` | Install Homebrew dependencies |
| Fetch source | `./scripts/build-wine.sh fetch` | Download CrossOver 26.3 Wine source |
| Apply patches | `./scripts/build-wine.sh apply` | `git apply` all 24 patches |
| Configure | `./scripts/build-wine.sh configure` | `./configure` with 64-bit-only flags |
| Build | `./scripts/build-wine.sh build` | `make -j` |
| All | `./scripts/build-wine.sh all` | Run all stages sequentially |

**Environment variables:**

| Variable |
