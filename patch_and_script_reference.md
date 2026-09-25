# Patch and Script Reference

## Overview

This page serves as a comprehensive reference for all patches and scripts used in the Endfield_FineWine project. It documents the modifications made to CrossOver's Wine, the build and deployment scripts, and provides guidance for using and maintaining the patched environment.

## Patch Documentation

### Stage 1: Rosetta 2 Bug Fixes

#### 1. NOP Skip Fix (`signal_x86_64.c`)

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Purpose:** Fixes Rosetta 2's illegal instruction fault on multi-byte NOPs (`0F 1F` family)

**Problem:** VMProtect emits `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Rosetta 2 incorrectly raises an illegal instruction fault on these no-op instructions, causing a SEH exception loop.

**Solution:** Added `case 0x1F` to `handle_cet_nop` function to decode and skip multi-byte NOP instructions.

**Code Snippet:**
```c
// In handle_cet_nop function
case 0x1F: {
    // Decode NOP length and advance RIP
    uint8_t modrm = *rip;
    int length = 1;
    
    if ((modrm & 0xF0) == 0x10) { // 0F 1F /0
        length = 2; // 0F 1F
        if (modrm == 0x1F) {
            length = 3; // 0F 1F /0 (nop ecx)
        }
    }
    // Additional NOP decoding logic...
    rip += length;
    continue;
}
```text

**Impact:** Allows VMProtect/TenProtect to run without crashing on Apple Silicon.

#### 2. Privileged Instruction Fix (`signal_x86_64.c`)

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Purpose:** Fixes Rosetta 2's misclassification of privileged instructions like `mov rbx, cr3`

**Problem:** ACE's kernel driver reads `CR3` control register as an anti-VM probe. On real x86 hardware, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Rosetta 2 incorrectly generates an invalid opcode fault instead, causing ACE to fail with "driver error 13."

**Solution:** Enhanced `segv_handler` to check for privileged instructions using `is_privileged_instr()` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`.

**Code Snippet:**
```c
// In segv_handler function
if (is_privileged_instr(faulting_opcode)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
    exception_flags = 0;
} else {
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
    exception_flags = 0;
}
```text

### Stage 2: dw-proton Anti-Cheat Patches

#### 3. KiUser*Dispatcher Int3 Spoof (`kernel32/module.c`)

**File:** `dlls/kernel32/module.c`

**Purpose:** Spoofs `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat ACE's TenProtect dispatcher hook

**Problem:** ACE resolves these ntdll dispatcher entry points to install hooks and detect Wine. Returning real dispatcher addresses exposes Wine to detection.

**Solution:** Intercept `GetProcAddress` calls for these symbols and return a naked `int3` stub instead.

**Code Snippet:**
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    BOOL ret = FALSE;
    
    if ((p = wcsrchr(name, '/')) || (p = wcsrchr(name, '\\')))
        name = p + 1;
    
    ret = (!wcsicmp(name, L"Endfield.exe")) ||
          (!wcsicmp(name, L"EM-Win64-Shipping.exe"));
    
    WCHAR env[8];
    if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
        if (_wtoi(env) == 1) ret = TRUE;
    
    return ret;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

FARPROC get_proc_address(LPCSTR dll, LPCSTR proc) {
    if (needs_int3_hack() &&
        (!strcmp(proc, "KiUserApcDispatcher") ||
         !strcmp(proc, "KiUserCallbackDispatcher"))) {
        return (FARPROC)&int3_stub;
    }
    // Original GetProcAddress logic...
}

# endif

```text

**Environment Variables:**
- `PROTON_ENABLE_INT3_HACK=1` - Force-enable the hack for any process

#### 4. NtDelayExecution QPC Timing (`sync.c`)

**File:** `dlls/ntdll/unix/sync.c`

**Purpose:** Reimplements relative waits using QueryPerformanceCounter for timing-sensitive ACE

**Problem:** ACE performs timing checks sensitive to sleep granularity. Standard `NtDelayExecution` uses system time, which has insufficient resolution.

**Solution:** Replace relative waits with high-resolution QPC spin loops.

**Code Snippet:**
```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

#### 5. ntoskrnl.exe Em-Backports

**File:** `dlls/ntoskrnl.exe/` (multiple files)

**Purpose:** Implements 17 missing NT kernel functions required by ACE

**Functions Implemented:**
- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- Token & security: `PsReferencePrimaryToken`, `SeLocateProcessImageName` (follow-up)
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`
- Process creation: `create_process_object` fix

**Impact:** Allows ACE's kernel driver to function without crashing.

## Script Documentation

### Build Scripts

#### `./scripts/build-wine.sh`

**Purpose:** Builds the patched Wine from source

**Usage:**
```bash

# Full build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Compile
```bash

**Key Features:**
- Builds 64-bit-only Wine for Rosetta 2 compatibility
- Applies all patches automatically
- Uses minimal build configuration (no bundled fonts/TLS/graphics libs)
- Supports parallel compilation with `make -j$(sysctl -n hw.ncpu)`

#### `./scripts/build-moltenvk.sh`

**Purpose:** Builds patched MoltenVK for Vulkan support

**Usage:**
```bash
./scripts/build-moltenvk.sh
```bash

**Features:**
- Builds MoltenVK with necessary extensions for CrossOver
- Patches for Endfield-specific Vulkan issues
- Requires full Xcode installation

### Deployment Scripts

#### `./scripts/swap-into-crossover.sh`

**Purpose:** Deploys patched Wine modules into CrossOver

**Usage:**
```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4 integration

GPTK_DIR="/path/to/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh
```text

**Process:**
1. Creates backup of original CrossOver
2. Copies patched modules:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 spoof)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Applies `@rpath` fixes for `cxcompatdb.so` loading
4. Re-signs bundle with ad-hoc signature
5. Verifies and moves to `/Applications/CrossOver_Endfield_Patch.app`

#### `./scripts/create-bottle.sh`

**Purpose:** Creates the "Arknights Endfield" bottle with optimal settings

**Usage:**
```bash
./scripts/create-bottle.sh    # Create new bottle
UPDATE=1 ./scripts/create-bottle.sh  # Update existing bottle
```bash

**Bottle Configuration:**
- Windows version: Windows 11 64-bit
- Graphics backend: D3DMetal
- DLSS: Enabled (MetalFX)
- MSync: Enabled
- High Resolution Mode: Disabled

### Game Management Scripts

#### `./scripts/launch-endfield.sh`

**Purpose:** Launches Endfield with optimal settings and debug logging

**Usage:**
```bash

# Basic launch with DirectX 11

./scripts/launch-endfield.sh

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Launch with full debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Override graphics arguments

GFXARGS="-force-d3d11 -force-vulkan" ./scripts/launch-endfield.sh
```text

**Features:**
- Automatically sets `-force-d3d11` for stable gameplay
- Supports custom graphics arguments via `GFXARGS`
- Handles `wineserver` cleanup
- Provides debug logging options

#### `./scripts/01-capture-failure.sh`

**Purpose:** Captures failure logs for debugging

**Usage:**
```bash
./scripts/01-capture-failure.sh
```bash

**Features:**
- Captures Wine debug logs
- Handles CrossOver's wrapper complications
- Provides both lightweight and full debug modes
- Supports `--debugmsg` channel filtering

### Utility Scripts

#### `./scripts/swap-into-crossover.sh` (Manual Mode)

**Purpose:** Manual deployment for advanced users

**Usage:**
```bash

# Manual deployment steps

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Apply rpath fix

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

## Patch Application Guide

### Applying Patches to Source

**Prerequisites:**
- CrossOver 26.3 source tarball
- Patched clang/LLVM (for win32on64 support)

**Steps:**
```bash

# Clone repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Apply patches

git apply patches/stage1-macos/*.patch
git apply patches/stage2-dwproton/*.patch

# Verify patches applied cleanly

git status
```bash

### Patch Verification

**Check Patch Application:**
```bash

# Verify all patches applied

git apply --check patches/stage1-macos/*.patch
git apply --check patches/stage2-dwproton/*.patch

# View patch details

git show <patch-hash>
```bash

**Verify Build:**
```bash

# Check for expected symbols in built modules

nm -j build/wine-build64/dlls/ntdll/ntdll.so | grep -E "handle_cet_nop|is_privileged_instr"

# Verify ntoskrnl exports

nm -j build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe | grep -E "KeAcquireGuardedMutex|PsGetProcessImageFileName"
```yaml

## Configuration Options

### Environment Variables

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `PROTON_ENABLE_INT3_HACK` | Force-enable int3 dispatcher spoof | Not set | `export PROTON_ENABLE_INT3_HACK=1` |
| `DEBUG` | Debug logging level | Not set | `export DEBUG=light` |
| `GFXARGS` | Additional graphics arguments | Not set | `export GFXARGS="-force-d3d11"` |
| `GPTK_DIR` | Path to GPTK4 installation | Not set | `export GPTK_DIR="/Volumes/GPTK/redist/lib/external"` |

### Bottle Configuration

**Key Settings in `cxbottle.conf`:**
```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
```text

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Broken bundle signature

**Solution:**
```bash

# Cancel "Move to Trash" dialog

# Re-run swap script

./scripts/swap-into-crossover.sh
```bash

#### Issue: White/blank screen after game update

**Cause:** Game reset to Vulkan/DX12 renderer

**Solution:**
```bash

# Force DirectX 11 via launcher

# Or use launch script

./scripts/launch-endfield.sh
```bash

#### Issue: `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** Incorrect graphics DLL configuration

**Solution:**
```bash

# Restore default CrossOver graphics DLLs

# Use launcher instead of direct launch

```bash

#### Issue: ACE "driver error 13"

**Cause:** Missing ntoskrnl exports or int3 hack not applied

**Solution:**
```bash

# Verify patched modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Re-apply patches if needed

./scripts/swap-into-crossover.sh
```bash

### Debug Logging

**Enable Debug Logging:**
```bash

# Lightweight (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Specific channels

./scripts/launch-endfield.sh --debugmsg "+seh,+module,+ntoskrnl"
```text

## File Structure Reference

```text
Endfield_FineWine/
├── patches/
│   ├── stage1-macos/          # Rosetta 2 bug fixes
│   │   ├── 0001-signal_x86_64.c.patch
│   │   └── ...
│   └── stage2-dwproton/       # dw-proton anti-cheat patches
│       ├── 0001-em-backports/
│       ├── 0002-misc/         # int3 hack, NtDelayExecution, etc.
│       └── ...
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── 01-capture-failure.sh
│   └── ...
├── docs/
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── ... (other documentation)
│   └── technical.md
├── README.md
└── LICENSE
```text

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Graphics backend optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Under-the-hood technical details
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained system optimization

## License Information

- **Scripts and Documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **dw-proton patches:** Retain upstream authors' rights
- **CrossOver:** Proprietary (licensed separately)

## Credits

- **dw-proton / Dawn Winery** - Linux ACE/Endfield patches
- **CodeWeavers CrossOver** - Foundation build
- **Apple Game Porting Toolkit** - D3DMetal
- **Khronos Group MoltenVK** - Vulkan-on-Metal layer
- **WineHQ Bug 45083** - Prior art for Rosetta VMProtect problem

This reference page provides comprehensive documentation for all patches and scripts used in the Endfield_FineWine project, enabling users to understand, maintain, and troubleshoot the patched CrossOver Wine environment for running Arknights: Endfield on Apple Silicon macOS.
