# Swapping into CrossOver — Engineering Reference

> **Page:** `swapping_into_crossover`  
> **Section:** Engineering Reference  
> **Project:** Endfield_FineWine  
> **Last Updated:** 2026-09-23  

This documentation provides comprehensive guidance on swapping patched Wine modules into a CrossOver application bundle for running Arknights: Endfield on Apple Silicon macOS. The process involves building a custom Wine, deploying it into CrossOver, and configuring the bottle for optimal gameplay.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Building the Patched Wine](#building-the-patched-wine)
4. [Deploying into CrossOver](#deploying-into-crossover)
  - [Scripted Approach](#scripted-approach)
  - [Manual Approach](#manual-approach)
5. [Bottle Creation and Game Installation](#bottle-creation-and-game-installation)
6. [Running the Game](#running-the-game)
7. [Graphics Backend Configuration](#graphics-backend-configuration)
8. [Troubleshooting](#troubleshooting)
9. [Related Documentation](#related-documentation)

---

## 1. Overview

Swapping into CrossOver is the process of replacing CrossOver's default Wine modules with patched versions that enable Arknights: Endfield to run on Apple Silicon macOS. This involves:

- **Building a custom 64-bit Wine** with Rosetta 2 signal-handling fixes
- **Swapping three core modules** into the CrossOver bundle:
  - `ntdll.so` — Rosetta 2 NOP-skip and privileged instruction fixes
  - `kernel32.dll` — `KiUser*Dispatcher` int3 spoof for ACE anti-cheat
  - `ntoskrnl.exe` — 17 emulated NT kernel functions for ACE compatibility
- **Code-signing and bundle sealing** to ensure the patched app launches correctly
- **Bottle creation** with proper graphics backend configuration

The complete patch set consists of modifications to 8 files across the Wine source tree, totaling approximately 394 lines of changes. These fixes address two Rosetta 2 bugs and port the dw-proton anti-cheat compatibility layer.

> **Important:** This process requires a licensed copy of CrossOver 26.3 specifically. The swapped modules must match CrossOver's Wine 11.0 ABI.

---

## 2. Prerequisites

Before beginning the swapping process, ensure you have the following:

### Hardware Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |

### Software Requirements

| Component | Version/Details |
|---|---|
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk space** | ~5 GB for the build tree |
| **Time** | Build ~10 min on 10-core M4, 1.5–2.5 h on CI runner |

### Dependencies via Homebrew

```bash
brew install bison gnutls mingw-w64 pkg-config flex

# Verify bison version ≥ 3.0

which bison  # Must NOT be /usr/bin/bison
```bash

### Project Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Make scripts executable

chmod +x scripts/*.sh
```html

---

## 3. Building the Patched Wine

The build process creates a minimal 64-bit-only Wine with the necessary patches applied.

### One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

This single command fetches dependencies, downloads CrossOver 26.3 Wine source, applies all 24 patches, configures, and builds.

### Step-by-Step Build

For troubleshooting or auditing, build in stages:

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure 64-only Wine under Rosetta 2 host

./scripts/build-wine.sh configure

# 5. Build Wine (make -j$(sysctl -n hw.ncpu))

./scripts/build-wine.sh build
```bash

### Patch Details

The patch set addresses two critical Rosetta 2 bugs:

1. **`0F 1F` NOP skip** — VMProtect emits multi-byte `0F 1F` NOPs that Rosetta 2 erroneously faults on. The fix decodes the instruction length and advances `RIP` past it.

2. **`mov cr3` privileged instruction classification** — ACE kernel driver reads `CR3` as an anti-VM probe. Under Rosetta 2, this generates an invalid opcode fault instead of `#GP`. The fix calls Wine's `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

> **Note:** The build is intentionally minimal — no bundled fonts, TLS, or graphics libraries. Only 3 core modules are swapped into CrossOver; everything else remains stock CodeWeavers binaries.

---

## 4. Deploying into CrossOver

After building the patched Wine, deploy it into a CrossOver application bundle.

### 4.1 Scripted Approach (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the bundle
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**With GPTK4 support:**

```bash

# Point at mounted GPTK DMG's redist/lib/external

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
./scripts/swap-into-crossover.sh
```bash

### 4.2 Manual Approach

If you prefer to do it by hand (e.g., to understand or audit it):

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Ad-hoc sign the swapped module

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle and verify it BEFORE first launch

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed by macOS. The re-sealing approach preserves the original CodeWeavers signatures and entitlements.

### Module Contents

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

---

## 5. Bottle Creation and Game Installation

### 5.1 Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

> **Critical:** Create the bottle with the **patched app**, after patching. CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app.

### 5.2 Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or via CLI):
   ```bash
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```javascript
3. Keep the default install location, log in, and let the launcher download the game.

> **Alternative:** The Patcher's **Automated Setup…** does the whole fresh install: it creates the patched copy, offers optional GPTK4/D3DMetal 4 replacement, creates the bottle, and starts the installer.

### 5.3 Bottle Configuration

The bottle is configured with these defaults (set by `create-bottle.sh`):

| Setting | Value |
|---|---|
| **Backend** | `d3dmetal` (or `dxmt` with `-force-d3d11`) |
| **MSync** | `1` (enabled by default) |
| **DLSS** | On (with appropriate upscaler) |
| **Windows version** | `Windows 11 Pro` (already spoofed) |

To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

To disable MSync for stability:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

---

## 6. Running the Game

### 6.1 Launch Script

```bash
./scripts/launch-endfield.sh
```bash

This script handles wineserver cleanup, graphics args, and debug logging.

### 6.2 Direct Wine Invocation

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/End
