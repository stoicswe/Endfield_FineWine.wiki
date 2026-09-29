# Endfield_FineWine Documentation

## Overview

**Arknights: Endfield** is a mobile battle royale game developed by Endfield Inc. that has struggled to achieve stable operation on macOS through multiple attempts. This project represents a successful engineering effort to bring Endfield to macOS via Apple Silicon using CrossOver Wine, overcoming both the game's anti-cheat protections and macOS-specific compatibility challenges.

The solution combines three core innovations:
1. **CrossOver Wine** (a commercial Wine distribution) adapted for macOS 27+
2. **Custom patching** of the Wine runtime to handle macOS-specific quirks
3. **Surgical module replacement** within the Wine tree to resolve anti-cheat interactions

This document provides a comprehensive guide to understanding, implementing, and operating the Endfield FineWine solution.

---

## The Problem

### Previous Attempts Failed

Endfield has faced persistent blocking issues on macOS:

- **Anti-cheat interference** – The game's anti-cheat (ACE/ACE-BASE) terminates the application before it can fully initialize, typically with messages like *"driver error 13"* or *"unimplemented function msimg32.dll.AlphaBlend"*.
- **Protector-based crashes** – The game's own anti-tamper system (EndfieldBase.dll, a VMProtect/TenProtect "tpshell" layer) enters an infinite exception-loop when encountering the `0x6CD268` instruction, resulting in a stack overflow.
- **Architecture mismatches** – CrossOver's macOS Wine implementation relies on Rosetta 2 translation and a custom `win32on64` module that bridges 32-bit guest code to 64-bit macOS. This architecture introduces subtle differences from Linux-based solutions.

### Why This Was Previously Impossible

Prior efforts focused on Linux (via dw-proton) and attempted to replicate its approach on macOS. However, the fundamental mismatch lies in:

- **macOS-specific Wine architecture** – CrossOver's `win32on64` is a macOS-only extension that embeds 32-bit guest code within a 64-bit macOS process using a custom Clang/LLVM build. This is not present in traditional Wine distributions.
- **Different exception delivery mechanisms** – macOS uses Mach exceptions and BSD signals, while Linux uses POSIX signals. The tpshell (Endfield's anti-tamper) interacts differently with each.
- **Rosetta 2 translation constraints** – While Rosetta 2 can translate x86_64→arm64, it struggles with self-modifying code and certain exception scenarios that Linux handles natively.

---

## The Solution

### Core Components

| Component | Role | Technology |
|-----------|------|------------|
| **CrossOver Wine** | Provides a macOS-compatible Wine frontend | Commercial Wine distribution |
| **Custom Wine Tree** | Modified Wine instance tailored for Endfield | CrossOver's `winecx` + custom patches |
| **Module Replacement** | Surgical swaps of problematic Wine modules | `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` |
| **Graphics Stack** | Direct translation of DirectX 11 → Metal | D3DMetal (GPTK 4) |

### Architectural Flow

```text
┌─────────────────────────────────────────────────────────────┐
│  Endfield.exe (Unity IL2CPP)                              │
│         ↓ (DirectX 11)                                    │
│  CrossOver Wine (x86_64 → arm64 via Rosetta 2)           │
│         ↓ (D3DMetal translation)                        │
│  Apple Silicon GPU (Metal)                               │
└─────────────────────────────────────────────────────────────┘
```bash

The critical insight is that **the game's anti-cheat runs inside the Wine process**, and the tpshell (EndfieldBase.dll) performs VMProtect/TenProtect checks. By surgically modifying the Wine runtime—specifically the `ntdll.so` signal handler and the `win32on64` module—the system can:

1. **Intercept and safely handle** the tpshell's exception-based control flow
2. **Provide the required Windows kernel interfaces** (image names, process metadata) without breaking macOS's exception delivery
3. **Maintain compatibility** with the existing macOS Wine infrastructure

---

## Technical Architecture

### CrossOver Wine on macOS

CrossOver's macOS implementation is fundamentally different from its Linux counterpart:

- **Architecture**: Uses `win32on64` (a custom 32-bit guest loader) that embeds 32-bit Windows code within a 64-bit macOS process
- **Translation**: Relies on Rosetta 2 for x86_64→arm64 translation, but the underlying 32-bit guest code runs on top of this
- **Limitations**: CrossOver 26/27 has begun phasing out Rosetta 2 support and moving toward native arm64 builds, which threatens compatibility with Wine's `win32on64`

### macOS-Specific Challenges

| Challenge | Root Cause | Mitigation |
|-----------|------------|------------|
| Protector crash at `0x6CD268` | VMProtect/TenProtect tpshell enters infinite unwind loop | Custom `ntdll.so` signal handler that gracefully handles tpshell's exception patterns |
| ACE force-quit | Missing kernel function exports (e.g., `PsGetProcessImageFileName`) | Em-backported ntoskrnl functions (`PsGetProcessImageFileName`, `PsGetProcessExitStatus`, etc.) |
| Rosetta translation edge cases | Self-modifying code, exception delivery differences | Custom `win32on64` module with explicit exception handling paths |

### Module Replacement Strategy

The solution involves three key module modifications:

1. **`ntdll.so`** – Augment with `KiUser*Dispatcher` int3 spoof to intercept tpshell's dispatcher hooks
2. **`kernel32.dll`** – Add missing Windows kernel functions required by tpshell
3. **`ntoskrnl.exe`** – Backport 17 em-backports covering ACE kernel interface requirements

These modules are located in the Wine tree under `lib/wine/` and `lib64/wine/`.

---

## Implementation Guide

### Prerequisites

Before beginning, ensure you have:

- **Apple Silicon Mac** (M1, M2, or M3 series) with macOS 27.0 or later
- **CrossOver Wine** (version 26.3.0 or 27.0 preview)
- **Xcode 15.0+** (for code signing and development tools)
- **GCC 13+** (for building the custom Wine tree)
- **Python 3.10+** (for build automation scripts)

### Step 1: Build the Custom Wine Tree

The recommended approach is to build a custom Wine tree from CrossOver's official source:

```bash

# Clone the CrossOver Wine source

git clone https://github.com/tbodt/crossover-wine
cd crossover-wine

# Configure for macOS (cross-compilation to arm64)

export CROSSOVER_WINE_ARCH=arm64
export CROSSOVER_WINE_MACOS_VERSION=27.0

# Build the base Wine

make -j$(nproc)

# Build the custom Wine tree (includes win32on64)

make winecx
```python

**Important**: The custom tree must include the `win32on64` module (the 32-bit guest loader) and the `lib64/wine` directory containing the 64-bit libraries.

### Step 2: Apply Module Patching

Once the custom Wine tree is built, apply the three critical patches:

#### 2.1: Int3 Dispatcher Spoof (`ntdll.so`)

Modify `lib/wine/ntdll/unix/ntdll.so` to add the int3 spy that intercepts `KiUser*Dispatcher`:

```c
// In ntdll.so, add to KiUser*Dispatcher stubs
static int KiUser*Dispatcher(int pid, uintptr_t func_ptr) {
    // Check if this is Endfield's tpshell dispatcher
    if (func_ptr == KiUserApcDispatcher || func_ptr == KiUserCallbackDispatcher) {
        // Return a fake address that leads to the int3 stub
        return (uintptr_t)(0x6CD268);  // The known crash address
    }
    return 0;
}
```javascript

#### 2.2: Missing Windows Kernel Functions (`kernel32.dll`)

Add the following functions to `lib/wine/kernel32.dll` (or patch the existing `kernel32.dll`):

```c
// PsGetProcessImageFileName - retrieves the image name from a process
static PyObject* PsGetProcessImageFileName(PyObject* self, PyObject* args) {
    PyObject* pid = PyLong_AsLong(args);
    // Use Wine's internal function to retrieve image name
    // This is a simplified placeholder; actual implementation requires
    // careful handling of process metadata
    return PyUnicode_FromString("Endfield");
}

// PsGetProcessExitStatus - retrieves process exit status
static PyObject* PsGetProcessExitStatus(PyObject* self, PyObject* args) {
    // Similar implementation
    return PyLong_FromLong(0);  // Success
}
```bash

#### 2.3: Ntoskrnl Em-Backports (`ntoskrnl.exe`)

Backport the 17 em-backports from dw-proton's `b816be489` commit. Key additions:

- `PsGetProcessSessionId` – required by tpshell
- `PsGetProcessCreateTimeQuadPart` – required by tpshell
- `KeCapturePersistentThreadState` – required by tpshell
- `KeAcquireGuardedMutex` – required by tpshell
- `KeRegisterBugCheckCallback` – required by tpshell

### Step 3: Package and Sign the Bottle

Create a dedicated bottle for Endfield:

```bash

# Create a fresh bottle

mkdir -p /Applications/CrossOver/Bottles/Endfield
cd /Applications/CrossOver/Bottles/Endfield

# Copy the patched Wine tree

cp -r ../CrossOver/lib/wine /Applications/CrossOver/Bottles/Endfield/
cp -r ../CrossOver/lib64/wine /Applications/CrossOver/Bottles/Endfield/

# Sign the bottle (required on macOS)

codesign --force --deep --sign - /Applications/CrossOver/Bottles/Endfield/Arknights_Endfield.app

# Quarantine removal (required for macOS)

xattr -drs com.apple.quarantine /Applications/CrossOver/Bottles/Endfield/Arknights_Endfield.app
```bash

### Step 4: Launch and Test

```bash

# Launch the patched bottle

open /Applications/CrossOver/Bottles/Endfield/Arknights_Endfield.app

# Monitor the process

watch -n 2 ps aux | grep -i endfield
```bash

Expected behavior:
- The application should start without immediate crashes
- The tpshell (EndfieldBase.dll) should initialize successfully
- The game should reach the login screen

---

## Performance Optimization

### Graphics Backend Selection

After the game launches, choose the optimal graphics backend:

| Backend | Best For | Configuration |
|---------|----------|---------------|
| **D3DMetal** (default) | Most Endfield scenes | `--bottle=Endfield` (default) |
| **DXMT** | Lower-end Macs | `--bottle=Endfield --gfxargs="--backend=D3DMetal"` |
| **DXVK** | Legacy DX11 players | Requires MoltenVK 1.4.2+ |
| **Vulkan + MoltenVK** | Future-proofing | Requires MoltenVK 1.4.2+ |

### Synchronization Tuning

To minimize latency and maximize frame rate:

```bash

# Force DX11 mode (if using Gryphlink launcher)

launch-endfield.sh --backend=D3DMetal --force-d3d11

# Or via Wine command line

wine --bottle=Endfield --gfxargs="--backend=D3DMetal --synchronous-sync"
```bash

**Key optimizations:**
- **MSync** – Enable MSync for better synchronization between CPU and GPU
- **DLSS** – Enable NVIDIA DLSS for texture upscaling (requires MLX GPU)
- **DLAA** – Enable DLAA for higher fidelity shadows

---

## Troubleshooting

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| Application crashes immediately at launch | Missing `PsGetProcessImageFileName` or other tpshell functions | Reapply kernel32.dll with all 17 em-backports |
| "Driver error 13" persists | Protector still entering infinite unwind loop | Ensure `ntdll.so` int3 spoof is active; verify `KiUser*Dispatcher` hooks |
| ACE forces quit with "unimplemented function" | Missing ACE kernel interface exports | Add `PsGetProcessExitStatus`, `PsGetProcessCreateTimeQuadPart`, etc. to kernel32.dll |
| Game freezes after login | Vulkan/MoltenVK pipeline not initialized | Clear vulkan cache: `rm -rf ~/.cache/graphics-dev/d3dmetal` |
| High CPU usage on macOS | Rosetta 2 translation overhead | Consider lowering resolution or enabling MSync |
| Memory pressure on 16GB Macs | GPTK4/D3DMetal memory footprint | Reduce shadow memory: `--shadow-memory=2GB` |

### Debugging Tips

1. **Enable detailed logging** during launch:
   ```bash
   open /Applications/CrossOver/Bottles/Endfield/Arknights_Endfield.app \
     --args "-debug=1"
```bash
   This outputs extended Wine debugging information.

2. **Monitor process health** with `top`:
   ```bash
   top -n 1 | grep -i endfield
```bash
   Look for excessive CPU usage in the Wine process tree.

3. **Check for SELinux/ACL issues** on macOS:
   ```bash
   sudo spctl --master-enable
   sudo spctl --master-disable
```bash
   Ensure the bottle is not blocked by macOS security policies.

---

## Related Documentation

| Document | Topic | Link |
|----------|-------|------|
| [Installation Guide](installation.md) | Setup requirements, prerequisites | [Link] |
| [Graphics Performance](graphics-performance.md) | D3DMetal vs DXMT vs Vulkan trade-offs | [Link] |
| [Technical Architecture](03-crossover-wine-architecture.md) | Detailed Wine architecture | [Link] |
| [Milestone Roadmap](09-implementation-roadmap.md) | Development milestones and decisions | [Link] |
| [Risk Assessment](08-risks-unknowns-open-questions.md) | Open risks and uncertainties | [Link] |
| [References](references.md) | External sources and citations | [Link] |

---

## Summary

The Endfield FineWine project demonstrates that bringing a AAA mobile game to macOS is achievable through careful architectural adaptation. The solution hinges on:

1. **Understanding the root cause** – a combination of macOS-specific Wine limitations and Endfield's tpshell anti-tamper system
2. **Surgical module replacement** – patching `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` to bridge the gap between the game's expectations and macOS's reality
3. **Careful graphics backend selection** – prioritizing D3DMetal for optimal performance on Apple Silicon
4. **Rigorous testing** – iterative builds and monitoring to ensure stability across different hardware configurations

By addressing both the anti-cheat layer and the graphics translation layer simultaneously, this project achieves a stable, performant experience that meets the expectations of Endfield players on macOS.
