# Endfield_FineWine Wiki — How It Works: Patch and Script Reference

## Overview

This page serves as the comprehensive reference for all patches and scripts used in the Endfield_FineWine project. It documents the Wine module patches, build scripts, deployment scripts, and launch scripts that enable Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine.

> **Status (2026-09-23):** ✅ Verified working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

---

## Table of Contents

1. [Patches](#patches)
2. [Build Scripts](#build-scripts)
3. [Deployment Scripts](#deployment-scripts)
4. [Launch Scripts](#launch-scripts)
5. [NotProton Integration Scripts](#notproton-integration-scripts)
6. [Troubleshooting Scripts](#troubleshooting-scripts)
7. [Related Documentation](#related-documentation)

---

## Patches

The project applies two main categories of patches to CrossOver's Wine 11.0 build:

### Stage 1: Rosetta 2 Bug Fixes (`patches/stage1-macos/`)

These are original fixes addressing Rosetta 2 signal handling bugs that affect VMProtect/TenProtect protected games on Apple Silicon.

| Patch | File | Purpose |
|-------|------|---------|
| `0F 1F NOP-skip` | `dlls/ntdll/unix/signal_x86_64.c` | Decode multi-byte `0F 1F` NOP instructions and skip them past `RIP`, preventing infinite SEH recursive fault loops from VMProtect's NOP-emitting code |
| Privileged instruction fix | `dlls/ntdll/unix/signal_x86_64.c` | Detect `mov cr3` privileged instructions and deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, allowing ACE anti-cheat to pass its anti-VM check |
| `handle_cet_nop` enhancement | `dlls/ntdll/unix/signal_x86_64.c` | Extended CrossOver's existing CET NOP handler to also cover `0F 1F` group NOPs |

**Key fix location:** `dlls/ntdll/unix/signal_x86_64.c` — `segv_handler` function, `TRAP_x86_PRIVINFLT` case

**Reference:** WineHQ Bug 45083 (near-exact analog for VMProtect exception recursion under Wine-on-macOS)

### Stage 2: dw-proton ACE Port (`patches/stage2-dwproton/`)

Ported from the Linux dw-proton (Dawn Winery) project, these patches enable ACE anti-cheat initialization.

| Patch Category | Files | Purpose |
|----------------|-------|---------|
| `int3-stub spoof` | `dlls/kernel32/module.c` | Return naked `int3` (`0xCC`) stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` via `GetProcAddress`, defeating TenProtect's dispatcher hook/probe |
| `NtDelayExecution` QPC | `dlls/ntdll/unix/sync.c` | Reimplement relative waits using `NtQueryPerformanceCounter` + busy-`select()` for timing-sensitive applications |
| `ntoskrnl.exe` em-backports (17 functions) | `dlls/ntoskrnl.exe/` | Implement/stub kernel functions ACE calls: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsReferencePrimaryToken`, etc. |
| `create_process_object` fix | `dlls/ntoskrnl.exe/ntoskrnl.c` | Fix process creation object handling |
| `lsass.exe` stub | `programs/lsass.exe` | Ship a stub `lsass.exe` for ACE-CORE's process list scanning (§14-ace-core-regression.md §11) |

**Full patch inventory:** See `patches/README.md` for complete list with licensing information (LGPL-2.1-or-later for Wine modifications, dw-proton patches retain upstream authors' rights).

### Downstream Fix (Oct 2026 ACE-CORE Regression)

For the late-2026 Endfield update that introduced `ACE-CORE*.sys` drivers:

| Patch | Downstream ID | Fixes |
|-------|---------------|-------|
| `DriverInit` return-address bits | `ace-core/0003` | OR `0xFFFF800000000000` into return address so ACE-CORE's kernel-bit check passes |
| `lsass.exe` stub + startup | `ace-core/0007` | Add `lsass.exe` process and start from `wineboot`; ACE-CORE scans for it |
| MDL/section-view implementations | `ace-core/0010` | `MmProbeAndLockPages`, `MmBuildMdlForNonPagedPool`, `MmMapLockedPagesSpecifyCache` — fix NULL dereference in driver host |
| Process/thread notify routines | `ace-core/0017` | Implement `PsSetCreateProcessNotifyRoutineEx`, `PsSetCreateThreadNotifyRoutine` |

**Note:** The downstream fork `mary-ext/crossover-wine-endfield` has already ported these fixes. See `project-information/14-ace-core-regression.md` for full details.

---

## Build Scripts

### `scripts/build-wine.sh`

Builds the patched CrossOver Wine from source. Supports modular execution.

**Usage:**

```bash

# One-shot build (deps → fetch → patches → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for troubleshooting)

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-only Wine under Rosetta
./scripts/build-wine.sh build      # make -j (build the Wine tree)
```python

**Important notes:**

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- **Minimal build** (no bundled fonts/TLS/graphics libs). Only 3 core modules are swapped into CrossOver, which provides everything else.
- **Dependencies:** `bison` (≥3.0, must be on PATH before macOS system bison 2.3), `mingw-w64`, `meson`, `pkg-config`, `flex`, `git`, `make`
- **Environment setup** (from GabLeRoux `build_local.sh`):

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # or system clang if building 64-only
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

- **Build target:** CrossOver 26.3 source (the release whose `CrossOver.app` is installed; source available at `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz`)
- **Build time:** ~20–60 min on a 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner
- **Output:** Binaries land in `usr/local/bin/` (`wine64`, optionally `wine32on64`) inside the install/artifact tree

### `scripts/package.sh`

Packages the built Wine for deployment:

```bash
./scripts/package.sh
```bash

Creates the ad-hoc signed patched app bundle ready for module swapping.

### `scripts/apply-modules.sh`

Applies the patched modules into the CrossOver bundle:

```bash
./scripts/apply-modules.sh
```bash

Swaps `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into `CrossOver_Endfield_Patch.app`, re-signs the bundle, and verifies it.

**Module locations after swap:**

| Module | CrossOver Path |
|--------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` |

---

## Deployment Scripts

### `scripts/swap-into-crossover.sh`

The primary deployment script — copies CrossOver, swaps modules, handles code-signing, and produces the patched app.

**Usage:**

```bash

# Scripted (recommended) — creates patched app from stock CrossOver

./scripts/swap-into-crossover.sh

# With GPTK4/D3DMetal 4 installation

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Skip GPTK installation

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Mod chain support (optional)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```text

**What it does (automated):**

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Patches bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and seed launcher archives
4. Re-seals the bundle with ad-hoc signature
5. Verifies the bundle passes `codesign --verify --deep --strict`
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Manual deployment equivalent** (for audit/understanding):

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Patch ntdll.so rpath for cxcompatdb.so (critical for D3DMetal/DXMT)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed on launch. The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4) requires re-signing the outer bundle with ad-hoc signature while keeping nested CodeWeavers signatures and entitlements intact.

**Module swap verification:** After swapping, verify:

```bash

# Check ntdll.so has the rpath

install_name_tool -d ntdll.so | grep lib64

# Check cxcompatdb loads correctly

CX_LOG=1 "$CXR/bin/wine" --bottle "Arknights Endfield" -c "echo test" 2>&1 | grep "set_graphics_backend"
```bash

---

### `scripts/create-bottle.sh`

Creates the Arknights Endfield bottle with proper settings.

**Usage:**

```bash

# Create bottle with default settings (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# Re-apply settings to existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for stability

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh

# Enable Metal HUD on re-apply

UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh

# Specify custom backend

BACKEND=dxmt ./scripts/create-bottle.sh
```text

**Bottle settings applied:**

| Setting | Value | `cxbott
