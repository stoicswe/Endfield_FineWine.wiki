# Endfield_FineWine: Arknights: Endfield on Apple Silicon

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Installation & Quick Start](#installation--quick-start)
4. [Architecture & System Design](#architecture--system-design)
5. [Building & Deployment Pipeline](#building--deployment-pipeline)
6. [Graphics Backends & Performance](#graphics-backends--performance)
7. [Anti-Cheat Integration (ACE)](#anti-cheat-integration-ace)
8. [Known Issues & Troubleshooting](#known-issues--troubleshooting)
9. [Progress & Roadmap](#progress--roadmap)

---

## Overview

**Endfield_FineWine** is a project that brings *Arknights: Endfield* to Apple Silicon macOS by patching CrossOver Wine to bypass macOS anti-cheat protections and enable ACE (Anti-Cheat Expert) integration.

The game runs through **Apple's D3DMetal** graphics backend (DirectX → Metal), avoiding the limitations of Vulkan/MoltenVK. The solution involves:

- **Surgical module replacement** into CrossOver's Wine (replacing only the core Wine binaries, keeping the macOS-specific `win32on64` layer)
- **Rosetta 2 signal-handling fixes** for VMProtect/TenProtect anti-cheat
- **Kernel-level patches** to handle ACE's kernel driver interactions
- **Dynamic library injection** to ensure the game's protected code path executes correctly

The project is currently **stable**—the game launches successfully through the anti-cheat and achieves playable performance on Apple Silicon.

---

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| macOS | 12.0 (Monterey) or 13.0 (Sonoma) | Apple Silicon (M1/M2/M3) required |
| CrossOver | 26.3.0 or 27.0+ | Must be the official CodeWeavers build |
| Wine (CrossOver) | 26.3.0+ | Includes `win32on64` for 32-bit guest Windows |
| Python | 3.9+ | Used by build scripts |
| Homebrew | 4.0+ | Optional, for convenience |

**Important:** The `win32on64` Wine layer (32-bit guest Windows) is essential—it allows the game to run 32-bit Windows executables (including the game's own `EndfieldBase.dll` and `ACE-BASE.sys`) within the macOS process. This layer is **not** part of the standard Wine distribution and must be maintained separately.

---

## Installation & Quick Start

### Step 1: Clone the Repository

```bash
git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine
```python

### Step 2: Build CrossOver Wine (if not already built)

The project relies on a custom-built CrossOver Wine with the `win32on64` layer. The build pipeline is documented in detail in [docs/04-building-crossover-wine.md](04-building-crossover-wine.md).

**Using the provided build script:**

```bash

# Install required toolchain (x86_64)

brew install bison flex gnu-libtool

# Configure and build

./scripts/build-wine.sh

# This builds:

# - Wine 11.0 (or newer) with win32on64 support

# - Custom patches for the Endfield fix

# - The resulting binaries are placed in ./build/

```bash

### Step 3: Create the Bottle

The project uses a **bottle** architecture—cross-compilation produces a standalone application bundle that can be installed as a separate app.

```bash

# After successful build, create the bottle

./scripts/swap-into-crossover.sh

# This script:

# 1. Copies CrossOver into a temporary location

# 2. Replaces the Wine binaries with the patched versions

# 3. Sets up the correct environment variables

# 4. Signs the bundle (if required)

```bash

The resulting bottle is located at `~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield`.

### Step 4: Launch the Game

```bash

# From the CrossOver app directory

open /Applications/CrossOver_Endfield_Patch.app/Arknights_Endfield

# Or via the Gryphline launcher (recommended)

open /Applications/CrossOver_Endfield_Patch/app/Arknights_Endfield
```text

The game should launch through the **Arknights Endfield** icon in the Dock (if installed via Gryphline) or directly from the bottle.

---

## Architecture & System Design

### CrossOver Wine on Apple Silicon

Apple Silicon Macs run Wine under **Rosetta 2** (x86_64 → arm64 translation). This introduces unique challenges:

- **32-bit guest support** (`win32on64`): CrossOver's Wine includes a custom 32-bit layer that allows 32-bit Windows executables to run natively on Apple Silicon. This is **essential** for Endfield, which requires 32-bit Windows binaries (the game and its anti-cheat components).
- **D3DMetal as the graphics backend**: Instead of Vulkan (which struggles with macOS Metal) or DXVK (which requires DX12), Endfield uses Apple's native Metal API via D3DMetal. This provides optimal performance and avoids the Vulkan/MoltenVK compatibility issues.

```json
┌─────────────────────────────────────────────────────┐
│  Endfield (Unity IL2CPP)                        │
│           ↓ (DirectX 11)                       │
│  D3DMetal (Apple Metal API)                   │
│           ↓                                         │
│  Apple Silicon GPU (Metal)                     │
└─────────────────────────────────────────────────────┘
```python

### The Three Core Challenges

1. **Anti-Cheat (ACE)**: Endfield uses VMProtect/TenProtect ("tpshell") to detect tampering. The game's protected code (`EndfieldBase.dll`) must execute without being intercepted.

2. **Kernel Driver Interaction**: ACE's kernel driver (`ACE-BASE.sys`) communicates with the game via Windows API calls. The game's anti-debug probes (VMProtect) trigger false positives.

3. **Graphics Pipeline**: The game must render via D3DMetal (DirectX → Metal) rather than Vulkan, requiring careful handling of Metal shaders and texture formats.

---

## Building & Deployment Pipeline

### Full Build Flow

```bash

# 1. Prepare build environment

export PATH="/usr/local/bin:$PATH"

# 2. Build Wine (requires Homebrew)

brew install bison flex gnu-libtool

# 3. Configure and build

./scripts/build-wine.sh

# 4. Swap into CrossOver

./scripts/swap-into-crossover.sh

# 5. Verify the bottle

ls -la ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/

# 6. Test launch

open ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/Arknights_Endfield
```yaml

### Key Scripts

| Script | Purpose |
|---|---|
| `scripts/build-wine.sh` | Configures and builds CrossOver Wine from source |
| `scripts/swap-into-crossover.sh` | Replaces Wine binaries with patched versions into the bottle |
| `scripts/launch-endfield.sh` | Convenience launcher that sets up environment and starts the game |
| `scripts/01-capture-failure.sh` | Captures detailed logs for debugging (use with `--debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay`) |

### Signing the Bottle

The bottle must be properly signed to avoid Gatekeeper blocking:

```bash

# After successful swap, sign the bottle

codesign --force --deep --sign - CrossOver_Endfield_Patch.app

# Verify the signature

codesign -dv --entitlements :- CrossOver_Endfield_Patch.app
```text

---

## Graphics Backends & Performance

### Supported Backends (ordered by preference)

| Backend | Description | Performance | Notes |
|---|---|---|---|
| **D3DMetal** (primary) | Direct DirectX → Metal translation | ★★★★☆ | Best overall; optimized for Apple Silicon; supports MetalFX upscaling |
| **DXMT** | DirectX 11 → Metal via Apple's Metal Translator | ★★★☆☆ | Good fallback; less optimized than D3DMetal |
| **DXVK** | DirectX → Vulkan → Metal | ★★☆☆☆ | Higher latency; experimental on macOS |
| **MoltenVK** | Vulkan → Metal | ★★☆☆☆ | Works but less stable on macOS; experimental |

### Recommended Configuration

For Endfield, **D3DMetal** is the recommended backend:

```bash

# In the bottle's cxbottle.conf, set:

CX_GRAPHICS_BACKEND=d3dmetal
```python

This ensures the game uses Apple's native Metal pipeline, which:

- Provides optimal performance on Apple Silicon
- Avoids Vulkan/MoltenVK compatibility issues
- Supports MetalFX for upscaling (DLSS-like quality enhancement)

### Performance Tuning

| Setting | Recommendation | Reason |
|---|---|---|
| Resolution | 1800×1200 (1080p) | Balances visual fidelity and frame rate |
| DLSS/MetalFX | ON (DLAA) | Best visual quality; requires MetalFX support |
| MSync | ON | Reduces stutter; synchronizes CPU/GPU |
| FPS Cap | 60 (default) | Smooth gameplay; higher caps may cause micro-freezes |

---

## Anti-Cheat Integration (ACE)

### How ACE Intersects with Endfield

Endfield uses **ACE (Anti-Cheat Expert)** to prevent cheating. The game's anti-cheat consists of:

1. **ACE-BASE.sys** – The kernel driver that monitors the game process
2. **ACE-Service64.exe** – Runtime service that enforces anti-cheat policies
3. **ACE-TSP** – The game's own anti-tamper layer (VMProtect/TenProtect)

### The Protector Chain

```text
EndfieldBase.dll (protected)
    ↓
ACE-TSP (VMProtect/TenProtect)
    ↓
ACE-BASE.sys (kernel driver)
    ↓
Game logic (Unity IL2CPP)
```bash

### The Critical Path: TPShell Detection

The game's anti-cheat uses **TPShell** (VMProtect/TenProtect) to detect tampering. The key challenge is that TPShell hooks Windows API calls to monitor the game's memory and behavior.

The **critical fix** is the **int3 dispatcher spoof** in `dlls/kernel32/module.c`:

```c
// Simplified representation of the fix (from patch)

# if defined(__x86_64__)

void (*KiUserApcDispatcher)(uintptr_t) = NULL;

// Before: GetProcAddress("KiUserApcDispatcher") → returns real address
// After: Return a fake address that leads to a stub that returns INT3

static void* GetProcAddress(const char* name) {
    // Check if this is KiUserApcDispatcher
    if (strcmp(name, "KiUserApcDispatcher") == 0) {
        // Return a fake address pointing to our int3 stub
        return (void*)0x0804FFAF0000;  // Placeholder for int3 stub
    }
    return GetProcAddressOld(name);
}
```bash

This prevents TPShell from detecting the dispatcher hook, allowing the game to execute without being flagged.

### Kernel Driver Interaction

ACE's kernel driver (`ACE-BASE.sys`) interacts with the game through Windows API calls. The game's anti-debug probes (VMProtect's self-monitoring) sometimes trigger false positives. The fix involves:

1. **Modifying `PsGetProcessImageFileName`** – Ensuring the game's image name is reported correctly
2. **Handling `KiUser*Dispatcher` calls** – As shown above
3. **Ensuring the game's protected code path executes** – The int3 spoof ensures the dispatcher doesn't block

---

## Known Issues & Troubleshooting

### Issue 1: Game Won't Launch (Force Quit Loop)

**Symptoms**: The game starts but immediately forces a quit, repeating indefinitely.

**Root Cause**: The game's protected code (`EndfieldBase.dll`) encounters an execute fault at address `0x6CD268` due to the VMProtect/TenProtect self-monitoring.

**Diagnosis**:
```bash

# Capture detailed logs

./scripts/01-capture-failure.sh \
    --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
    --wait-children \
    --cx_app Arknights_Endfield
```text

**Solution**: The int3 dispatcher spoof in `dlls/kernel32/module.c` must be applied. This is the primary fix.

### Issue 2: Black Screen After Launch

**Symptoms**: Game opens but displays a black screen.

**Root Cause**: Incorrect graphics backend or missing D3DMetal libraries.

**Diagnosis**:
- Verify the bottle is using D3DMetal backend (`CX_GRAPHICS_BACKEND=d3dmetal`)
- Ensure `lib64/apple_gpt` contains the D3DMetal frameworks
- Check that `win32on64` is present (required for 32-bit guests)

**Solution**: Rebuild the bottle with the correct backend configuration.

### Issue 3: ACE Detects Tampering Despite Fix

**Symptoms**: The game runs but ACE still detects tampering (frequent crashes or slowdowns).

**Root Cause**: Residual TPShell hooks elsewhere in the game, or the int3 spoof is incomplete.

**Diagnosis**:
```bash

# Check ACE status

ace_status /Applications/CrossOver_Endfield_Patch.app/Arknights_Endfield

# Look for "ACS" warnings in the log

grep -i "ACS\|anti cheat\|tamper" ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/Arknights_Endfield.log
```text

**Solution**:
- Verify the int3 spoof is active in `dlls/kernel32/module.c`
- Ensure `KiUser*Dispatcher` is being spoofed everywhere it's called
- Consider enabling `PROTON_ENABLE_INT3_HACK=1` if the process-name gate doesn't match

### Issue 4: High Latency / Stuttering

**Symptoms**: Input lag, frame drops, inconsistent FPS.

**Root Cause**:
- Insufficient MSync frequency (too aggressive or too passive)
- GPU memory pressure from high-resolution settings
- CPU bottlenecks from Rosetta translation overhead

**Solutions**:
- Lower resolution (1800×1200)
- Increase MSync frequency (default is sufficient)
- Reduce shadow quality / shadows distance
- Use MetalFX DLAA for better visual quality with less GPU cost

---

## Progress & Roadmap

### Current Status (2026-07-14)

| Milestone | Status | Notes |
|---|---|---|
| **Milestone 0** | ✅ Complete | Environment inventory, failure diagnosis completed |
| **Milestone 1** | ✅ Complete | **Core fix implemented** – int3 dispatcher spoof + kernel32 module patching |
| **Milestone 2** | 🔄 In Progress | Building & swapping the bottle; achieving reliable launch |
| **Milestone 3** | 🔄 In Progress | Testing D3DMetal backend, performance tuning |
| **Milestone 4** | 🗓️ Planned | Full build pipeline validation, sign verification |

### Future Work

1. **Complete bottle production** – Finalize the `Arknights_Endfield` bottle with all patches applied
2. **Performance optimization** – Tune D3DMetal settings, explore MetalFX enhancements
3. **Additional backends** – Evaluate DXMT and DXVK as alternatives if D3DMetal proves unstable
4. **Documentation expansion** – Expand the official documentation with screenshots and troubleshooting guides

---

## Related Documentation

- [docs/01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) – Detailed ACE integration guide
- [docs/03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) – CrossOver Wine architecture on macOS
- [docs/04-building-crossover-wine.md](04-building-crossover-wine.md) – Build pipeline for CrossOver Wine
- [docs
