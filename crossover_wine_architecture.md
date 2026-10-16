# CrossOver Wine Architecture

## Overview

The CrossOver Wine architecture for Endfield_FineWine represents a sophisticated compatibility layer that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. This architecture combines multiple novel technical solutions to overcome the inherent challenges of running Windows games on macOS.

## Core Architecture Components

### 1. Wine Build System

#### Minimal 64-bit-Only Wine

```mermaid
flowchart TD
    A[Rosetta 2] --> B[CrossOver Wine 11.0]
    B --> C[Patched Modules]
    C --> D[Anti-Cheat Fixes]
    C --> E[Graphics Translation]
    D --> F[Endfield.exe]
    E --> G[Apple Silicon GPU]
```html

The architecture builds a **minimal 64-bit-only Wine** that:
- Uses the standard toolchain (Homebrew clang + mingw-w64)
- Avoids the now-unavailable patched CrossOver clang
- Focuses only on essential compatibility components
- Maintains compatibility with CrossOver's existing graphics and windowing systems

#### Build Process

```bash

# Build the patched Wine

./scripts/build-wine.sh all          # deps → fetch → patch → configure → build

# Key build characteristics:

# - 64-bit-only (Endfield is x64 only)

# - Minimal dependencies (no bundled fonts/TLS/graphics libs)

# - Custom patches applied via git apply

# - Built under `arch -x86_64` (Rosetta host)

```text

### 2. Surgical Module Replacement Strategy

Instead of replacing the entire monolithic CrossOver app, the architecture **surgically swaps only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**Why only 3 modules?**
- All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries
- Reduces risk and maintains compatibility with CrossOver's ecosystem
- Allows focused fixes without breaking existing functionality

### 3. Dynamic Linker `LC_RPATH` Corrections

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` for graphics backend configuration. The patched build ensures proper dependency resolution:

```bash

# Before: Missing rpath caused silent failures

# After: Proper rpath injection

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures D3DMetal initializes correctly and CrossOver's backend selection works as expected.

## Technical Architecture Details

### 1. Rosetta 2 Bug Fixes

#### Bug Fix 1: Multi-byte NOP Exception Handling

**Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOPs. Under Rosetta 2, some forms raise illegal-instruction faults, causing infinite SEH recursive fault loops.

**Solution:** In `dlls/ntdll/unix/signal_x86_64.c`, decode instruction length and skip past `0F 1F` instructions:

```c
// When handling 0F 1F multi-byte NOPs
if (opcode == 0x0F) {
    decode_instruction_length();
    RIP += instruction_length;  // Skip NOP
}
```text

#### Bug Fix 2: Privileged Instruction Classification

**Problem:** ACE's `mov rbx, cr3` anti-VM probe generates different exceptions under Rosetta 2 vs. real x86 hardware.

**Solution:** Inspect faulting opcode before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
if (is_privileged_instr(faulting_opcode)) {
    deliver EXCEPTION_PRIV_INSTRUCTION;  // Match Linux behavior
} else {
    deliver EXCEPTION_ILLEGAL_INSTRUCTION;
}
```javascript

### 2. Anti-Cheat Port from dw-proton

#### Kernel Backports (17 Functions)

The architecture ports dw-proton's anti-cheat patches to CrossOver's Wine 11.0:

| Function | Purpose | Status |
|---|---|---|
| `KeAcquireGuardedMutex` | Guarded mutex primitives | ✅ Implemented |
| `KeReleaseGuardedMutex` | Guarded mutex cleanup | ✅ Implemented |
| `PsGetProcessSessionId` | Process session metadata | ✅ Implemented |
| `PsGetProcessCreateTimeQuadPart` | Process creation timing | ✅ Implemented |
| `PsGetThreadProcess` | Thread process linkage | ✅ Implemented |
| `KeRegisterBugCheckCallback` | Bug check registration | ✅ Stubbed |
| `KeRegisterBugCheckReasonCallback` | Bug check reason registration | ✅ Stubbed |
| `KeDeregisterBugCheckReasonCallback` | Bug check reason cleanup | ✅ Stubbed |
| `MmGetVirtualForPhysical` | Virtual-to-physical mapping | ✅ Semi-stubbed |
| `PsGetProcessImageFileName` | Process image name | ✅ Implemented |
| `SeLocateProcessImageName` | Security image location | ✅ Implemented |
| `PsReferencePrimaryToken` | Primary token reference | ✅ Implemented |
| `PsGetContextThread` | Thread context retrieval | ✅ Implemented |
| `KeCapturePersistentThreadState` | Thread state capture | ✅ Stubbed |
| `MmGetPhysicalMemoryRanges` | Physical memory enumeration | ✅ Implemented |
| `PsGetProcessPeb` | Process Environment Block | ✅ Implemented |

#### KiUser*Dispatcher Int3 Spoof

**Purpose:** Defeat ACE's TenProtect dispatcher hook by returning controlled breakpoints instead of real dispatcher addresses.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    // Check if process is Endfield.exe or EM-Win64-Shipping.exe
    // Also check PROTON_ENABLE_INT3_HACK environment variable
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function, "KiUserApcDispatcher") == 0 ||
     strcmp(function, "KiUserCallbackDispatcher") == 0)) {
    return (FARPROC)&int3_stub;
}

# endif

```html

#### NtDelayExecution QPC Timing

**Purpose:** Replace relative waits with high-resolution QueryPerformanceCounter spin loops to avoid ACE anti-cheat timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns ticks → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```python

### 3. Graphics Translation Pipeline

#### Backend Architecture

```mermaid
flowchart TD
    A[Endfield.exe] --> B[Unity Engine]
    B --> C{Renderer?}
    C -->|DirectX 11| D[DXMT]
    C -->|DirectX 12| E[VKD3D + MoltenVK]
    C -->|Vulkan| F[MoltenVK]
    
    D --> G[Metal Framework]
    E --> G
    F --> G
```yaml

#### Recommended Configuration (October 2026)

| Setting | Value | Rationale |
|---|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Thinner translation layer |
| **Launch Flag** | `-force-d3d11` | Ensures DirectX 11 path |
| **GPTK4 Patch** | v4 (optional) | Performance gains (120fps, 50% RAM reduction) |
| **Upscaling** | TAAU or AMD FSR3 | Stock DXMT compatibility |
| **DLSS** | With NGX fix | Requires DXMT 0.80 fix |

#### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` |

### 4. Module Swap Architecture

#### Deployment Process

```bash

# Step 1: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 2: Create the bottle

./scripts/create-bottle.sh

# Step 3: Install the game

# (via CrossOver GUI or wine --bottle "Arknights Endfield" --wait-children <GRYPHLINK.exe>)

```bash

#### Verification

```bash

# Check that patched modules are loaded

WINEDEBUG=+loaddll,+module ./scripts/launch-endfield.sh

# Expected output includes:

# - x86_64-unix/ntdll.so (with Rosetta fixes)

# - x86_64-windows/kernel32.dll (with int3 spoof)

# - x86_64-windows/ntoskrnl.exe (with em-backports)

```bash

## Advanced Architecture Features

### 1. Code Signing and Security

#### Re-sealing Process

```bash

# After swapping modules, re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Bundle Identifier Separation

```bash

# Change to isolate patched environment

CFBundleIdentifier -> com.codeweavers.CrossOvEF
```bash

### 2. Graphics Backend Integration

#### Backend Selection in CrossOver

```ini

# bottle configuration

"CX_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
"DXMT_ENABLE_NVEXT" = "1"
```bash

#### GPTK4 Integration

```bash

# Mount Apple's GPTK DMG and apply to patched CrossOver

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh
```yaml

### 3. Modding Support (EFMI Integration)

#### Mod Chain Configuration

```ini
[System]
proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll
load_library_redirect = 0
```html

#### Backend-Specific Targets

| Backend | Chain Target |
|---|---|
| `d3dmetal` | `Z:\Applications\<App>.app\Contents\SharedSupport\CrossOver\lib64\apple_gptk\wine\x86_64-windows\d3d11.dll` |
| `dxmt` | `Z:\Applications\<App>.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll` |
| `dxvk` | `Z:\Applications\<App>.app\Contents\SharedSupport\CrossOver\lib\dxvk\x86_64-windows\d3d11.dll` |

## Performance Characteristics

### 1. Resource Usage

```text
M4 Pro / macOS 27.0 / CrossOver 26.3
├── RAM Usage: ~8-12 GB (DXMT) vs ~16 GB (D3DMetal)
├── FPS: ~120 FPS on Max settings (DXMT + GPTK4)
├── CPU: ~100% of one core (Rosetta 2 translation overhead)
└── GPU: 55-65% busy (CPU-bound, not GPU-bound)
```text

### 2. Thermal Behavior

- **Expected temperatures:** ~90°C under sustained play
- **Chip design limit:** 100-105°C before hard throttling
- **Cooling requirement:** Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) - MacBook Air is OFF-LIMITS

### 3. Memory Pressure

- **Unified memory:** 5-6 GB GPU allocations compete with system RAM
- **Swap pressure:** Significant under sustained play
- **Mitigation:** Close background applications before launching

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Install CrossOver 26.3 specifically. The swapped modules must match the build's Wine 11.0 ABI.

#### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:** Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle. If manually edited files exist, use:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### Issue 3: ACE "driver error 13" persists

**Solution:** Verify swap paths and ensure you're launching the *patched* app, not stock CrossOver.

#### Issue 4: Launcher crashes on Start button

**Solution:** Use the double-clickable `Arknights Endfield.app` launcher created by the installer, which uses the direct wine path.

## Future Directions

### 1. Native Apple Silicon Support

- Current build: x86_64 under Rosetta 2
- Future: Native arm64 CrossOver (when available)
- Impact: May require re-engineering of the int3 hack

### 2. GPTK4 Integration

- Current: Optional, requires manual mounting of Apple's DMG
- Future: May become standard with CrossOver 27+

### 3. Graphics Backend Evolution

- Current: DXMT recommended, D3DMetal functional
- Future: Continued optimization of Metal translation paths

## Conclusion

The CrossOver Wine architecture for Endfield_FineWine represents a sophisticated solution to running Windows games on Apple Silicon. By combining:

1. **Novel Rosetta 2 bug fixes** for exception handling
2. **Surgical module replacement** for anti-cheat compatibility
3. **Optimized graphics translation** for performance
4. **Careful code signing and deployment** for security

This architecture achieves near-native macOS gaming performance for Arknights: Endfield while maintaining compatibility with CrossOver's ecosystem and respecting licensing constraints.

The solution demonstrates that complex Windows games can be successfully ported to macOS through careful compatibility engineering, opening the door for other AAA titles to follow.
