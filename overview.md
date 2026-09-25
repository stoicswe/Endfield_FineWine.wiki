# Endfield_FineWine Documentation

## Overview

**Endfield_FineWine** is a compatibility project that enables *Arknights: Endfield* to run on Apple Silicon macOS (M1/M2/M3) via CrossOver Wine. The project bridges the gap between the game's protected runtime (VMProtect/TenProtect "tpshell") and the operating system, enabling the game to launch and run.

The core challenge is that *Endfield* uses a VMProtect/TenProtect anti-cheat system that performs aggressive exception handling on protected code. When the game attempts to execute certain instructions (specifically multi-byte NOP sequences like `0x6F 1F` NOPs), Rosetta 2 incorrectly raises an illegal instruction fault, which triggers a recursive exception handler that enters an infinite loop—resulting in a stack overflow and game termination.

## Architecture

### CrossOver Wine on macOS

CrossOver (CodeWeavers) provides a macOS-native Wine implementation that runs 32-bit and 64-bit Windows code on Apple Silicon via Rosetta 2. The architecture consists of:

```text
┌─────────────────────────────────────────────────────┐
│  macOS (ARM64)                                      │
│  ┌───────────────────────────────────────────────┐  │
│  │  CrossOver Wine (x86_64 build)              │  │
│  │  • Rosetta 2 translation layer             │  │
│  │  • 32-bit guest code (win32on64)            │  │
│  │  • 64-bit guest code (wine64)              │  │
│  └───────────────────────────────────────────────┘  │
│                                    │                │
│                                    ▼                │
│  ┌───────────────────────────────────────────────┐  │
│  │  Apple Silicon (ARM64)                     │  │
│  │  • Rosetta 2 translates x86_64 → ARM64    │  │
│  │  • Metal framework (D3DMetal)              │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```text

Key components:

- **CrossOver** – Commercial Wine distribution (LGPL-2.1 for Wine portion)
- **Rosetta 2** – Translates x86_64 instructions to ARM64 at runtime
- **D3DMetal** – Apple's DirectX-to-Metal translation layer (D3DMetal 3.0)
- **GPTK4** – Optional GPA (Game Porting Kit) for enhanced performance

### The Core Problem: EndfieldBase.dll Exception Loop

The game's protected runtime (`EndfieldBase.dll`) contains VMProtect/TenProtect code that performs deep exception handling. When the game encounters certain instructions (particularly multi-byte NOP sequences like `0x6F 1F` followed by arbitrary bytes), Rosetta 2 raises an illegal instruction fault. Instead of gracefully recovering, the game's own exception handler enters a recursive loop:

1. `EndfieldBase.dll` executes a multi-byte NOP
2. Rosetta raises `EXCEPTION_ACCESS_VIOLATION` (execute-fault)
3. The game's exception handler (`EndfieldBase.dll+0x6CD268`) catches it
4. The handler re-raises the fault (or triggers another fault)
5. This repeats indefinitely → stack overflow → game terminates

This occurs **before** ACE (Anti-Cheat Expert) even loads, meaning the fix must address the VMProtect layer first.

## Two-Stage Solution Strategy

The project follows a two-stage approach because the blocker is split between macOS-specific and Linux-specific issues:

### Stage 1: Fix the VMProtect/TenProtect exception loop (critical path)

This is the **primary blocker** and must be addressed first. The solution involves:

1. **Int3 dispatcher spoof** – The `EndfieldBase.dll` contains VMProtect's `KiUser*Dispatcher` functions that hook into VMProtect's anti-debugging. The game's dispatcher tries to call these functions, but they're not present in the game's protected code. The fix is to spoof the dispatcher to return an `int3` (interrupt) stub instead of the real function pointer.

2. **Em-backports for ntoskrnl** – The game's ACE driver (`ACE-BASE.sys`) needs access to Windows kernel APIs that are missing in the standard ntoskrnl. The dw-proton project's commit `b816be489` provides 17 backported functions (including `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.).

3. **NTOSCREEN timing adjustments** – The `NtDelayExecution` QPC (quantum clock) implementation must be updated to handle macOS-specific timing constraints.

### Stage 2: Port the dw-proton patch set

Once Stage 1 is resolved, the project can port the full dw-proton patch set (17 functions) to CrossOver's Wine tree. This ensures compatibility with the broader anti-cheat protections and timing expectations.

## Implementation Roadmap

### Milestone 0: Environment Inventory

Before any modifications, establish a baseline:

```bash

# CrossOver version and Wine tree

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Identify the affected binaries

find /Applications/CrossOver.app -type f -name "*.so" -exec file {} \;

# Check the Int3 dispatcher location

ls -la /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64/
```text

### Milestone 1: Capture the Real Failure Signature

The critical diagnostic is identifying the exact fault location. The current understanding is:

- **Failure point:** `EndfieldBase.dll` at address `0x6FFFEAD...` (approximate)
- **Fault type:** `EXCEPTION_ACCESS_VIOLATION` (execute-fault) at `0x6CD268`
- **Root cause:** Multi-byte NOP sequence (`0x6F 1F XXXX`) triggers illegal instruction → recursive exception handler → stack overflow

Verify this by running the game with debug logging:

```bash

# Launch with extended debugging

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle Arknights_Endfield \
    --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
    "C:/Program Files/GRYPHLINK/Launcher.exe"

# Monitor logs

tail -f ~/endfield-launch.log | grep -E "(0x6CD268|EXCEPTION|stack overflow)"
```text

### Milestone 2: Build a Custom CrossOver Wine Tree

The build process must produce a Wine instance that:

1. Compiles CrossOver's Wine from source (not the pre-built version)
2. Applies the patched `ntoskrnl` backports
3. Preserves the `win32on64` 32-bit support (required for some Windows binaries)
4. Includes the GPTK4 graphics backend if desired

```bash

# Step 1: Clone CrossOver source (macOS-specific fork)

git clone https://github.com/Gcenx/wine-on-mac.git
cd wine-on-mac

# Step 2: Configure for CrossOver 26.3.0 (or current version)

./configure --prefix=/Applications/CrossOver_26.3 \
    --enable-win32on64 \
    --enable-dll-loading \
    --disable-multilib

# Step 3: Build the Wine tree

make -j$(nproc)

# Step 4: Apply the patched ntoskrnl (from dw-proton commit b816be489)

# This typically involves applying patches to the ntoskrnl.so file

# Step 5: Package as a bottle

cp -r build/wine64 /Applications/CrossOver_26.3.0/
```bash

### Milestone 3: Swap and Sign

After building the patched Wine tree, swap it into the CrossOver application and sign it:

```bash

# Swap the bottle

cp -r /Applications/CrossOver_26.3.0/Arknights_Endfield \
   /Applications/CrossOver_26.3.0/Arknights_Endfield

# Re-sign the bottle (required for macOS Gatekeeper)

codesign --force --deep --sign - Arknights_Endfield.app

# Remove quarantine to allow execution

xattr -drs com.apple.quarantine Arknights_Endfield.app
```bash

### Milestone 4: Test and Iterate

Launch the game and monitor behavior:

```bash

# Basic launch

/Applications/CrossOver_26.3.0/Arknights_Endfield --bottle Arknights_Endfield

# Check for the crash

tail -f ~/endfield-launch.log | grep -E "0x6CD268|stack overflow"

# If it starts but crashes later (ACE-related):

# - Check ACE logs for "driver error 13"

# - Verify the game reaches the login screen

```sql

## Graphics Backend Selection

Once the VMProtect layer is fixed, choose the appropriate graphics backend:

| Backend | Description | Best For |
|---------|-------------|----------|
| **D3DMetal** | Direct DX11 → Metal translation (D3DMetal 3.0) | Most cases; optimal performance on Apple Silicon |
| **DXMT** | DirectDX11 → Metal translation (D3DMetal 4.0) | When D3DMetal 3.0 is insufficient |
| **Vulkan/MoltenVK** | Vulkan → Metal translation (MoltenVK 1.4.2+) | Experimental; higher compatibility with some games |

The recommended path is **D3DMetal** because:
- It's the official Apple recommendation for macOS
- It provides the smoothest performance on Apple Silicon
- It integrates natively with the GPA (Game Porting Authority) framework

## Troubleshooting

### Issue: Game still crashes at launch

**Possible causes:**

1. **Missing ntoskrnl exports** – The game needs `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.  
   **Fix:** Apply the dw-proton em-backports patch set (commit `b816be489`).

2. **Int3 dispatcher not spoofed** – The VMProtect dispatcher lookup fails.  
   **Fix:** Ensure the `misc/0009+0010` patch is applied to the `kernel32.dll` in the Wine tree.

3. **Rosetta translation of protected code** – The NOP sequence `0x6F 1F` is not being translated correctly.  
   **Fix:** This is the Stage 1 issue. The fix is to ensure the `win32on64` tree is built with the correct x86_64 compatibility layer.

4. **GPTK4 not loaded** – If using GPTK4, ensure the `apple_gptk` framework is present.  
   **Fix:** Copy the GPTK4 framework from the GPTK4 distribution into the bottle.

### Issue: High CPU usage / stuttering

**Symptoms:** Game runs at ~60 FPS but with noticeable input lag or micro-stutters.

**Causes:**
- **Rosetta overhead** – Heavy x86_64 → ARM64 translation on frequently-called functions
- **Graphics pipeline bottleneck** – D3DMetal may not be utilizing the GPU efficiently

**Solutions:**
1. Reduce the number of simultaneous processes (close other apps)
2. Lower the resolution (set `DisplayScale` to 0.85 or less)
3. Switch to DXMT backend if D3DMetal struggles
4. Enable MSync (synchronous sync) for deterministic frame timing

### Issue: ACE still forces quit after launch

**Symptoms:** Game starts but crashes within seconds of launch.

**Diagnosis:**
- Check the ACE log for "driver error" messages
- Verify the game is reaching the login screen (not crashing immediately)
- If crashing immediately, the VMProtect layer hasn't been fixed (Stage 1 unresolved)

## Configuration Guide

### CrossOver Binary Path

The CrossOver application is located at `/Applications/CrossOver_<version>/Arknights_Endfield`. The following paths are critical:

| Path | Purpose |
|------|---------|
| `/Applications/CrossOver_<version>/Arknights_Endfield` | The patched bottle |
| `/Applications/CrossOver_<version>/Arknights_Endfield/bin/wine` | The Wine loader (64-bit) |
| `/Applications/CrossOver_<version>/Arknights_Endfield/bin/wine64` | The 32-bit Wine loader (win32on64) |
| `/Applications/CrossOver_<version>/Arknights_Endfield/bin/wine64-preloader` | Preloader for 32-bit guests |

### Environment Variables

When launching the game, you may need to set environment variables:

```bash

# Force the game to use D3DMetal (default, but explicit)

export D3D_METAL_ENABLED=1

# Adjust graphics backend (optional)

export D3D_METAL_VERSION=3.0
export D3D_METAL_VERSION=4.0  # For D3DMetal 4.0

# Logging (optional)

export CX_LOG="Arknights_Endfield.log"
```bash

### Building the Patched Wine Tree

Here is a complete build script template:

```bash

# !/bin/bash

set -euo pipefail

# Configuration

CROSSOVER_VERSION="26.3.0"
WORKDIR="/tmp/crossover-build-$$"
INSTALL_PREFIX="/Applications/CrossOver_${CROSSOVER_VERSION}"

# Clean previous build

rm -rf "$WORKDIR"
mkdir -p "$WORKDIR"

# Clone CrossOver source (macOS-specific)

git clone https://github.com/Gcenx/wine-on-mac.git wine-on-mac
cd wine-on-mac

# Configure for CrossOver 26.3.0

./configure --prefix="$INSTALL_PREFIX" \
    --enable-win32on64 \
    --enable-dll-loading \
    --disable-multilib \
    --with-gptk4=true

# Build

make -j$(nproc)

# Apply dw-proton ntoskrnl backports (commit b816be489)

# This typically involves patching ntoskrnl.so in the build tree

# Install to CrossOver location

make install PREFIX="$INSTALL_PREFIX"

# Verify the bottle is present

ls -la "$INSTALL_PREFIX/Arknights_Endfield/"
```javascript

## Future Work

### Stage 1 Completion

The immediate priority is completing Stage 1 (VMProtect exception loop fix). Once the game launches reliably, proceed to:

1. **Stage 2:** Port the full dw-proton patch set (17 functions) to CrossOver
2. **Stage 3:** Integrate GPTK4/D3DMetal 4.0 for maximum performance
3. **Stage 4:** Optimize graphics settings for different hardware tiers (16GB vs 24GB RAM)

### Long-Term Goals

- **Full Linux compatibility** – Ensure the same fixes work on Linux (where the dw-proton patches were developed)
- **Alternative anti-cheat support** – If ACE evolves, adapt the VMProtect layer accordingly
- **Performance optimization** – Profile the game with Instruments to identify bottlenecks

## References

- **Endfield_FineWine** – Main project documentation
- **dw-proton commit b816be489** – The ntoskrnl em-backports that fix the ACE driver
- **WineHQ bug 59411** – Original report of the Endfield crash
- **GE-Proton issue #433** – ACE driver error reports for Endfield
- **GCTechStack 12-stage1-protector-fault.md** – Detailed analysis of the VMProtect exception loop
- **CrossOver Wine architecture** – Official documentation on the win32on64/64 architecture

## Quick Start

1. **Install CrossOver** (if not already installed)
2. **Clone the repository** and review the roadmap
3. **Build the patched Wine tree** using the build script
4. **Swap the bottle** into CrossOver
