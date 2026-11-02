# Patch and Script Reference

## Overview

This document serves as the comprehensive reference for all patches and scripts used in the Endfield_FineWine project. It covers the technical implementation details, build processes, deployment procedures, and maintenance guidelines for making Arknights: Endfield run on Apple Silicon macOS through CrossOver Wine.

## Core Components

### 1. Patches Directory Structure

The patches are organized into two main categories:

#### Stage 1: macOS Rosetta 2 Bug Fixes

- **File**: `patches/x64/stage1-macos/`
- **Purpose**: Address Rosetta 2-specific issues that prevent VMProtect/TenProtect from working
- **Key Patches**:
  - `0001-signal_x86_64.c`: Fix multi-byte NOP (`0F 1F`) exception handling
  - `0002-privileged_mov_cr3.c`: Fix privileged instruction classification for `mov rbx, cr3`

#### Stage 2: dw-proton Anti-Cheat Port

- **File**: `patches/x64/stage2-dwproton/`
- **Purpose**: Port Linux dw-proton patches to macOS environment
- **Key Patches**:
  - `0001-ntoskrnl.exe`: 17 kernel function backports
  - `0002-kernel32.dll`: `KiUser*Dispatcher` int3 spoof
  - `0003-ntdll.so`: `NtDelayExecution` QPC timing fix
  - `0004-misc-dw/`: Additional compatibility patches

### 2. Scripts Directory Structure

#### Build and Deployment Scripts

- **`scripts/build-wine.sh`**: Main build script for custom Wine
- **`scripts/swap-into-crossover.sh`**: Deploy patches into CrossOver
- **`scripts/create-bottle.sh`**: Create and configure the game bottle
- **`scripts/apply-modules.sh`**: Apply all patches to Wine build

#### Testing and Debugging Scripts

- **`scripts/01-capture-failure.sh`**: Capture failure logs for debugging
- **`scripts/launch-endfield.sh`**: Launch script for testing
- **`scripts/notproton-register.sh`**: Register FineWine in NotProton

#### Maintenance Scripts

- **`scripts/package.sh`**: Package built artifacts
- **`scripts/update-wiki.sh`**: Update wiki documentation

## Patch Details

### 1. Rosetta 2 Bug Fixes

#### Multi-byte NOP Exception Handling

**Problem**: VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOP instructions. Under Rosetta 2, some forms of `0F 1F` erroneously raise illegal instruction faults, causing infinite SEH exception loops.

**Solution**: In `dlls/ntdll/unix/signal_x86_64.c`, when an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment RIP past the instruction.

**Code Example**:
```c
// In segv_handler function
if (faulting_opcode == 0x0F1F) {
    // Decode instruction length
    int instr_len = decode_nop_length(faulting_opcode);
    // Skip the NOP instruction
    rip += instr_len;
}
```text

#### Privileged Instruction Classification

**Problem**: ACE kernel driver reads `mov rbx, cr3` as an anti-VM probe. Under Rosetta 2, this generates an invalid opcode fault instead of a General Protection Fault, causing ACE to fail with "driver error 13".

**Solution**: In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions.

**Code Example**:
```c
// In segv_handler function
if (is_privileged_instr(faulting_opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, ...);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, ...);
}
```javascript

### 2. dw-proton Anti-Cheat Patches

#### Kernel Function Backports

**Purpose**: Implement missing NT kernel functions required by ACE driver.

**Key Functions**:
- `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex`: Mutex primitives
- `PsGetProcessSessionId`, `PsGetProcessImageFileName`: Process metadata
- `KeRegisterBugCheckCallback`: Bug check handling
- `MmGetVirtualForPhysical`: Memory management

#### Dispatcher Spoof

**Purpose**: Spoof `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to prevent ACE from detecting Wine.

**Implementation**:
```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

static BOOL needs_int3_hack(void) {
    const WCHAR *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    return (!wcsicmp(name, L"Endfield.exe") ||
            !wcsicmp(name, L"EM-Win64-Shipping.exe") ||
            GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", ...));
}

# endif

```html

#### Timing Fix

**Purpose**: Replace relative waits with high-resolution QPC spin loops to avoid ACE timing checks.

**Implementation**:
```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

## Script Reference

### Build Scripts

#### `scripts/build-wine.sh`

**Purpose**: Build custom Wine with all patches applied.

**Usage**:
```bash

# Full build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure Wine
./scripts/build-wine.sh build     # Build Wine
```yaml

**Key Features**:
- Automatic dependency installation via Homebrew
- Parallel build support (`-j` flag)
- Progress tracking and logging
- Support for both minimal and full builds

#### `scripts/swap-into-crossover.sh`

**Purpose**: Deploy patched Wine modules into CrossOver.

**Usage**:
```bash

# Basic deployment

./scripts/swap-into-crossover.sh

# With GPTK4

GPTK_DIR="/Volumes/GPTK/redist/lib/external" ./scripts/swap-into-crossover.sh

# With custom bottle

BOTTLE_NAME="Arknights Endfield" ./scripts/swap-into-crossover.sh
```text

**Key Features**:
- Creates backup of original modules
- Applies `LC_RPATH` fixes for D3DMetal compatibility
- Re-signs and verifies the patched app
- Supports GPTK4 integration

#### `scripts/create-bottle.sh`

**Purpose**: Create and configure the game bottle.

**Usage**:
```bash

# Create bottle with default settings

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for problematic bottles

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```yaml

**Configuration Options**:
- `BACKEND`: Graphics backend (`d3dmetal`, `dxmt`, `dxvk`)
- `MSYNC`: Enable/disable MSync
- `METAL_HUD`: Enable Metal Performance HUD
- `UPDATE`: Update existing bottle

### Testing and Debugging Scripts

#### `scripts/01-capture-failure.sh`

**Purpose**: Capture detailed failure logs for debugging.

**Usage**:
```bash

# Capture launcher failure

./scripts/01-capture-failure.sh --bottle "Arknights Endfield" --target "Launcher.exe"

# Capture game failure

./scripts/01-capture-failure.sh --bottle "Arknights Endfield" --target "Endfield.exe"
```text

**Features**:
- Automatic log rotation
- Multiple capture modes
- Integration with CrossOver's debug system

#### `scripts/launch-endfield.sh`

**Purpose**: Launch Endfield with debugging support.

**Usage**:
```bash

# Basic launch

./scripts/launch-endfield.sh

# With debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# With specific graphics args

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```text

## Technical Architecture

### Module Swap Architecture

The project uses a surgical module swap approach, replacing only three core Wine modules:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation Pipeline

#### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | TAAU or AMD FSR3 (DLSS requires NGX fix) |

#### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen |

## Integration with NotProton

### `scripts/notproton-register.sh`

**Purpose**: Register FineWine in NotProton for Steam Play.

**Usage**:
```bash

# Register with default settings

./scripts/notproton-register.sh

# Custom registration

./scripts/notproton-register.sh --app "/path/to/CrossOver_Endfield_Patch.app" --display-name "Endfield FineWine (Custom)"
```yaml

**Features**:
- Automatic verification of patched modules
- Creates Steam compatibility tool entry
- Configures optimal defaults for Endfield
- Supports custom paths and display names

## Advanced Configuration

### Bottle Configuration

#### `cxbottle.conf` Keys

The following keys are used in bottle configuration:

```ini

# Graphics backend selection

CX_GRAPHICS_BACKEND=d3dmetal
CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal

# DLSS settings

D3DM_ENABLE_METALFX=1
DXMT_ENABLE_NVEXT=1

# Sync settings

WINEMSYNC=1

# Metal HUD

METAL_HUD=1
```text

### Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `CX_GRAPHICS_BACKEND` | Graphics backend | `d3dmetal` |
| `WINEMSYNC` | Enable MSync | `1` |
| `ROSETTA_ADVERTISE_AVX` | Advertise AVX support | `1` |
| `GPTK_DIR` | GPTK4 installation directory | Not set |

## Troubleshooting

### Common Issues and Solutions

#### Issue: "CrossOver.app is version X, expected 26.3"

**Solution**: Ensure you have CrossOver 26.3 installed. The swap requires a matching Wine ABI.

#### Issue: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**: Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle with proper signature.

#### Issue: ACE "driver error 13" comes back

**Solution**: Verify the patched `ntdll.so`/`ntoskrnl.exe` are loading. Ensure you're launching the patched app, not the stock CrossOver.

#### Issue: Launcher crashes immediately

**Solution**: Use the direct `wine --cx-app` path instead of the GUI launcher. The Chromium renderer crashes on the GUI path.

#### Issue: White/blank screen after game update

**Solution**: Run the game in DirectX 11 mode using `-force-d3d11` or select "Launch with DirectX 11" in the launcher.

## Maintenance and Updates

### Updating Patches

```bash

# Update dw-proton patches

git submodule update --remote dawn-winery/wine-dwproton

# Update stage1 macOS patches

git submodule update --remote stage1-macos

# Rebuild after updates

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
```bash

### Reverting Changes

```bash

# Revert to stock CrossOver

./scripts/swap-into-crossover.sh --revert

# Revert bottle changes

UPDATE=1 ./scripts/create-bottle.sh --revert
```text

## License and Credits

### Patch Licensing

- **Original project tooling, scripts, documentation**: GNU GPL-3.0-or-later
- **Patches (`patches/`)**: LGPL-2.1-or-later (Wine's license)
- **dw-proton patches**: Retain upstream authors' rights

### Credits

- **dw-proton / Dawn Winery**: Linux ACE/Endfield patches
- **CodeWeavers CrossOver**: Foundation
- **Apple Game Porting Toolkit**: D3DMetal
- **Khronos Group MoltenVK**: Vulkan-on-Metal layer
- **WineHQ Bug 45083**: Prior art that framed the Rosetta VMProtect problem

## Contributing

### Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (with Bug 45083 as reference).

### Improving the Build

- PRs to improve build/deploy scripts
- Packaging improvements (e.g., a CXPatcher-style overlay)
- Testing on more chips/macOS versions

## References

- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) - ACE Anti-Cheat and Endfield Analysis
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - dw-proton ACE Patches Inventory
- [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) - CrossOver Wine Architecture on macOS
- [04-building-crossover-wine.md](04-building-crossover-wine.md) - Building CrossOver Wine from Source
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) - Swapping Modules into CrossOver
- [06-graphics-and-gptk.md](06-graphics-and-gptk.md) - Graphics and GPTK Overview
- [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) - Rosetta 2 and Windows Spoofing
- [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) - Risks, Unknowns, and Open Questions
- [09-implementation-roadmap.md](09-implementation-roadmap.md) - Implementation Roadmap
- [10-milestone-1-results.md](10-milestone-1-results.md) - Milestone 1 Results
- [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) - Linux vs macOS Comparison
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Stage 1 Protector Fault Investigation
- [13-working-solution.md](13-working-solution.md) - The Working Solution
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) - Performance Measurements on 16 GB Macs
- [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) - Launcher QtWebEngine Crash
- [16-launcher-black-margin.md](16-launcher-black-margin.md) - The ARM Logo Freeze
- [17-arm-logo-freeze.md](17-arm-logo-freeze.md) - The ARM Logo Freeze: a junk pc killed the main thread
- [14-ace-core-regression.md](14-ace-core-regression.md) - The ACE-CORE regression (Oct 2026)
- [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) - Executive Summary
- [project-information/README.md](project-information/README.md) - Project Information Index

## Conclusion

The Endfield_FineWine project successfully enables Arknights: Endfield to run on Apple Silicon macOS through a combination of:

1. **Rosetta 2 bug fixes** for VMProtect/TenProtect compatibility
2. **dw-proton anti-cheat patches** for ACE driver support
3. **Surgical module swaps** into CrossOver
4. **
