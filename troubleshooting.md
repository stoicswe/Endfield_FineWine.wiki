# Endfield_FineWine Troubleshooting Guide

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites & System Requirements](#prerequisites--system-requirements)
3. [Installation & Build](#installation--build)
4. [Common Error Messages & Solutions](#common-error-messages--solutions)
5. [Diagnostic Procedures](#diagnostic-procedures)
6. [Configuration & Environment Issues](#configuration--environment-issues)
7. [Runtime & Performance Problems](#runtime--performance-problems)
8. [Log Analysis & Debugging](#log-analysis--debugging)
9. [Integration & Compatibility Issues](#integration--compatibility-issues)
10. [Escalation & Support](#escalation--support)

---

## Overview

**Endfield_FineWine** is a custom-patched CrossOver Wine build that enables Arknights: Endfield on Apple Silicon macOS. The application relies on multiple layers of compatibility work:

- **Layer 1 (Critical)**: VMProtect/TenProtect anti-cheat protection in `EndfieldBase.dll` — a protected tpshell component that enters an infinite exception-handling loop
- **Layer 2**: ACE (Anti-Cheat Expert) anti-cheat kernel driver — unimplemented function calls and kernel API mismatches
- **Layer 3**: Graphics translation pipeline (DirectX → Metal) — D3DMetal/DXMT/DXVK/MoltenVK

The project has achieved **working functionality** on Apple M4 Pro (24 GB) and M3 (16 GB) with macOS 27.0. Below is a structured troubleshooting guide covering installation, configuration, diagnostics, and performance optimization.

---

## Prerequisites & System Requirements

| Component | Minimum | Recommended | Notes |
|-----------|----------|--------------|-------|
| **macOS** | 12.0 (Monterey) | 13.0 (Sonoma) | 14.5+ strongly recommended for win32on64 |
| **Apple Silicon** | M1/M2/M3 | M4 | 32-bit code support is phased out; native arm64 is required |
| **CPU** | M1 (8-core) | M4 Pro (12-core) | Higher core count improves Rosetta translation throughput |
| **RAM** | 16 GB | 24+ GB | Memory pressure is the primary bottleneck on 16 GB systems |
| **Storage** | 50 GB free | 100+ GB | Large game + bottle + bottle metadata |

**Known Limitations**
- CrossOver 27+ natively supports native arm64 and drops 32-bit support; the dw-proton int3 patch (`#ifdef __x86_64__`) is no longer needed on native arm64
- CodeWeavers' crossover source is LGPL-2.1 licensed; the Wine portion is open source, but the Wine fork is proprietary

---

## Installation & Build

### Step 1: Verify CrossOver Version

Ensure you are using a recent CrossOver build that includes the patched Wine:

```bash

# Check the version within the app bundle

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should show version >= 26.3.0 (crossover) or 27.x (latest)

# Confirm the Wine fork is present

ls -la /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/

# Look for wine, wine64, wine32on64, win32on64, winemac, winemacd

```bash

**Known Issue**: If you encounter "No suitable Wine version found" or "win32on64 not available," you may need to rebuild the Wine tree from source (see Section 3).

### Step 2: Build the Custom Wine Tree

The official CrossOver package does not include the patched Wine. You must build a custom `win32on64` build.

```bash

# Clone the patched Wine source (Gcenx/winecx)

git clone https://github.com/Gcenx/winecx.git
cd winecx

# Configure with crossover-specific flags

./configure \
    --enable-win32on64 \
    --enable-archs=i386,x86_64 \
    --target=aarch64 \
    --with-clang-abi=clang-14 \
    --with-clang-abi=clang-14

# Build

make -j$(nproc)

# Install to the bottle location

make install PREFIX=/Applications/CrossOver_Endfield_Patch.app
```bash

**Critical Flags Explained**

| Flag | Purpose |
|------|---------|
| `--enable-win32on64` | Enables 32-bit guest Windows code (required for macOS 10.15+) |
| `--enable-archs=i386,x86_64` | Supports both 32-bit and 64-bit guests |
| `--with-clang-abi=clang-14` | Matches CodeWeavers' clang version for crossover |
| `--target=aarch64` | Builds for Apple Silicon (ARM64) |

### Step 3: Swap & Sign the Bottle

After building, swap the patched Wine into a CrossOver bottle:

```bash

# Create a fresh bottle (or reuse an existing one)

cp -r /Applications/CrossOver_Endfield_Patch.app ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield

# Swap the Wine binaries

cp -R /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/ \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/

# Sign the bottle (required for code signing)

codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app
xattr -d rs -r /Applications/CrossOver_Endfield_Patch.app  # Remove quarantine tag
```bash

**Verification**: Attempt to launch the bottle:

```bash
open -a "Arknights: Endfield" /Applications/CrossOver_Endfield_Patch.app
```bash

If it fails immediately with a crash, proceed to Section 4.

---

## Common Error Messages & Solutions

### Error 1: `EXCEPTION_ACCESS_VIOLATION (c0000005)` — Protector Loop

**Symptoms**: Application crashes instantly upon launch, no game window appears.

**Root Cause**: The VMProtect/TenProtect tpshell component in `EndfieldBase.dll` enters an infinite exception-handling cycle at address `0x6CD268` (a constant in the protector's code). This occurs because the x86_64 NOP emulation and privileged instruction handling in Rosetta 2 are incompatible with the specific VMProtect implementation.

**Solution**: Apply the int3 spy patch to `kernel32.dll`:

```bash

# Navigate to the patched Wine tree

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine

# Apply the int3 spy (from patches/stage1-protector-fault.md)

sed -i 's/#ifdef __x86_64__/#ifdef __x86_64__/' wine64

# Edit dlls/kernel32/module.c to add the KiUser*Dispatcher int3 spoof

# (See docs/12-stage1-protector-fault.md for exact code changes)

# Rebuild and reinstall

make install
```javascript

**Verification**: Launch the bottle again. The crash should disappear.

### Error 2: `unimplemented function ntoskrnl.exe.<X>` — ACE Kernel Driver

**Symptoms**: Application starts but crashes immediately after ACE initialization, showing "driver error 13" or similar.

**Root Cause**: The ACE anti-cheat kernel driver (`ACE-BASE.sys`) calls unimplemented Windows kernel functions (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`). This is a known limitation of ACE on macOS—macOS does not expose these kernel interfaces.

**Solution**:
1. Ensure the latest ACE version is installed (CodeWeavers maintains a separate macOS build)
2. If using the latest GE-Proton/Proton, the issue may be resolved by updating the ACE driver
3. As a temporary workaround, disable ACE (not recommended for production)

**Workaround**: Launch with ACE disabled (if available):

```bash

# Some versions allow ACE to be disabled via environment variable

export ACE_DISABLED=1
open -a "Arknights: Endfield" /Applications/CrossOver_Endfield_Patch.app
```javascript

### Error 3: `unimplemented function msimg32.dll.AlphaBlend` — ACE Anti-Cheat

**Symptoms**: Same as Error 2, but specifically for the alpha-blend texture shader.

**Root Cause**: Another ACE kernel function missing from the current version.

**Solution**: Update ACE to the latest version. This issue is typically resolved in recent GE-Proton/Proton releases.

### Error 4: Memory Pressure / Freezing (16 GB Systems)

**Symptoms**: Game freezes, then restarts; unresponsive UI; high CPU usage (>90%)

**Root Cause**: Rosetta 2 translation overhead on 16 GB systems, combined with high memory pressure. The game's Unity-based engine (via D3DMetal) demands more unified memory than available.

**Solution**:
- Reduce in-game resolution (lower texture quality)
- Lower shadow quality
- Disable DLSS/DLAA (if available)
- Close background applications (especially macOS background processes)
- Consider upgrading to 24 GB+ RAM

**Monitoring**: Use Activity Monitor to identify memory spikes:

```bash
watch -n 5 "top -l 1 | grep -E 'Endfield|wine|CrossOver'"
```bash

---

## Diagnostic Procedures

### Procedure 1: Capture Detailed Logs

Use the provided script to capture a complete log with debug output:

```bash

# Launch with extended logging

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle /Applications/CrossOver_Endfield_Patch.app \
    --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \
    "C:/Program Files/GRYPHLINK/Launcher.exe"

# Monitor the log in real-time

tail -f ~/logs/endfield_debug.log &
```text

**Key sections to examine**:

| Section | What to Look For |
|---------|------------------|
| `CX_LOG` | Wine process lifecycle, library loading, WineDLL initialization |
| `wine.log` | Wine internal events, library loading failures |
| `cxlog.txt` | CrossOver-specific events (bottle activation, bottle switching) |
| `CX_PROCESS` | Process tree, child PIDs, memory allocation patterns |

### Procedure 2: Process Tree Inspection

Use Wine's built-in debugging to see the process hierarchy:

```bash

# From the bottle, attach to the process

wine -c -n 1 /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine
```bash

Look for the `EndfieldBase.dll` process and trace its call stack. The crash typically originates from the tpshell component.

### Procedure 3: Exception Handler Analysis

When a crash occurs, examine the exception chain:

```bash

# Find the crashing process

ps aux | grep "EndfieldBase" | grep -v grep

# Check the exception type in the log

# Example: "EXCEPTION_ACCESS_VIOLATION (c0000005)"

# This corresponds to the VMProtect tpshell exception handler loop

```bash

If the crash is a `c0000005` (access violation) at a constant address, it is almost certainly the VMProtect tpshell exception handler.

### Procedure 4: Wine Configuration Verification

Ensure the correct Wine configuration is active:

```bash

# View current Wine configuration

wine -c -n 1 /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine

# Check key settings

# - win32on64: enabled (required for macOS 10.15+)

# - winemac: enabled (for macOS integration)

# - dxmd3: enabled (for D3DMetal)

# - dxv: disabled (we use D3DMetal directly)

# - qpc: enabled (for timing sensitivity)

```yaml

---

## Configuration & Environment Issues

### 1. macOS Version Compatibility

| macOS | Supported | Notes |
|-------|-----------|-------|
| 12.0 (Monterey) | ✅ | Minimum for win32on64 |
| 13.0 (Sonoma) | ✅ | Recommended |
| 14.5 (Sequoia) | ✅ | Recommended |
| 15.0 (Sonoma) | ✅ | Recommended |
| 16.0+ | ✅ | Full features |

**Action**: If running on macOS 12.0 or earlier, you must either:
- Upgrade macOS (not feasible for many users)
- Accept that win32on64 may not be available (may require rebuilding the Wine tree)

### 2. Apple Silicon (M1/M2/M3) Specifics

- **Rosetta 2 translation overhead** is the dominant factor on 16 GB systems. The int3 spy patch (Section 4) reduces the crash rate but does not eliminate the underlying performance penalty.
- **32-bit support is being deprecated**; CrossOver 27+ is native arm64 only. The dw-proton int3 patch is no longer needed on native arm64.
- **Memory pressure**: 16 GB is the breaking point. Monitor with Activity Monitor.

### 3. Code Signing & Entitlements

The bottle must be code-signed to avoid Gatekeeper blocking:

```bash

# Sign the bottle

codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app

# Verify no quarantine tag remains

xcrun --verbose codesign /Applications/CrossOver_Endfield_Patch.app

# Should show "✓" not "Failed to sign"

# Quarantine removal (if needed)

xattr -d rs -r /Applications/CrossOver_Endfield_Patch.app
```sql

### 4. Wine Version Selection

Choose the correct Wine fork:

| CrossOver Version | Wine Fork | Recommended |
|-------------------|------------|-------------|
| CrossOver 26.x | `winecx` (Gcenx) | ✅ For macOS 10.15+ |
| CrossOver 27.x | `winecx` (Gcenx) | ✅ For macOS 12.0+ |
| CrossOver 25.x | `winecx` (Gcenx) | ⚠️ May lack some fixes |

Always use the `winecx` fork from Gcenx, not the upstream Wine.

---

## Runtime & Performance Problems

### 1. Memory Pressure (16 GB Systems)

**Symptoms**: Game freezes, high CPU usage, frequent crashes.

**Root Cause**: Rosetta 2 translation of x86_64 Guest Windows code consumes significant memory. The game's Unity engine (via D3DMetal) requires 8-10 GB of unified memory.

**Optimizations**:

| Action | Impact |
|--------|--------|
| Lower texture resolution | High (reduces VRAM pressure) |
| Disable DLSS/DLAA | Medium (falls back to native) |
| Reduce shadow quality | Medium |
| Increase swap (not recommended) | Low (increases latency) |
| Close background apps | Immediate relief |

**Monitoring**: Use `top` or Activity Monitor to track memory usage. If memory usage exceeds 85%, consider upgrading RAM.

### 2. CPU Saturation (Rosetta Overhead)

**Symptoms**: High CPU usage (>90%), poor frame rates despite sufficient RAM.

**Root Cause**: Rosetta 2 translating x86_64 instructions to ARM64 introduces significant overhead. The game's CPU-intensive tasks (Unity engine, physics, AI) suffer disproportionately.

**Mitigation**:
- Ensure the build is optimized for arm64 (the `--enable-archs=x86_64` flag ensures 64-bit guest code is used)
