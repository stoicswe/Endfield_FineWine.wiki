# Patch and Script Reference - Endfield_FineWine

## Overview

This document provides comprehensive reference information for the patches and scripts used in the Endfield_FineWine project. The project enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine installation, addressing compatibility issues with the game's anti-cheat system and graphics rendering.

## Technical Architecture

### Core Components

The Endfield_FineWine project consists of three main architectural components:

#### 1. **Rosetta 2 Bug Fixes**

- **Problem**: Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions and misclassifies privileged instructions like `mov rbx, cr3`
- **Solution**: Custom patches in `dlls/ntdll/unix/signal_x86_64.c` that:
  - Decode and skip `0F 1F` NOP instructions
  - Properly deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions
- **Impact**: Allows VMProtect/TenProtect anti-cheat to operate smoothly on macOS

#### 2. **ACE Anti-Cheat Port**

- **Source**: Ported from Linux dw-proton project
- **Components**:
  - 17 `ntoskrnl.exe` kernel backports for missing NT kernel functions
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll` to defeat ACE dispatcher probing
  - `NtDelayExecution` QPC timing fix in `ntdll.so` for timing-sensitive ACE checks
- **Purpose**: Bypasses ACE anti-cheat detection while allowing it to run uninterrupted

#### 3. **Surgical Module Swap**

- **Approach**: Minimal build with only three core modules swapped into CrossOver
- **Modules replaced**:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `x86_64-windows/ntoskrnl.exe` (17 kernel backports)
- **Why only 3 modules?**: All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries

### Graphics Translation Pipeline

#### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---|---|---|
| CrossOver Backend | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Most tested and reliable |
| Launch Flag | `-force-d3d11` | Ensures DirectX 11 path |
| GPTK Patch | v4 (optional) | Improves performance, ~50% RAM reduction |
| Upscaling | TAAU or AMD FSR3 | DLSS requires NGX fix |

#### Backend Comparison

| Backend | Flag | Performance | Mod Support | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ Best | ✅ Working | Recommended |
| **D3DMetal** | `-force-metal` | 🔶 Slower | ✅ Working | Functional but slower |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | White screen |

### Key Technical Innovations

#### 1. **LC_RPATH Dependency Fix**

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` to configure graphics backends. The minimal build didn't carry the custom rpath, causing `cxcompatdb.so` to fail loading. Fixed with:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

#### 2. **Bundle Identifier Separation**

The patched app uses `com.codeweavers.CrossOvEF` instead of `com.codeweavers.CrossOver` to ensure bottle launchers always target the patched version.

## Building and Installation

### Prerequisites

```bash

# Required tools

brew install bison mingw-w64 meson pkg-config

# Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# CrossOver 26.3 (licensed)

# Download from codeweavers.com

```bash

### Build Process

#### Step 1: Clone and Build Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (for understanding/auditing)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix ntdll.so rpath

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 3: Create Bottle and Install Game

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh    # Windows 11 64-bit, D3DMetal + DLSS + MSync

# Install Gryphline launcher

# Download from endfield.gryphline.com

# Use CrossOver → Arknights Endfield → Install Application into Bottle

```bash

### Patch Application

The patch system applies 24 patches to CrossOver's Wine 11.0:

```bash

# Apply all patches

git apply patches/

# Individual patch categories:

# - patches/x64/stage1-macos/ (Rosetta fixes)

# - patches/x64/stage2-dwproton/ (ACE anti-cheat port)

```text

## Patch and Script Reference

### Core Patch Files

#### 1. `dlls/ntdll/unix/signal_x86_64.c` (Rosetta Fixes)

```c
// Fix 1: Skip multi-byte NOP instructions
case 0x1F:
    // Decode instruction length and skip it
    break;

// Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION for privileged instructions
if (is_privileged_instr(opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}
```python

#### 2. `dlls/kernel32/module.c` (Int3 Dispatcher Spoof)

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    if ((p = wcsrchr(name, '/')) || (p = wcsrchr(name, '\\'))) name = p + 1;
    return (!wcsicmp(name, L"Endfield.exe") ||
            (!wcsicmp(name, L"EM-Win64-Shipping.exe")) ||
            (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)) && _wtoi(env) == 1));
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

if (needs_int3_hack() &&
    (!strcmp(function, "KiUserApcDispatcher") || !strcmp(function, "KiUserCallbackDispatcher"))) {
    return (FARPROC)&int3_stub;
}

# endif

```html

#### 3. `dlls/ntdll/unix/sync.c` (NtDelayExecution QPC Fix)

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

#### 4. `dlls/ntoskrnl.exe/` (17 Kernel Backports)

```c
// Examples of implemented functions in ntoskrnl.c
KeAcquireGuardedMutex, KeReleaseGuardedMutex,
PsGetProcessSessionId, PsGetProcessCreateTimeQuadPart,
PsGetThreadProcess, PsGetProcessImageFileName,
SeLocateProcessImageName, PsReferencePrimaryToken,
KeRegisterBugCheckCallback, KeRegisterBugCheckReasonCallback,
KeDeregisterBugCheckReasonCallback, MmGetVirtualForPhysical,
MmGetPhysicalMemoryRanges, PsGetContextThread,
KeCapturePersistentThreadState
```yaml

### Script Reference

#### Core Scripts

| Script | Purpose | Key Features |
|---|---|---|
| `scripts/build-wine.sh` | Builds patched Wine | Dependencies → fetch → patch → configure → build |
| `scripts/swap-into-crossover.sh` | Deploys modules into CrossOver | Re-signs, verifies bundle integrity |
| `scripts/create-bottle.sh` | Creates game bottle | Sets Windows 11, D3DMetal, DLSS, MSync |
| `scripts/launch-endfield.sh` | Launches game with debug logging | Handles wineserver cleanup, graphics args |
| `scripts/01-capture-failure.sh` | Captures failure logs | Uses `CX_LOG` + `--wait-children` |

#### Key Script Features

**Build Script (`build-wine.sh`)**:
- Minimal 64-bit-only Wine build
- Applies all patches automatically
- Supports step-by-step execution
- Live terminal dashboard with progress bars

**Swap Script (`swap-into-crossover.sh`)**:
- Creates backup of original CrossOver
- Swaps 3 core modules with verification
- Re-signs bundle with ad-hoc signature
- Handles GPTK4 integration (optional)

**Bottle Script (`create-bottle.sh`)**:
- Configures Windows 11 64-bit bottle
- Sets graphics backend and MSync
- Supports Metal HUD overlay
- Can update existing bottle settings

### Advanced Configuration

#### Graphics Backend Selection

```bash

# Set backend in bottle configuration

export CX_GRAPHICS_BACKEND=d3dmetal
export CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal

# Or via bottle script

BACKEND=d3dmetal ./scripts/create-bottle.sh
```text

#### Environment Variables

| Variable | Purpose | Values |
|---|---|---|
| `CX_GRAPHICS_BACKEND` | Graphics backend | `d3dmetal`, `dxmt`, `dxvk` |
| `WINEMSYNC` | Enable MSync | `1` |
| `PROTON_ENABLE_INT3_HACK` | Force int3 hack | `1` |
| `ROSETTA_ADVERTISE_AVX` | Advertise AVX support | `1` |

#### Bottle Configuration Keys

```ini

# cxbottle.conf

"Graphics" = {
    "Backend" = "d3dmetal"
    "DLSS" = "on"
    "MSync" = "on"
    "HighResolutionMode" = "off"
}

"EnvironmentVariables" = {
    "CX_GRAPHICS_BACKEND" = "d3dmetal"
    "WINEMSYNC" = "1"
}
```sql

## Troubleshooting

### Common Issues and Solutions

#### 1. **Black Screen on Launch**

**Cause**: Game defaults to DirectX 12 (unsupported)
**Solution**: Use `-force-d3d11` flag or select "Launch with DirectX 11" in launcher

#### 2. **ACE "Driver Error 13"**

**Cause**: Patched modules not loading
**Solution**: Verify patched app is being used, check `ntdll.so` rpath fix

#### 3. **White Screen After Game Update**

**Cause**: Game resets renderer to DirectX 12
**Solution**: Re-select DirectX 11 in launcher or use `-force-d3d11`

#### 4. **Module Swap Issues**

**Cause**: Bundle signature problems
**Solution**: Use `swap-into-crossover.sh` which properly re-signs the bundle

### Debug Logging

```bash

# Full debug log

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Lightweight (errors only)

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1
```bash

## Additional Resources

### Related Documentation

- **[Installation Guide](docs/installation.md)**: Step-by-step setup instructions
- **[Graphics Performance](docs/graphics-performance.md)**: Backend comparison and optimization
- **[Technical Architecture](docs/technical.md)**: Deep dive into implementation details
- **[Troubleshooting](docs/troubleshooting.md)**: Common issues and solutions
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)**: Optimization for memory-constrained systems

### Project Resources

- **GitHub Repository**: https://github.com/stoicswe/Endfield_FineWine
- **Project Website**: https://endfield-finewine.web.app
- **Releases**: https://github.com/stoicswe/Endfield_FineWine/releases
- **Documentation Index**: [docs/README.md](docs/README.md)

### Key Contributors

- **dw-proton / Dawn Winery**: Original ACE patches
- **CodeWeavers**: CrossOver Wine distribution
- **Apple Game Porting Toolkit**: D3DMetal support
- **Khronos Group MoltenVK**: Vulkan-on-Metal layer
- **Community Contributors**: Various bug reports and fixes

## License and Credits

### License

- **Original project tooling, scripts, documentation**: GNU GPL-3.0-or-later
- **Patches**: LGPL-2.1-or-later (modifications to Wine)
- **CrossOver, Wine, Apple's GPTK, Game**: Respective licenses - you must own licensed copies

### Credits

- **dw-proton / Dawn Winery**: Linux ACE/Endfield patches
- **CodeWeavers CrossOver**: Foundation build
- **Apple Game Porting Toolkit**: D3DMetal
- **Khronos Group MoltenVK**: Vulkan-on-Metal layer
- **WineHQ Bug 45083**: Prior art that framed the Rosetta VMProtect problem

## Conclusion

The Endfield_FineWine project successfully enables **Arknights: Endfield** to run on Apple Silicon macOS by:

1. **Fixing Rosetta 2 compatibility issues** with VMProtect/TenProtect anti-cheat
2. **Porting dw-proton ACE patches** to CrossOver's Wine
3. **Implementing surgical module swaps** for minimal compatibility changes
4. **Providing comprehensive build and deployment scripts** for reproducibility

The solution maintains the integrity of the anti-cheat system while providing a near-native macOS gaming experience through Apple's D3DMetal graphics stack.
