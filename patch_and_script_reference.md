# Patch and Script Reference

## Overview

This page documents the patches and scripts used to make **Arknights: Endfield** work on Apple Silicon Macs through CrossOver Wine. It provides comprehensive information about the patch collection, build scripts, deployment procedures, and technical details needed to set up and maintain the Endfield_FineWine compatibility solution.

## Available Patches

### Stage 1 Patches (Rosetta 2 Fixes)

These patches address macOS-specific Rosetta 2 translation issues that prevent the game from launching.

#### 1. NOP Exception Fix (`signal_x86_64.c`)

**Purpose:** Fixes Rosetta 2's incorrect handling of multi-byte `0F 1F` NOP instructions emitted by VMProtect/TenProtect.

**Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms of `0F 1F` incorrectly raise an illegal-instruction fault, triggering Wine\'s SEH exception handling and causing an infinite recursive fault loop.

**Solution:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment `RIP` past the instruction.

**File:** `patches/stage1-macos/dlls/ntdll/unix/signal_x86_64.c`

**Usage:** Automatically applied during the build process.

#### 2. Privileged Instruction Classification Fix

**Purpose:** Fixes Rosetta 2's misclassification of privileged instructions like `mov rbx, cr3`.

**Problem:** ACE kernel driver reads `CR3` as an anti-virtual-machine probe. On real x86 hardware, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`, causing ACE to abort with "driver error 13".

**Solution:** In `segv_handler`, inspect the faulting opcode with Wine\'s `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions.

**File:** `patches/stage1-macos/dlls/ntdll/unix/signal_x86_64.c`

## Stage 2 Patches (dw-proton ACE Patches)

These patches port the Linux dw-proton anti-cheat fixes to CrossOver\'s Wine 11.0.

### 2.1 Kernel32 Dispatcher Spoof

**Purpose:** Spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat ACE\'s TenProtect dispatcher hook.

**Problem:** ACE\'s tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks these dispatcher symbols to detect debugger presence and intercept dispatchers.

**Solution:** Spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

**File:** `patches/stage2-dwproton/dlls/kernel32/module.c`

**Key Features:**
- Guarded by `#ifdef __x86_64__` (only applies to x86_64 builds)
- Gated by `needs_int3_hack()` matching `Endfield.exe` or `EM-Win64-Shipping.exe`
- Force-enabled via `PROTON_ENABLE_INT3_HACK=1` environment variable

### 2.2 NtDelayExecution QPC Timing

**Purpose:** Replaces relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops to avoid ACE anti-cheat timeouts.

**Problem:** ACE performs timing checks sensitive to sleep granularity.

**Solution:** Reimplement `NtDelayExecution` using QPC for high-resolution timing.

**File:** `patches/stage2-dwproton/dlls/ntdll/unix/sync.c`

### 2.3 ntoskrnl.exe Em-backports

**Purpose:** Implements 17 kernel routines missing from Wine that ACE expects from its Windows kernel driver.

**Problem:** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports not present in Wine.

**Solution:** Backported implementations and stubs for missing functions including:
- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

**File:** `patches/stage2-dwproton/dlls/ntoskrnl.exe/`

## Build and Deployment Scripts

### Build Scripts

#### `./scripts/build-wine.sh`

**Purpose:** Builds the patched Wine from source with all necessary patches applied.

**Usage:**
```bash

# Full build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine
./scripts/build-wine.sh build      # Build Wine
```yaml

**Key Features:**
- Builds minimal 64-bit-only Wine (no bundled fonts/TLS/graphics libs)
- Applies all 24 patches automatically
- Supports both full build and step-by-step execution
- Generates detailed logs in `build/*.log`

#### `./scripts/build-moltenvk.sh`

**Purpose:** Builds patched MoltenVK for Vulkan support.

**Usage:**
```bash
./scripts/build-moltenvk.sh
```bash

### Deployment Scripts

#### `./scripts/swap-into-crossover.sh`

**Purpose:** Deploys patched Wine modules into a copy of CrossOver and re-seals the bundle.

**Usage:**
```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4 (optional)

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# With mod chain support

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```html

**Key Features:**
- Creates patched CrossOver copy (`CrossOver_Endfield_Patch.app`)
- Swaps 3 core modules: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
- Adds `@loader_path/../../../lib64` rpath to `ntdll.so`
- Re-seals bundle with ad-hoc signature
- Verifies bundle integrity

#### `./scripts/create-bottle.sh`

**Purpose:** Creates the "Arknights Endfield" bottle with optimal settings.

**Usage:**
```bash
./scripts/create-bottle.sh    # Creates bottle with D3DMetal + DLSS + MSync

# With custom settings

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```text

**Key Features:**
- Creates Windows 11 64-bit bottle named "Arknights Endfield"
- Sets graphics backend to D3DMetal by default
- Enables DLSS and MSync
- Can update existing bottle settings

## Applying Patches

### Manual Patch Application

If you need to apply patches manually:

```bash

# Navigate to the Wine source directory

cd /path/to/wine-build64

# Apply patches (assuming you're in the Endfield_FineWine repo root)

git apply patches/stage1-macos/dlls/ntdll/unix/signal_x86_64.c
git apply patches/stage2-dwproton/

# Or apply all patches at once

./scripts/build-wine.sh apply
```bash

### Patch Verification

After applying patches, verify they were applied correctly:

```bash

# Check if patches are applied

cd /path/to/wine-build64
git status  # Should show modified files

# Verify specific patches

grep -r "Rosetta Fix 1" patches/
grep -r "workaround for tpshell" patches/
```bash

## Using Scripts

### Launch Script

#### `./scripts/launch-endfield.sh`

**Purpose:** Launches Endfield with proper Wine configuration and cleanup.

**Usage:**
```bash

# Basic launch

./scripts/launch-endfield.sh

# With debug logging

DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log

# With custom graphics args

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```text

**Key Features:**
- Handles wineserver cleanup
- Applies graphics arguments
- Supports debug logging levels
- Manages CrossOver environment

### Direct Wine Launch

For advanced users who want to launch directly:

```bash

# Using the patched CrossOver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# With debug logging

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all
```bash

## Technical Details

### Module Swap Architecture

The patched Wine uses a surgical module swap approach:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries remain stock CodeWeavers binaries.

### RPATH Dependency

CrossOver\'s `ntdll.so` dynamically loads `cxcompatdb.so` at process startup. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The patched `ntdll.so` includes `@loader_path/../../../lib64` rpath to ensure proper dependency resolution.

### Build Configuration

The patched Wine is built with these key options:
- 64-bit-only (no 32-bit support)
- Minimal build (no bundled fonts/TLS/graphics libs)
- Uses standard toolchain (no `cx-llvm`/`win32on64` needed)
- Rosetta 2 compatible (x86_64 build)

## Troubleshooting

### Common Issues

#### "CrossOver.app is version X, expected 26.3"

**Solution:** The swap needs a matching Wine ABI. Install CrossOver 26.3.

#### "CrossOver_Endfield_Patch is damaged and can\'t be opened"

**Solution:** The patched bundle\'s signature seal is missing or broken. Re-run `./scripts/swap-into-crossover.sh` to re-seal it.

#### "ACE 'driver error 13' comes back"

**Solution:** The patched `ntdll.so`/`ntoskrnl.exe` aren\'t loading. Verify the swap paths and that you launched the *patched* app.

#### "The launcher opens and then immediately closes"

**Solution:** The launcher\'s Chromium/QtWebEngine renderer crashes on the GUI path. Use the direct wine path instead: `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`.

### Debug Logging

To capture debug logs:

```bash

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  --debugmsg err+all
```bash

## References

### Related Documentation

- [Installation Guide](installation.md) - Step-by-step setup instructions
- [Technical Architecture](technical.md) - Deep dive into the technical implementation
- [Graphics Performance](graphics-performance.md) - Graphics backend details
- [Troubleshooting](troubleshooting.md) - Common issues and solutions

### Patch Sources

- [dw-proton](https://dawn.wine/) - Linux ACE/Endfield patches that stage 2 ports
- [CodeWeavers CrossOver](https://www.codeweavers.com/crossover) - Foundation this builds on
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) - D3DMetal
- [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK) - Vulkan-on-Metal layer

### Build Dependencies

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config

# Optional: patched clang (for win32on64)

brew install gcenx/wine/cx-llvm

# macOS 15+ required for AVX/AVX2 support

```text

## License and Credits

### Patch Licensing

- **Original project tooling, scripts, documentation:** GNU GPL-3.0-or-later
- **Patches (`patches/`):** Modifications to Wine, so LGPL-2.1-or-later (Wine's license)
- **dw-proton patches:** Retain upstream authors' rights

### Credits

- **dw-proton / Dawn Winery** — Linux ACE/Endfield patches that stage 2 ports
- **CodeWeavers CrossOver** — Foundation this builds on
- **Apple Game Porting Toolkit** — D3DMetal
- **Khronos Group MoltenVK** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** — Prior art that framed the Rosetta VMProtect problem

## Contributing

### Upstream Contributions

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

### Local Improvements

- PRs to improve build/deploy scripts
- Packaging improvements (e.g., a CXPatcher-style overlay)
- Testing on more chips/macOS versions

## Quick Reference

### Essential Commands

```bash

# Build everything

./scripts/build-wine.sh all

# Deploy to CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh

# Debug logging

DEBUG=light ./scripts/launch-endfield.sh
```text

### Key Environment Variables

| Variable | Purpose | Default |
|---|---|---|
| `MOD_CHAIN` | Enable mod chain support | 0 |
| `GPTK_DIR` | Path to GPTK4 installation | Not set |
| `MSYNC` | Enable/disable MSync | 1 |
| `BACKEND` | Graphics backend (d3dmetal/dxmt/dxvk) | d3dmetal |
| `DEBUG` | Debug logging level | Not set |

This reference provides everything needed to understand, build, and maintain the Endfield_FineWine patches and scripts for running Arknights: Endfield on Apple Silicon Macs.
