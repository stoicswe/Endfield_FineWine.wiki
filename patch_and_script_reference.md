# Patch and Script Reference

## Overview

This document provides comprehensive reference information for the patches and scripts used in the Endfield_FineWine project. It covers the technical architecture, patch application process, build scripts, and maintenance procedures required to run Arknights: Endfield on Apple Silicon through custom-patched CrossOver Wine.

## Table of Contents

- [Patch Architecture Overview](#patch-architecture-overview)
- [Core Patches Applied](#core-patches-applied)
  - [Rosetta 2 Signal Handling Fixes](#rosetta-2-signal-handling-fixes)
  - [ACE Anti-Cheat Patches](#ace-anticheat-patches)
  - [Graphics Backend Patches](#graphics-backend-patches)
- [Build and Deployment Scripts](#build-and-deployment-scripts)
  - [Build Scripts](#build-scripts)
  - [Swap Scripts](#swap-scripts)
  - [Bottle Creation Scripts](#bottle-creation-scripts)
- [Patch Application Process](#patch-application-process)
- [Technical Details](#technical-details)
  - [Patch Structure](#patch-structure)
  - [Module Replacement Strategy](#module-replacement-strategy)
  - [Code Signing and Verification](#code-signing-and-verification)
- [Maintenance and Updates](#maintenance-and-updates)
  - [Updating Patches](#updating-patches)
  - [Rebuilding Wine](#rebuilding-wine)
  - [Verifying Patch Integrity](#verifying-patch-integrity)
- [Troubleshooting](#troubleshooting)
  - [Common Patch Issues](#common-patch-issues)
  - [Verification Failures](#verification-failures)
  - [Build Problems](#build-problems)
- [Related Documentation](#related-documentation)
- [References and Credits](#references-and-credits)

## Patch Architecture Overview

The Endfield_FineWine project applies a surgical module replacement strategy to CrossOver's Wine, focusing on three core modules that are essential for running Arknights: Endfield on Apple Silicon:

```mermaid
graph LR
    A[Game] --> B[Endfield.exe]
    B --> C[EndfieldBase.dll]
    C --> D[VMProtect/TenProtect]
    D --> E[Rosetta 2 Fixes]
    E --> F[ACE Anti-Cheat]
    F --> G[Graphics Backend]
    G --> H[Metal/DXMT/DXVK]
    
    E --> I[ntdll.so]
    F --> J[kernel32.dll]
    F --> K[ntoskrnl.exe]
    I --> L[Rosetta 2 Signal Handling]
    J --> M[KiUser*Dispatcher Spoof]
    K --> N[ACE Kernel Backports]
```html

The patches are organized into three main categories:

1. **Rosetta 2 Signal Handling Fixes** - Address macOS-specific signal handling issues
2. **ACE Anti-Cheat Patches** - Enable the anti-cheat system to run on macOS
3. **Graphics Backend Patches** - Ensure proper graphics rendering through Apple's Metal framework

## Core Patches Applied

### Rosetta 2 Signal Handling Fixes

**Location:** `dlls/ntdll/unix/signal_x86_64.c`

**Patches:** `patches/stage1-macos/0001-rosetta-signal-fixes.patch`

**Purpose:** Fix two critical Rosetta 2 bugs that prevent the game from launching:

1. **Multi-byte NOP Faults (`0F 1F`)**
  - VMProtect emits hundreds of thousands of `0F 1F` NOP instructions
  - Rosetta 2 incorrectly raises illegal instruction faults on these valid no-ops
  - Fix: Decode and skip the NOP instructions in the signal handler

2. **Privileged Instruction Misclassification**
  - ACE driver reads `mov rbx, cr3` as an anti-VM probe
  - Under Rosetta 2, this generates an invalid opcode fault instead of a General Protection Fault
  - Fix: Inspect the faulting opcode and deliver `EXCEPTION_PRIV_INSTRUCTION` when appropriate

**Code Example:**
```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(faulting_opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
}
```text

### ACE Anti-Cheat Patches

**Location:** Multiple files in `patches/stage2-dwproton/`

**Purpose:** Port the dw-proton ACE patches from Linux to macOS, enabling the anti-cheat system to run:

#### Kernel32.dll Patches

**File:** `dlls/kernel32/module.c`
**Patch:** `patches/stage2-dwproton/misc/0009-0010-int3-spoof.patch`

**Purpose:** Spoof `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to prevent ACE from detecting Wine:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
    if ((p = wcsrchr(name, '/')) || (p = wcsrchr(name, '\\'))) name = p + 1;
    return (!wcsicmp(name, L"Endfield.exe") ||
            (!wcsicmp(name, L"EM-Win64-Shipping.exe")) ||
            GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)));
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

# endif

```javascript

#### ntoskrnl.exe Patches

**File:** `dlls/ntoskrnl.exe/` (multiple files)
**Patch:** `patches/stage2-dwproton/ace-core/0001-0017-em-backports.patch`

**Purpose:** Implement 17 kernel functions that ACE expects to exist:

```c
// Example: PsGetProcessImageFileName implementation
NTSTATUS PsGetProcessImageFileName(PEPROCESS Process, PUNICODE_STRING ImageFileName) {
    NTSTATUS status = STATUS_SUCCESS;
    PEPROCESS ImageProcess = NULL;
    
    if (!Process || !ImageFileName) {
        return STATUS_INVALID_PARAMETER;
    }
    
    // Get the process image file name
    status = PsLookupProcessByProcessId((HANDLE)Process->UniqueProcessId, &ImageProcess);
    if (!NT_SUCCESS(status)) {
        return status;
    }
    
    // Copy the image file name to the output buffer
    status = ObReferenceObjectByPointer(ImageProcess,
                                        STANDARD_RIGHTS_REQUIRED |
                                        PROCESS_QUERY_INFORMATION,
                                        NULL,
                                        KernelMode,
                                        NULL);
    if (!NT_SUCCESS(status)) {
        ObDereferenceObject(ImageProcess);
        return status;
    }
    
    // Implementation continues...
}
```text

#### NtDelayExecution QPC Patch

**File:** `dlls/ntdll/unix/sync.c`
**Patch:** `patches/stage2-dwproton/misc/0004-ntdelayexecution-qpc.patch`

**Purpose:** Replace relative waits with high-resolution QueryPerformanceCounter spin loops:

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
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

### Graphics Backend Patches

**Note:** Graphics patches are primarily handled through CrossOver's built-in mechanisms and the GPTK4 integration, rather than Wine-level patches.

**Key Graphics Components:**
- **D3DMetal Backend:** Apple's native DirectX-to-Metal translation
- **DXMT Backend:** CrossOver's D3D11-to-Metal translation layer
- **MoltenVK:** Vulkan-to-Metal layer for Vulkan rendering

**GPTK4 Integration:**
```bash

# Apply GPTK4 D3DMetal patches

GPTK_DIR="/Volumes/<GPTK Volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

## Build and Deployment Scripts

### Build Scripts

#### `./scripts/build-wine.sh`

**Purpose:** Build the patched Wine from source with all necessary patches applied.

**Usage:**
```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step build

./scripts/build-wine.sh deps      # Install dependencies
./scripts/build-wine.sh fetch     # Download Wine source
./scripts/build-wine.sh apply     # Apply patches
./scripts/build-wine.sh configure # Configure build
./scripts/build-wine.sh build     # Build Wine
```yaml

**Key Features:**
- Automatic dependency installation
- Patch application with verification
- Support for both minimal and full builds
- Progress tracking and logging

#### `./scripts/build-moltenvk.sh`

**Purpose:** Build and patch MoltenVK for Vulkan support.

**Usage:**
```bash
./scripts/build-moltenvk.sh
```bash

### Swap Scripts

#### `./scripts/swap-into-crossover.sh`

**Purpose:** Deploy the patched Wine modules into a copy of CrossOver and re-sign the bundle.

**Usage:**
```bash

# Basic swap

./scripts/swap-into-crossover.sh

# With GPTK4 integration

GPTK_DIR="/Volumes/<GPTK Volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# With custom options

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```html

**Key Features:**
- Creates a fresh copy of CrossOver
- Applies the three core module patches
- Re-signs the bundle with ad-hoc signature
- Verifies the patched app before deployment

#### `./scripts/apply-modules.sh`

**Purpose:** Apply the patched Wine modules to an existing CrossOver installation.

**Usage:**
```bash
./scripts/apply-modules.sh
```bash

### Bottle Creation Scripts

#### `./scripts/create-bottle.sh`

**Purpose:** Create the "Arknights Endfield" bottle with optimal settings for the game.

**Usage:**
```bash

# Create bottle with default settings

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for problematic setups

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal HUD for debugging

METAL_HUD=1 ./scripts/create-bottle.sh
```yaml

**Key Features:**
- Configures Windows 11 64-bit bottle
- Sets optimal graphics backend (D3DMetal + DLSS + MSync)
- Installs the Gryphline launcher
- Applies game-specific settings

## Patch Application Process

### Step-by-Step Application

1. **Clone the Repository**
```bash
git clone <repository-url> Endfield_FineWine
cd Endfield_FineWine
```bash

2. **Build the Patched Wine**
```bash
./scripts/build-wine.sh all
```bash

3. **Deploy into CrossOver**
```bash
./scripts/swap-into-crossover.sh
```bash

4. **Create the Bottle**
```bash
./scripts/create-bottle.sh
```bash

5. **Install the Game**
- Use the CrossOver GUI to install the Gryphline launcher
- Or use the command line:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "~/Downloads/GRYPHLINK_*.exe"
```bash

### Verification

After deployment, verify the patched app:

```bash

# Check if the patched app exists and is signed

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Test the game launch

open /Applications/CrossOver_Endfield_Patch.app
```text

## Technical Details

### Patch Structure

The patches are organized into two main categories:

1. **Stage 1 Patches** (`patches/stage1-macos/`):
  - Rosetta 2 signal handling fixes
  - macOS-specific compatibility patches

2. **Stage 2 Patches** (`patches/stage2-dwproton/`):
  - dw-proton ACE patches (ported from Linux)
  - Graphics-related patches
  - Module replacement scripts

### Module Replacement Strategy

The project uses a surgical approach, replacing only three critical modules:

| Module | Location in CrossOver | Purpose |
|--------|---------------------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | ACE kernel service stubs |

**Why only these three modules?**
- They contain the core functionality needed to bypass ACE
- All other Wine libraries remain stock CodeWeavers binaries
- Minimizes risk and maintains compatibility with CrossOver's graphics stack

### Code Signing and Verification

After swapping modules, the patched CrossOver app must be re-signed:

```bash

# Remove quarantine and re-sign

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

**Key Signing Requirements:**
- Ad-hoc signature for development builds
- Preserve existing entitlements
- Verify before first launch to avoid macOS warnings

## Maintenance and Updates

### Updating Patches

To update the patches to the latest versions:

```bash

# Fetch latest patches

git pull origin main

# Rebuild Wine with updated patches

./scripts/build-wine.sh all

# Re-deploy to CrossOver

./scripts/swap-into-crossover.sh
```bash

### Rebuilding Wine

For a clean rebuild:

```bash

# Remove old build artifacts

rm -rf build/

# Rebuild everything

./scripts/build-wine.sh all
```bash

### Verifying Patch Integrity

Check that all patches apply cleanly:

```bash

# Verify patch application

cd build/wine-src
git apply --check ../patches/stage1-macos/*.patch
git apply --check ../patches/stage2-dwproton/*.patch

# Check for any conflicts

git status --porcelain
```text

## Troubleshooting

### Common Patch Issues

#### "CrossOver.app is version X, expected 26.3"

**Problem:** The swap script requires a specific CrossOver version.

**Solution:** Ensure you have CrossOver 26.3 installed. The patched Wine modules are built specifically for this version.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature is missing or broken.

**Solution:** Re-run the swap script, which will re-seal the bundle with a new ad-hoc signature.

#### "ACE 'driver error 13' comes back"

**Problem:** The patched ntdll.so/ntoskrnl.exe modules aren't loading.

**Solution:** Verify you're launching the patched app, not the stock CrossOver. Check that all three modules were successfully swapped.

### Verification Failures

#### "codesign: no such file or directory"

**Problem:** codesign command not found.

**Solution:** Ensure Xcode Command Line Tools are installed:
```bash
xcode-select --install
```bash

#### "xattr: illegal operation" when removing quarantine

**Problem:** macOS prevents modification of the app.

**Solution:** Use the swap script instead, which handles quarantine removal properly.

### Build Problems

#### "bison version too old"

**Problem:** Homebrew's bison is older than required.

**Solution:** Install a newer version:
```bash
brew install bison

# Add to PATH if needed

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```javascript

#### "clang: error: unknown argument: -Wimplicit-function-declaration"

**Problem:** Compiler version mismatch.

**Solution:** Use the patched clang from the CrossOver toolchain or update Homebrew clang.

## Related Documentation

For more detailed information, refer to these related documents:

- **[Installation Guide](docs/installation.md)** - Complete setup instructions
- **[Graphics Performance](docs/graphics-performance.md)** - Backend selection and optimization
- **[Technical Architecture](docs/technical.md)** - Deep dive into how it works
- **[Troubleshooting](docs/troubleshooting.md)** - Common issues and solutions
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)** - Memory-constrained system optimization

## References and Credits

### Key Contributors

- **dw-proton / Dawn Winery** - Original ACE patches for Linux
- **CodeWeavers** - CrossOver and Wine foundation
- **Apple Game Porting Toolkit** - D3DMetal and Metal framework
- **Khronos Group MoltenVK** - Vulkan-to-Metal layer
- **WineHQ Bug 45083** - Rosetta VMProtect problem research

### License Information

- **Original project tooling, scripts, documentation:** GNU GPL-3.0-or-later
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license)
- **This repository's
