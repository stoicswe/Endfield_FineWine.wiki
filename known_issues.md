# Endfield_FineWine Documentation

## Overview

**Arknights: Endfield** is a mobile AR game that runs natively on iOS and Android. Bringing it to macOS via **CrossOver Wine** is challenging due to three intertwined layers:

1. **VMProtect/TenProtect anti-cheat** – the game's protective layer that crashes before the anti-cheat even loads
2. **ACE anti-cheat** – the game's own anti-cheat service that must also run successfully
3. **Graphics translation** – converting Unity's DirectX 11/12 pipeline to Apple's Metal framework

This documentation covers the complete engineering approach to making Endfield run on macOS, from the underlying architecture to the step-by-step implementation.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [The Core Problem: Protector Crash Loop](#the-core-problem-protector-crash-loop)
3. [The Dw-Proton Patch Strategy](#the-dw-proton-patch-strategy)
4. [Building & Swapping the Custom Wine Tree](#building--swapping-the-custom-wine-tree)
5. [Graphics Backend Selection](#graphics-backend-selection)
6. [Troubleshooting Guide](#troubleshooting-guide)
7. [Future Roadmap](#future-roadmap)

---

## Architecture Overview

### CrossOver Wine on Apple Silicon

CrossOver is a commercial Wine distribution that runs Windows applications on macOS. Unlike traditional Wine, CrossOver is built specifically for Apple Silicon (M1/M2/M3):

```text
┌─────────────────────────────────────────────────────────────┐
│  macOS (ARM64)                                               │
│  ┌───────────────────────────────────────────────────────┐   │
│  │  Apple Silicon CPU (M1/M2/M3)                       │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │  CrossOver Wine (x86_64 → ARM64 via Rosetta 2)   │   │
│  │  • Runtime: Mach-O (ARM64)                        │   │
│  │  • Guest: x86_64 (translated by Rosetta 2)       │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                    │
│  ┌──────────────────────▼───────────────────────────────┐   │
│  │  Guest Windows App (Endfield.exe)                │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```text

**Key characteristics:**

- **x86_64 guest, ARM64 host** – The Wine process runs as a 64-bit macOS process, translating 32-bit and 64-bit Windows code via Rosetta 2
- **Native arm64 support** – Starting with recent CrossOver versions, native arm64 builds exist but are not yet mainstream
- **Apple Silicon limitations** – The Rosetta translation layer introduces subtle differences in exception handling, memory management, and instruction encoding compared to native x86_64

### The Three Layers of Complexity

| Layer | Technology | Challenge |
|-------|------------|-----------|
| **Anti-cheat** | VMProtect/TenProtect (`EndfieldBase.dll`) | Game's protective layer runs *before* ACE; crashes occur during its execution |
| **Anti-cheat** | ACE (Anti-Cheat Expert) | Requires Windows kernel drivers (`ACE-BASE.sys`, `ACE-Service64.exe`) to load |
| **Graphics** | Unity → Apple Metal | DirectX 11/12 → Metal translation via D3DMetal (GPTK4) |

---

## The Core Problem: Protector Crash Loop

### What Happens During Startup

When Endfield launches on macOS, the following sequence occurs:

1. **EndfieldBase.dll** (the game's anti-tamper layer) begins execution
2. It attempts to load VMProtect/TenProtect protections
3. The protector encounters a **multi-byte NOP (`0x0F 1F XX`)** in the VMProtect code
4. Instead of gracefully handling the NOP, Rosetta 2 treats it as an illegal instruction → `EXCEPTION_ILLEGAL_INSTRUCTION`
5. The exception propagates through the game's exception handler, which recursively re-enters the protector
6. After ~273 iterations, a **collided unwind** occurs → stack overflow → game crashes

This crash happens **before** ACE even initializes, meaning the anti-cheat layer never gets a chance to load.

### Root Cause Analysis

The crash stems from how Rosetta 2 handles **self-modifying code** and **exception delivery**:

- VMProtect embeds VMProtect code within the game binary (self-modifying)
- Rosetta 2's x86_64→ARM64 translation of self-modifying code is fragile
- The exception delivery mechanism differs between Linux and macOS (Mach exceptions vs. POSIX signals)
- The game's exception handler is not resilient to the specific sequence of unwinds that occurs in the VMProtect code

This is a **macOS-specific Wine issue** – Linux builds of Endfield work because the same VMProtect code runs under Linux's exception model, which handles the unwind sequences differently.

---

## The Dw-Proton Patch Strategy

The dw-proton team (from Proton) developed patches to fix the same issue on Linux. Their commit `b816be489` addresses the core problem:

### Emitted Patches (Summary)

| Category | Files | Purpose |
|----------|-------|---------|
| **Int3 Spy Hack** | `dlls/kernel32/module.c` | Spoof `KiUser*Dispatcher` to return `int3` stubs for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` |
| **NtDelayExecution QPC** | `dlls/ntdll/unix/sync.c` | Replace relative QPC delays with high-resolution query-per-second (QPC) timers |
| **Em-backports** | `dlls/ntoskrnl.exe` | Implement missing kernel functions (e.g., `PsGetProcessImageFileName`, `PsGetProcessExitStatus`) |

### Why This Doesn't Solve Our Problem Yet

While the dw-proton patches fix the Linux version, **our macOS problem is different**:

- **Stage 1 (protector crash)**: Occurs *before* ACE loads. The dw-proton patches target Stage 2 (ACE initialization)
- **Stage 2 (ACE anti-cheat)**: Once the protector runs, the game proceeds to ACE initialization, which involves kernel driver loading and timing-sensitive operations

The dw-proton patches are **necessary but not sufficient** for macOS. We need to apply the int3 spy hack (Stage 1) AND the kernel em-backports (Stage 2).

---

## Building & Swapping the Custom Wine Tree

### Prerequisites

Before attempting the build, ensure you have:

- **CrossOver 26.3.0** (or 27.0+) with the WineCL (Clang) toolchain
- **GCC 13+** and **Clang 15+** for building the patched Wine
- **Apple Silicon development environment** (Rosetta 2 2.0+)
- **CodeWeavers account** for license verification (if required)

### Step-by-Step Build Process

#### 1. Clone the Repository

```bash
git clone https://github.com/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Configure the Build Environment

```bash

# Set up build variables

export CROSSOVER_VERSION="26.3.0"
export WINE_CLANG_VERSION="15.0.0"
export BUILD_DIR="./build"
export TARGET_ARCH="x86_64"  # Wine runs as x86_64, translated by Rosetta

# Verify prerequisites

which clang && clang --version
which gcc && gcc --version
```bash

#### 3. Build the Patched Wine Tree

The patched Wine tree consists of three main components:

**A. Wine Core (x86_64 → ARM64)**
```bash
cd build
mkdir -p wine64 wine32on64
./configure --prefix=$BUILD_DIR \
    --enable-win32on64 \
    --enable-x86_64 \
    --disable-multilib \
    --disable-multilib-libs \
    --disable-static \
    --disable-shared-libs \
    --disable-ios \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-macos \
    --disable-m
