# Swapping Modules into CrossOver

## Overview

The module swap is the core deployment mechanism of Endfield_FineWine. Rather than rebuilding the entire CrossOver application, we build a **minimal 64-bit-only Wine** and surgically swap **three core modules** into a copy of CrossOver. This approach preserves all of CrossOver's proprietary components (D3DMetal, fonts, TLS, graphics runtimes) while injecting the anti-cheat compatibility patches.

> **What this page covers:** the technical rationale, prerequisites, scripted and manual swap procedures, code-signing requirements, and troubleshooting for the module swap process.

---

## Why Only Three Modules?

CrossOver's Wine is a heavily forked version of upstream Wine with CodeWeavers' proprietary additions. The anti-cheat patches needed for Arknights: Endfield affect only three critical components:

| Module | Location in CrossOver | What It Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes (NOP skip, privileged instruction classification), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports for ACE kernel driver compatibility |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries. This minimisation is deliberate: it reduces the attack surface for ABI mismatches and keeps the swap fast and auditable.

---

## Prerequisites

### Required

| Component | Version | Notes |
|---|---|---|
| **CrossOver** | **26.3** specifically | The swapped modules must match the build's Wine 11.0 ABI. A licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0 and 26.5 |
| **Hardware** | Apple Silicon (M-series) | Intel not supported; Rosetta 2 required |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher |

### Disk Space & Time

- **~5 GB** for the build tree
- **~10 min** build on a 10-core M4; **1.5–2.5 hours** cold on a 3-vCPU CI runner

---

## Method 1: Scripted Swap (Recommended)

The `swap-into-crossover.sh` script automates the entire process. It is the reference implementation and what the FineWine Patcher.app GUI uses under the hood.

### Basic Usage

```bash

# After building the patched Wine (see build-wine.sh)

./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies the signature
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Advanced Options

```bash

# Include GPTK4 / D3DMetal 4 from a mounted DMG

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh

# Or from a copied folder

GPTK_DIR="$HOME/downloads/GPTK_4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh

# Skip GPTK (rebuild with stock D3DMetal 3.0)

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Custom output location

DEST_APP="/Applications/MyEndfieldPatch.app" \
  ./scripts/swap-into-crossover.sh
```text

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `CROSSOVER_APP` | `/Applications/CrossOver.app` | Source CrossOver application |
| `DEST_APP` | `/Applications/CrossOver_Endfield_Patch.app` | Destination patched application |
| `GPTK_DIR` | *(unset)* | Path to GPTK4 `redist/lib/external` for D3DMetal upgrade |
| `SKIP_GPTK` | `0` | Skip GPTK4 integration (use stock D3DMetal) |
| `NO_UI` | `0` | Force plain log output (for CI/pipes) |

---

## Method 2: Manual Swap

If you prefer to understand or audit the process, here are the manual steps.

### Step 1: Copy CrossOver

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### Step 2: Swap the Three Patched Modules

```bash

# Move the originals aside as backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy in the patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Fix the `ntdll.so` Rpath

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal build's `ntdll.so` lacks this rpath, which would silently break D3DMetal initialisation.

```bash

# Add the lib64 rpath so cxcompatdb can find its dependencies

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign the modified ntdll.so ad-hoc

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4: Update the Bundle Identifier

To isolate the patched environment and prevent macOS Launch Services from delegating to the original CrossOver:

```bash

# Change CFBundleIdentifier to isolate the patched app

# Must be exactly 25 characters (same length as stock)

/usr/lib/PlistBuddy -c "Set :CFBundleIdentifier com.codeweavers.CrossOvEF" \
  "$APP/Contents/Info.plist"
```bash

### Step 5: Re-seal the Bundle

```bash

# Remove quarantine and Finder info xattrs

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-seal the outer bundle ad-hoc, preserving entitlements

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE first launch — a broken seal gets the bundle flagged as damaged

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **⚠️ Critical:** Never launch the bundle before it verifies. A failed first launch leaves it tagged with `com.apple.macl` and blocks further edits inside it.

### Step 6: Seed Launcher Templates (Optional but Recommended)

To ensure bottle-created app launchers always route to the patched CrossOver:

```bash

# Unpack, patch, re-sign, and repack the launcher seed templates

# Contents/Resources/Menu Helper.cpbz2

# Contents/Resources/Bottle Helper.cpbz2

#

# Internal patches: change bundle ID target to com.codeweavers.CrossOvEF

# See: scripts/swap-into-crossover.sh for the exact implementation

```text

---

## What the Swap Actually Replaces

### `ntdll.so` — The Rosetta Signal Fixes

Located at `lib/wine/x86_64-unix/ntdll.so`, this module contains:

1. **`0F 1F` NOP skip** — VMProtect emits multi-byte `0F 1F` NOPs pervasively (23,000+ per launch). Rosetta 2 erroneously raises an illegal-instruction fault on them. The fix decodes the NOP length and advances `RIP` past it.

2. **Privileged instruction classification** — ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this generates `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it generates an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix inspects the faulting opcode and delivers the correct exception code.

3. **`NtDelayExecution` QPC timing** — Replaces relative waits with high-resolution `QueryPerformanceCounter` spin loops to satisfy ACE's timing checks.

### `kernel32.dll` — The int3 Dispatcher Spoof

Located at `lib/wine/x86_64-windows/kernel32.dll`, this module intercepts `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`. When the process is `Endfield.exe` (or `EM-Win64-Shipping.exe`), it returns a naked `int3` (`0xCC`) stub instead of Wine's real dispatcher addresses. This defeats ACE's dispatcher-hooking probe.

### `ntoskrnl.exe` — The Kernel Backports

Located at `lib/wine/x86_64-windows/ntoskrnl.exe`, this module provides 17 backported NT kernel functions that ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls:

- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process/session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

This is one of the most subtle and important aspects of the swap. Here's the full chain:

1. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`
2. `cxcompatdb.so` is dlopened by stock `ntdll.so` at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`)
3. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`
4. dyld resolves `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`
5. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives)
6. **Our minimal Wine build's `ntdll.so` only had `@loader_path/`** — so `cxcompatdb.so` silently failed to load
7. Without `cxcompatdb.so`, no backend was ever applied, and d3d11 fell through to wined3d → `80004005` error

**The fix** (now automated in `swap-into-crossover.sh`):
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so
codesign --force --sign - …/x86_64-unix/ntdll.so
```bash

After this fix, every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, and the game renders.

---

## Code-Signing Requirements

### Why Re-signing Matters

On Apple Silicon, **every Mach-O must carry at least an ad-hoc signature to execute**. The patched bundle must be re-sealed after modification. The approach used here is:

1. **Outer bundle re-seal only** (not `--deep`):
  - Nested binaries keep CodeWeavers' Developer ID signatures
  - `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
  - The main executable keeps its entitlements but loses the hardened runtime

2. **PE modules need no signature** — stock CrossOver's PE files have none; the bundle seal covers them

3. **GPTK's `D3DMetal.framework` / `libd3dshared.dylib`** keep Apple's signature when copied with `ditto --noextattr`

### The Verified Recipe

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

### Why Not Strip the Signature?

Stripping the signature (what CXPatcher does by default) works only while the copy has no `com.apple.provenance` xattr. With the seal stripped, **every binary inside is SIGKILLed** (`wineserver --version` exits 137) and a *"CrossOver_Endfield_Patch is damaged and can't be opened"* dialog appears on every attempt.

---

## Post-Swap: Bottle Creation

After swapping modules, create the game bottle **from the patched app**:

```bash
./scripts/create-bottle.sh
```bash

This creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS (MetalFX) enabled
- MSync enabled

> **⚠️ Critical:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. A bottle or launcher created in the stock CrossOver keeps opening the **stock** app. Always create bottles from `CrossOver_Endfield_Patch.app`.

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### DX11 Device Creation Fails with `80004005`

The `ntdll.so` rpath is missing, so `cxcompatdb.so` fails to load and no graphics backend is applied. Verify:
```bash
otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

```bash

### ACE "Driver Error 13" Returns

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the **patched** app, not the stock CrossOver.

### Clicking a Bottle's Program Opens the Stock CrossOver

CrossOver
