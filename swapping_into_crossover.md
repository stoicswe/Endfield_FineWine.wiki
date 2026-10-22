# swapping_into_crossover

## Engineering Reference: Endfield_FineWine Wiki

> **Page**: `05-swapping-into-crossover.md`  
> **Section**: Engineering Reference  
> **Project**: Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Last Updated**: 2026-09-23  
> **Status**: ✅ Working — verified on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and M4 with 16 GB

---

## 1. Overview

This page documents the complete workflow for **swapping a custom-patched Wine build into CrossOver** on Apple Silicon macOS. This is the critical bridge between building the patched Wine (see [04-building-crossover-wine.md](04-building-crossover-wine.md)) and getting Arknights: Endfield running.

### 1.1 What "Swapping Into CrossOver" Means

CrossOver is a commercial distribution of Wine that bundles proprietary components, custom Clang/LLVM builds, and graphics runtimes. The Endfield_FineWine project builds a **minimal 64-bit-only Wine** from upstream source and then **surgically swaps only three core modules** into a copy of CrossOver:

| Module | Purpose |
|---|---|
| `ntdll.so` | Rosetta 2 signal handling fixes (NOP skip + privileged instruction delivery) + QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof for ACE anti-cheat |
| `ntoskrnl.exe` | 17 backported NT kernel functions for ACE emulation |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries. This modular approach avoids modifying CrossOver's proprietary components while still providing the necessary compatibility layers.

### 1.2 Why This Step Is Critical

Without this swap, Endfield fails at the **protector stage** (`EndfieldBase.dll` VMProtect/TenProtect "tpshell" exception loop) before ACE even loads. The swap enables:

- ✅ VMProtect/TenProtect protector passage
- ✅ ACE anti-cheat fully passes (no more `driver error 13`)
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple's D3DMetal

---

## 2. Prerequisites

### 2.1 Hardware & OS

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M3 Pro or better |
| **macOS** | 15 (Sequoia) or newer | 27.0 (monterey-based) / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Disk** | ~5 GB for build tree | — |
| **Time** | Build ~10 min on 10-core M4 | 20–60 min total |

### 2.2 Software

| Component | Version | Notes |
|---|---|---|
| **CrossOver** | **26.3** specifically | Licensed from CodeWeavers; matching Wine ABI is mandatory |
| **Xcode CLT** | `xcode-select --install` | Required for build tools |
| **Homebrew** | `/opt/homebrew` | `bison` (≥3.0), `mingw-w64`, `meson`, `pkg-config` |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher |

> ⚠️ **Critical**: CrossOver **26.3** is the only supported base version. The patched Wine modules must match CrossOver 26.3's Wine 11.0 ABI. Other point releases (26.2, 27-Preview) may have incompatible module layouts.

### 2.3 Source Tree

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Or if you already have it

cd Endfield_FineWine
```html

---

## 3. Build and Deploy Process

### 3.1 Build the Patched Wine

The build produces a minimal x86_64 Wine (run under Rosetta 2) with the necessary patches applied.

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step by step (useful for debugging)

./scripts/build-wine.sh deps       # Install Homebrew deps
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j (produces wine64 + wine32on64)
```yaml

**Build notes**:
- ✅ **No `cx-llvm` / `win32on64` needed** — Endfield is 64-bit only; standard Apple clang + `mingw-w64` suffices
- ✅ **Minimal build** — no bundled fonts/TLS/graphics libs; only 3 modules get swapped
- ✅ **Patch set** — 2 files: `patches/stage1-macos/` (Rosetta fixes) + `patches/stage2-dwproton/` (dw-proton ACE patches)
- ⚠️ **`bison` must be ≥3.0** on PATH; macOS system bison is 2.3 — `brew install bison` and ensure it's first on PATH

### 3.2 Deploy into CrossOver — Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

**What this script does** (automated, idempotent):

1. ✅ Copies `/Applications/CrossOver.app` into a staging folder
2. ✅ Swaps in the 3 patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. ✅ Optionally installs Apple's GPTK4 / D3DMetal 4 if `GPTK_DIR` points at a mounted DMG
4. ✅ Re-seals the bundle with an ad-hoc signature
5. ✅ Moves the result to `/Applications/CrossOver_Endfield_Patch.app`
6. ✅ Verifies the bundle before first launch

**Environment variables you may set**:

| Variable | Default | Purpose |
|---|---|---|
| `GPTK_DIR` | — | Path to GPTK4 `redist/lib/external/` (for D3DMetal upgrade) |
| `MOD_CHAIN` | `0` | Enable mod-chain EFMI support (optional) |
| `SKIP_GPTK` | `0` | Skip GPTK4 installation during swap |

### 3.3 Deploy into CrossOver — Manual

For auditability or custom workflows:

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Point to the built Wine

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 3. Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. ntdll.so needs CrossOver's lib64 rpath for cxcompatdb → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Ad-hoc sign the swapped module (critical for macOS)

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 6. Re-seal the outer bundle (preserves CodeWeavers entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal?** A bundle with a broken code signature gets flagged as "damaged" and every binary in it is killed by macOS on launch. The re-seal preserves CodeWeavers' nested signatures and your app's entitlements.

### 3.4 Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures kept)

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app

# Verify it passes deep strict check before first launch

codesign --verify --deep --strict CrossOver_Endfield_Patch.app && echo "patched app verifies"
```text

**Key points**:
- ❌ **Stripping the seal fails** if the copy carries a `com.apple.provenance` xattr (observed with AI-agent-spawned terminals); every binary gets SIGKILLed (exit 137)
- ✅ **Re-sealing the outer bundle ad-hoc works** either way — the script's verified recipe
- ✅ Nested binaries keep CodeWeavers' Developer ID signatures (bin/wineloader, bin/wineserver carry `com.apple.security.cs.disable-library-validation`)
- ✅ Swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them
- ✅ GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`
- ✅ Replace swapped files with `mv`+`cp` rather than overwriting in place; don't launch the bundle before it verifies

---

## 4. Create the Bottle and Install the Game

> ⚠️ **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

### 4.1 Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

**Automated Setup (Patcher.app)** — preferred for fresh installs:

1. Use the **FineWine Patcher.app** from the releases page
2. Select **Automated Setup…** — it does the whole fresh install:
  - Creates the patched copy
  - Optionally installs GPTK4 / D3DMetal 4 (link to Apple's download page; DMG must be mounted first)
  - Asks you to download the Gryphline installer
  - Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Creates the bottle in the patched app and starts the installer

**Manual bottle configuration**:

- Create a *Windows 11 64-bit* bottle named `Arknights Endfield`
- Set Graphics → **D3DMetal** (or DXMT via `CX_GRAPHICS_BACKEND=dxmt`)
- Set DLSS → **on** (or TAAU/FSR3 on stock DXMT 0.80)
- Set MSync → **on** (already default)
- ⚠️ **High Resolution Mode** — leave **off** (causes white screen, issue #2)

### 4.2 Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or run):
   ```bash
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
3. Keep the default install location
4. Log in, let the launcher download the game

### 4.3 Re-register Launchers (if needed)

If the launcher's shortcuts weren't registered with CrossOver's menus:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## 5. Run the Game

### 5.1 Launch Script (Recommended)

```bash
./scripts/launch-endfield.sh
```bash

This script handles:
- Wineserver cleanup
- Graphics args (`-force-d3d11`)
- Debug logging
- Perf optimizations

### 5.2 Direct Wine Invocation

```bash

# Set CrossOver root

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch with DirectX 11 (required — DX12 white-screens under CrossOver 26.3)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Ar
