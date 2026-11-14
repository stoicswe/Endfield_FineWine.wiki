# CrossOver Wine Architecture (Engineering Reference)

## Overview

This document provides a comprehensive technical overview of the CrossOver Wine architecture as modified and utilized by the Endfield_FineWine project. It covers the architectural decisions, technical implementation details, and integration strategies that enable Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine.

## Table of Contents

1. [Introduction to CrossOver Wine Architecture](#introduction)
2. [Core Architecture Components](#core-components)
3. [Module Swapping Strategy](#module-swapping)
4. [Graphics Backend Integration](#graphics-backend)
5. [Rosetta 2 Compatibility Layer](#rosetta2-layer)
6. [Anti-Cheat Integration](#anticheat-integration)
7. [Build and Deployment Architecture](#build-deployment)
8. [Performance Considerations](#performance)
9. [Technical Limitations](#limitations)
10. [Related Documentation](#related-docs)

---

## Introduction

### CrossOver Wine Architecture Overview

CrossOver Wine represents a specialized fork of WineHQ's Wine project, specifically tailored for macOS compatibility with Windows applications. The Endfield_FineWine project implements a **minimalist architecture** that focuses on surgical module replacement rather than comprehensive Wine rebuilding.

**Key Architectural Principles:**

- **Selective Replacement**: Only 3 core Wine modules are swapped out of the entire CrossOver ecosystem
- **Preservation of Stock Components**: All other libraries (graphics, audio, window management, fonts, TLS) remain as stock CodeWeavers binaries
- **x86_64-Only Architecture**: Built exclusively for x86_64 under Rosetta 2 translation
- **Minimal Build Footprint**: Avoids unnecessary dependencies and components

### Architecture Comparison

| Component | Standard CrossOver | Endfield_FineWine |
|-----------|-------------------|-------------------|
| Wine Build | Full monolithic | Minimal 64-bit-only |
| Graphics Stack | Full suite | Surgical replacement |
| Anti-Cheat Support | None | dw-proton patches |
| Rosetta Compatibility | Basic | Advanced fixes |

---

## Core Architecture Components

### Wine Module Structure

The patched Wine architecture consists of three primary components that are swapped into CrossOver:

#### 1. ntdll.so (x86_64-unix)

**Location**: `lib/wine/x86_64-unix/ntdll.so`

**Responsibilities**:
- Rosetta 2 signal handling fixes
- NOP instruction exception handling
- Privileged instruction classification
- NtDelayExecution QPC timing

**Key Features**:
- Two novel Rosetta 2 bug fixes
- Exception handling for multi-byte NOPs
- Privileged instruction detection
- High-resolution timing for ACE anti-cheat

#### 2. kernel32.dll (x86_64-windows)

**Location**: `lib/wine/x86_64-windows/kernel32.dll`

**Responsibilities**:
- KiUser*Dispatcher int3 spoofing
- Anti-debugger protection
- ACE dispatcher hook mitigation

**Technical Implementation**:
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    // Process name matching for Endfield.exe
    // PROTON_ENABLE_INT3_HACK environment variable support
}
static void int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

# endif

```javascript

#### 3. ntoskrnl.exe (x86_64-windows)

**Location**: `lib/wine/x86_64-windows/ntoskrnl.exe`

**Responsibilities**:
- 17 kernel function backports for ACE
- Guarded mutex primitives
- Process and session metadata
- Security token management

**Backported Functions**:
- `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- `KeRegisterBugCheckCallback`, `KeDeregisterBugCheckReasonCallback`
- `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`

---

## Module Swapping Strategy

### Surgical Replacement Architecture

The Endfield_FineWine project implements a **targeted module replacement strategy** that minimizes risk and preserves CrossOver's integrity:

#### Replacement Process

1. **Source**: Custom-built minimal Wine (x86_64-only, no win32on64)
2. **Target**: CrossOver 26.3 app bundle
3. **Method**: Binary replacement with signature preservation

#### Technical Implementation

```bash

# Step 1: Backup original modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Step 2: Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Step 3: Apply rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Step 4: Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

#### Bundle Identifier Management

CrossOver uses bundle identifiers to route app launches to the correct CrossOver instance:

```xml
<!-- Info.plist -->
<key>CFBundleIdentifier</key>
<string>com.codeweavers.CrossOvEF</string>
```html

**Rationale**: The modified bundle identifier ensures that bottle-created launchers always route to the patched CrossOver instance, preventing fallback to the stock version.

---

## Graphics Backend Integration

### Backend Architecture

Endfield_FineWine supports multiple graphics backends, each with distinct characteristics:

#### D3DMetal Backend

**Architecture**: DirectX → Metal translation via Apple's Game Porting Toolkit

**Components**:
- D3DMetal.framework (Apple's Metal 3/4 layer)
- libd3dshared.dylib (Metal glue)
- CrossOver's backend selection system

**Performance Characteristics**:
- Direct API mapping (no intermediate layers)
- Metal 4 support with GPTK4
- NVIDIA spoofing for DLSS/MetalFX

#### DXMT Backend

**Architecture**: D3D11 → Metal translation via 3Shain/dxmt

**Components**:
- DXMT native D3D11 implementation
- MetalFX upscaling support
- NGX resource-parameter fix integration

**Performance Characteristics**:
- Thin translation layer
- Better memory efficiency (~50% reduction vs D3DMetal)
- Requires `-force-d3d11` launch flag

#### Backend Selection Mechanism

```bash

# Bottle configuration

CX_GRAPHICS_BACKEND=d3dmetal    # or dxmt, dxvk
WINEMSYNC=1                  # Metal Performance HUD
D3DM_ENABLE_METALFX=1         # DLSS upscaling (D3DMetal)
DXMT_ENABLE_NVEXT=1          # DLSS upscaling (DXMT)
```text

---

## Rosetta 2 Compatibility Layer

### Novel Bug Fixes

The Endfield_FineWine project includes two novel Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c`:

#### Fix 1: Multi-byte NOP Exception Handling

**Problem**: VMProtect emits hundreds of thousands of `0F 1F` NOP instructions, which Rosetta 2 incorrectly treats as illegal instructions.

**Solution**: Decode NOP length and advance RIP past the instruction.

```c
// In segv_handler, TRAP_x86_ILLEGAL_INSTRUCTION case
if (faulting_opcode == 0x0F && next_byte == 0x1F) {
    // Decode multi-byte NOP length
    int nop_length = decode_nop_length(rip);
    rip += nop_length;
    return EXCEPTION_CONTINUE_EXECUTION;
}
```text

#### Fix 2: Privileged Instruction Classification

**Problem**: `mov rbx, cr3` (ACE anti-VM probe) generates invalid opcode fault under Rosetta 2 instead of General Protection Fault.

**Solution**: Use Wine's `is_privileged_instr()` to deliver correct exception type.

```c
// In segv_handler, before EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(faulting_opcode)) {
    return EXCEPTION_PRIV_INSTRUCTION;  // Match Linux behavior
}
```text

---

## Anti-Cheat Integration

### dw-proton Patch Port

The Endfield_FineWine project ports anti-cheat patches from the Linux dw-proton project:

#### Patch Categories

1. **Kernel Backports (17 functions)**: ACE driver API compatibility
2. **Dispatcher Spoof**: KiUser*Dispatcher int3 protection
3. **Timing Fixes**: NtDelayExecution QPC reimplementation

#### Integration Strategy

```c
// Kernel backports in ntoskrnl.c
// Guarded mutex primitives
// Process metadata functions
// Security token management

// Dispatcher spoof in kernel32.c
// Process name matching
// Environment variable support

// Timing fixes in ntdll/unix/sync.c
// QPC-based busy waiting
```text

---

## Build and Deployment Architecture

### Build Process

The Endfield_FineWine build system follows a structured approach:

#### Build Script Overview

```bash

# !/bin/bash

# scripts/build-wine.sh

# Dependencies

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config

# Source acquisition

./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source

# Patch application

./scripts/build-wine.sh apply      # Apply 24 patches

# Configuration

./scripts/build-wine.sh configure # 64-bit-only, under arch -x86_64

# Build

./scripts/build-wine.sh build      # make -j
```bash

#### Deployment Script

```bash

# !/bin/bash

# scripts/swap-into-crossover.sh

# Copy CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap modules

./scripts/apply-modules.sh "$APP" "$BUILD_DIR"

# Re-sign bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

### Build Artifacts

| Artifact | Purpose | Location |
|----------|---------|----------|
| ntdll.so | Rosetta fixes + timing | `lib/wine/x86_64-unix/` |
| kernel32.dll | Dispatcher spoof | `lib/wine/x86_64-windows/` |
| ntoskrnl.exe | Kernel backports | `lib/wine/x86_64-windows/` |
| FineWine Patcher.app | GUI installer | `/Applications/` |

---

## Performance Considerations

### Performance Characteristics

#### Resource Usage

| Metric | D3DMetal | DXMT | Vulkan |
|--------|----------|------|--------|
| RAM Usage | ~16 GB | ~8-12 GB | ~6-8 GB |
| FPS (Max Settings) | ~60 | **~120** | ~70-90 |
| GPU Memory | ~6 GB | ~5 GB | ~3-4 GB |
| CPU Utilization | High | High | Medium |

#### Bottleneck Analysis

**Primary Bottlenecks**:
1. **Rosetta 2 JIT Overhead**: x86_64→arm64 translation
2. **Unity IL2CPP Main Thread**: Single-threaded render dispatch
3. **Unified Memory Pressure**: GPU VRAM competes with system RAM

**Optimization Strategies**:
- Close background applications before launching
- Use `-force-d3d11` for DX11 games
- Set in-game resolution to 1080p or use render scale
- Enable MSync for better synchronization

---

## Technical Limitations

### Known Constraints

#### Architecture Limitations

1. **x86_64-Only**: Cannot run on native ARM64 CrossOver (future compatibility risk)
2. **Rosetta Dependency**: Requires Rosetta 2 for x86_64 Wine
3. **Kernel Driver Restrictions**: macOS prevents third-party kernel extensions

#### Graphics Backend Limitations

1. **D3DMetal**: Higher CPU overhead, lower FPS than DXMT
2. **DXMT**: Requires `-force-d3d11` flag, DLSS needs NGX fix
3. **DXVK**: Heavy shader compilation, EFMI fails under this path

#### ACE Integration Constraints

1. **Kernel Driver**: Cannot load real Windows kernel drivers
2. **User-mode ACE**: Requires Wine-level compatibility
3. **Timing Sensitivity**: ACE timing checks require precise Windows behavior

---

## Related Technical Architecture Documentation

For deeper technical details, refer to these related documents:

- **[Technical Architecture](technical.md)**: Under-the-hood deep dive
- **[Building CrossOver Wine](04-building-crossover-wine.md)**: Build process details
- **[Swapping Modules](05-swapping-into-crossover.md)**: Module integration techniques
- **[Graphics and GPTK](06-graphics-and-gptk.md)**: Graphics backend comparison
- **[Rosetta and Windows Spoofing](07-rosetta-and-windows-spoofing.md)**: Compatibility mechanisms
- **[Installation Guide](installation.md)**: Step-by-step setup instructions
- **[Troubleshooting](troubleshooting.md)**: Common issues and solutions

---

## Conclusion

The Endfield_FineWine CrossOver Wine architecture represents a sophisticated approach to Windows game compatibility on Apple Silicon. By combining minimal Wine builds with surgical module replacement, Rosetta 2 compatibility fixes, and anti-cheat integration, it achieves a unique balance of performance and compatibility that would be impossible with standard CrossOver configurations.

This architecture demonstrates how targeted technical solutions can overcome platform-specific limitations while maintaining compatibility with the broader CrossOver ecosystem.
