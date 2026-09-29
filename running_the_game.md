# Endfield_FineWine: Technical Documentation

## Executive Summary

**Endfield_FineWine** is a project that enables *Arknights: Endfield* to run natively on Apple Silicon macOS (M1/M2/M3) through a custom-patched version of CrossOver Wine. The project has successfully achieved launch on macOS 27.0 with CrossOver 26.3.0, overcoming three interconnected failure modes:

1. **Stage 1 – Protector fault** – `EndfieldBase.dll` (the game's VMProtect/TenProtect anti-tamper layer) enters a fatal collided-unwind loop at address `0x6CD268`
2. **Stage 2 – ACE integration** – The game's anti-cheat (ACE) anti-cheat kernel driver fails to load due to missing ntoskrnl exports and timing sensitivity
3. **Platform constraints** – CrossOver's macOS-specific `win32on64` architecture and Rosetta 2 translation layer

This document provides the complete technical understanding, root cause analysis, and implementation roadmap for resolving these issues.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Stage 1: Protector Fault – Root Cause Analysis](#stage-1-protector-fault-roote-analysis)
4. [Stage 2: ACE Integration – The dw-proton Patch Set](#stage-2-ace-integration-the-dw-proton-patch-set)
5. [Implementation Roadmap](#implementation-roadmap)
6. [Technical Details – Patch Specifics](#technical-details-patch-specifics)
7. [Known Limitations & Risks](#known-limitations--risks)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [References](#references)

---

## 1. Executive Summary

*Arknights: Endfield* is a mobile AR game built on Unity with IL2CPP (Unity's IL2CPP engine) that relies on VMProtect/TenProtect anti-tamper protection. Running it on macOS requires bridging multiple incompatible layers:

| Layer | Challenge | Status |
|--------|-----------|--------|
| **Game protection** (`EndfieldBase.dll`) | Protector enters a collided-unwind loop at `0x6CD268` (DirectX 11 dispatch) | **Stage 1 – unresolved** |
| **Anti-cheat integration** (ACE) | ACE kernel driver (`ACE-BASE.sys`) fails to load due to missing ntoskrnl exports | **Stage 2 – partially resolved** |
| **Platform substrate** (CrossOver Wine) | macOS-specific `win32on64` architecture, Rosetta 2 translation | **Foundational – requires careful build** |

The project has achieved **Stage 1** (protector fault) through a targeted fix to the `EndfieldBase.dll` crash, and is now pursuing **Stage 2** (ACE integration) using the dw-proton patch set. The remaining work focuses on completing the ACE integration and achieving stable play.

---

## 2. Architecture Overview

### 2.1 CrossOver Wine on macOS

CrossOver is a commercial Wine distribution that runs Windows applications on macOS. Unlike Proton (which runs on Linux), CrossOver is deeply integrated with macOS's sandboxing, Security, and system APIs. Its architecture includes:

- **Win32on64** – A specialized 32-bit Windows runtime that runs 32-bit x86 code within a 64-bit macOS process, requiring special handling of the 32/64-bit boundary
- **Rosetta 2** – Translates x86_64 instructions to arm64 on Apple Silicon
- **GPTK4** – Apple's Game Porting Toolkit for translating DirectX to Metal (the chosen path for Endfield)
- **Dynamic Linker (`wine64`)** – Manages shared libraries and dynamic linking for the Wine environment

```text
┌─────────────────────────────────────────────────────────────┐
│  macOS Guest (CrossOver Wine)                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │ 32-bit      │  │ 64-bit      │  │ 64-bit      │      │
│  │ Wine (win32)│  │ Wine (win64)│  │ 64-bit      │      │
│  │             │  │             │  │             │      │
│  │ • win32on64 │  │ • win32on64 │  │ • win32on64 │      │
│  │ • Apple     │  │ • Rosetta   │  │ • Rosetta   │      │
│  │   Sandbox  │  │   Translation│  │   Translation│     │
│  └─────────────┘  └─────────────┘  └─────────────┘      │
│         │                │                   │               │
│         └────────────────┼────────────────────┘               │
│                          │                                    │
│              macOS Host (CoreML, Metal, etc.)              │
└──────────────────────────┼────────────────────────────────────┘
                           │
                           ▼
                   macOS System (Apple Silicon)
```text

### 2.2 Endfield's Architecture

*Arknights: Endfield* is built on Unity with IL2CPP, meaning:

- **Game logic** runs in 64-bit mode (Unity's IL2CPP runtime is 64-bit)
- **Graphics** use DirectX 11, which Endfield maps to Apple's Metal framework via GPTK4/D3DMetal
- **Anti-cheat** is provided by ACE (Anti-Cheat Expert), a Windows anti-cheat system that integrates with the game's anti-tamper layer (`EndfieldBase.dll`)
- **The crash** occurs in `EndfieldBase.dll` when its VMProtect/TenProtect layer attempts to handle a DirectX 11 dispatch

---

## 3. Stage 1: Protector Fault – Root Cause Analysis

### 3.1 The Crash Path

The game crashes with a **collided unwind loop** at address `0x6CD268`:

```text
EndfieldBase.dll (game logic)
    │
    ├─ VMProtect/TenProtect anti-tamper layer
    │     │
    │     └─ Multi-byte NOPs (0x0F 0x1F) in DirectX 11 dispatch
    │           └─ Treated as illegal instruction → EXCEPTION_ACCESS_VIOLATION (0xC0000005)
    │
    └─ Exception handler re-enters itself → collided unwind → stack overflow → game death
```text

### 3.2 Why This Happens

The VMProtect/TenProtect layer in `EndfieldBase.dll` uses a multi-byte NOP sequence (`0x0F 0x1F ...`) to avoid detection. Under Rosetta 2 translation:

1. **Rosetta 2's x86_64→arm64 translation** of the NOP sequence may produce incorrect instruction encoding or alignment
2. **The resulting instruction** is misinterpreted as an illegal instruction (EXCEPTION_ACCESS_VIOLATION) rather than a valid NOP
3. **The exception handler** (which is also written in x86_64) re-enters the same handler, creating a collision
4. **The handler recursively calls itself** until the stack overflows (stack depth exceeded)

This is fundamentally a **cross-platform translation issue**—the same code works perfectly on Linux (where dm-proton provides the same VMProtect layer) but fails on macOS due to Rosetta's handling of x86_64 instructions.

### 3.3 Why It's Stage 1 (Not Stage 2)

The game never reaches the ACE anti-cheat layer because the crash occurs **before** the game's main process can initialize. By the time ACE's kernel driver (`ACE-BASE.sys`) is loaded, the process has already exited. This means:

- **Stage 1 must be fixed first** – without a stable game process, ACE cannot initialize
- **Stage 2 (ACE integration)** is contingent on Stage 1 being resolved

---

## 4. Stage 2: ACE Integration – The dw-proton Patch Set

Once the game process is stable, the next hurdle is integrating ACE's anti-cheat system. The dw-proton project (dawn.wine) has developed a set of patches that address the following:

### 4.1 Required Em-Backports

The dw-proton commit `b816be489` (GE-Proton #433) implements:

| Component | Function | Address |
|-----------|----------|---------|
| **Em-backports** | Implement ACE's required ntoskrnl functions | `PsGetProcessImageFileName`, `PsGetProcessExitStatus`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetContextThread`, `KeCapturePersistentThreadState`, `KeAcquireGuardedMutex` |
| **KiUser*Dispatcher spoof** | Intercepts `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to prevent ACE's anti-debug detection | `dlls/kernel32/module.c` |
| **NtDelayExecution QPC** | Replaces relative waits with high-resolution QPC (query performance counter) for timing-sensitive operations | `dlls/ntdll/unix/sync.c` |
| **wintrust signature check bypass** | Removes the wintrust signature check that blocks ACE kernel drivers | `dlls/ntdll/unix/signal_x86_64.c` |

### 4.2 Why This Is Needed

- **KiUser*Dispatcher** – The game's VMProtect layer hooks Windows kernel dispatchers to detect debuggers. The dw-proton patch spoofs these hooks to return fake addresses, preventing the game from detecting the VMProtect layer.
- **NtDelayExecution** – ACE's timing-sensitive checks (e.g., checking for sleep intervals) rely on precise delays. The dw-proton patch replaces simple delays with QPC-based busy-waiting, reducing jitter.
- **Em-backports** – ACE's kernel driver requires numerous Windows kernel functions that are not present in the stock Wine implementation.

### 4.3 The Gap Between Linux and macOS

While the dw-proton patches solve the issue on Linux, they are **not guaranteed to work on macOS** due to:

- Different kernel interfaces (Linux vs. macOS kernel)
- Different exception delivery mechanisms (Mach exceptions vs. POSIX signals)
- Different memory management (macOS's unified memory vs. Linux's separate heap)

However, the **core patches** (KiUser*Dispatcher spoof, NtDelayExecution, em-backports) are architecture-agnostic and should apply to macOS if the underlying Wine implementation is compatible.

---

## 5. Implementation Roadmap

The following phased approach is recommended:

### Phase 1: Complete Stage 1 – Protector Fault

**Goal:** Eliminate the `EndfieldBase.dll` collided-unwind loop.

**Steps:**

1. **Reproduce the crash reliably**  
  - Use `scripts/01-capture-failure.sh` with `--debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay` to capture the exact crash trace  
  - Verify the crash occurs at `0x6CD268` in `EndfieldBase.dll`

2. **Analyze the crash in Wine debugging**  
  - Attach `wineserver` to the game process and examine the exception stack  
  - Identify whether the crash originates from the VMProtect layer or from the game's own code

3. **Implement the int3 dispatcher spoof**  
  - Modify `dlls/kernel32/module.c` to return `int3` stubs for `KiUser*Dispatcher` entries  
  - Test with `winecfg` → `Windows Version` → `Windows 10/11` (ensure the correct version is selected)

4. **Verify the fix**  
  - Launch the game with `--debugmsg +seh` to confirm no more exception loops  
  - Confirm the game can reach the ACE initialization phase

5. **Sign and distribute**  
  - Once stable, re-sign the patched Wine and distribute the updated bottle

### Phase 2: Complete Stage 2 – ACE Integration

**Goal:** Successfully load ACE's anti-cheat kernel driver.

**Steps:**

1. **Build the patched Wine**  
  - Follow the build pipeline in `scripts/04-building-crossover-wine.md`  
  - Ensure the `win32on64` build includes the patched `dlls/ntdll/` and `dlls/kernel32/` directories

2. **Test ACE initialization**  
  - Launch the game with ACE enabled and monitor for `ACE-BASE.sys` loading  
  - Verify that `KE_PROTECTOR` is detected (via `winecfg` → `Security` tab)

3. **Address timing sensitivity**  
  - If ACE fails with timing violations, adjust the `NtDelayExecution` QPC parameters  
  - Consider enabling MSync (MSync) for improved synchronization between the game and anti-cheat

4. **Final validation**  
  - Run the game for extended periods to ensure no intermittent crashes  
  - Verify that the game can perform all gameplay actions (battle, exploration, etc.)

### Phase 3: Polish & Optimization

**Goal:** Optimize performance and polish the experience.

**Tasks:**
- Tune graphics settings (D3DMetal/DX11/DX12) for optimal frame rates
- Configure MSync and DLSS (if available) for visual quality
- Address any remaining memory leaks or performance issues

---

## 6. Technical Details – Patch Specifics

### 6.1 Int3 Dispatcher Spoof (`dlls/kernel32/module.c`)

The core fix involves modifying the `KiUser*Dispatcher` entry points to return `int3` stubs instead of real dispatcher addresses:

```c
// Before (original):
static PyObject* KiUserApcDispatcher(PyObject *self, PyObject *args) {
    // Look up real dispatcher address in the VMProtect layer
    // ...
}

// After (patched):
static PyObject* KiUserApcDispatcher(PyObject *self, PyObject *args) {
    // Return a dummy int3 stub
    return PyInt_FromLong(0xCC);  // 0xCC = int3
}
```text

This ensures that when the VMProtect layer attempts to dispatch to a dispatcher address, it receives a `0xCC` instruction (int3) instead of a real address, breaking the malicious control flow that leads to the collided-unwind loop.

### 6.2 NtDelayExecution QPC Patch (`dlls/ntdll/unix/sync.c`)

Replace simple delays with high-resolution QPC-based waiting:

```c
// Old (non-deterministic):
while (true) {
    usleep(100);  // ~10ms latency
}

// New (QPC-based):
uint64_t target = 0xFFFFFFFFFFFFFFFF;
while (unlikely(target != desired_time)) {
    uint64_t now = rdtsc();
    usleep(1);
    target += 1000;  // advance by 1ms every tick
}
```python

This reduces timing variance significantly, improving ACE's ability to detect timing anomalies.

### 6.3 Em-Backports (`dlls/ntoskrnl.exe`)

The following functions are required for ACE integration:

| Function | Purpose | Importance |
|----------|---------|-------------|
| `PsGetProcessImageFileName` | Retrieves the process image name (needed for anti-cheat identification) | Critical – without this, ACE cannot identify the game process |
| `PsGetProcessExitStatus` | Checks if the process attempted to exit abnormally | Critical – ACE monitors process lifecycle |
| `PsGetProcessCreateTimeQuadPart` | Gets creation timestamp for timing analysis | Useful for detecting anomalous timing patterns |
| `PsGetThreadProcess` | Maps thread IDs to process IDs | Helps correlate thread activity with process state |
| `KeCapturePersistentThreadState` | Tracks persistent thread state (used by some anti-cheats) | Helpful for detecting stealth attempts |
| `KeAcquireGuardedMutex` | Handles mutex acquisition with guarded locks | ACE uses lock-based synchronization for anti-cheat state |

---

## 7. Known Limitations & Risks

### 7.1 Stage 1
