# Executive Summary — Endfield_FineWine (Arknights: Endfield on Apple Silicon)

## Overview

**Endfield_FineWine** brings *Arknights: Endfield* (a Unity IL2CPP game) to play on Apple Silicon macOS via a **custom‑patched CrossOver Wine**. The project provides the necessary compatibility edits so the game runs past the **Anti‑Cheat Expert (ACE)** and renders through Apple’s **D3DMetal** graphics stack, reaching the login screen and gameplay.

This document is the **historical “Executive Summary”** written during the 2026‑07‑14 research phase. It supersedes earlier drafts (e.g., the claim that Endfield uses Unreal Engine 5 – it is Unity IL2CPP) and records the final engineering decisions, root causes, and deployment path.

---

## 1. Problem Statement

| Item | Detail |
|------|--------|
| **Game** | *Arknights: Endfield* (Gryphline/Tencent, Unity IL2CPP) |
| **Platform** | Apple Silicon Mac (M‑series) running macOS 15+ (Sequoia) |
| **Compatibility layer** | CrossOver (CodeWeavers) + Wine (LGPL) |
| **Original rating** | **“Installs, Will Not Run”** – CodeWeavers’ tests show the Gryphlink launcher renders only ~1 ms of frame and then **ACE force‑quits** the process. |
| **Root cause** | Three independent layers block launch:<br>1️⃣ **VMProtect/TenProtect (“tpshell”) protector** in `EndfieldBase.dll`<br>2️⃣ **ACE Anti‑Cheat Expert (ACE)** kernel driver (`ACE-BASE.sys`) + user‑mode hooks<br>3️⃣ **Graphics translation** (DX12/Vulkan → MoltenVK) failing on macOS |
| **Impact** | No playable experience; community consensus says CrossOver + Endfield could never work. |

---

## 2. Why Linux Solved It (and How)

On Linux, *Endfield* launches successfully thanks to **dw‑proton** (Dawn Winery) patches shipped by GE‑Proton:

1. **Int3‑stub hack** – intercepts `GetProcAddress("KiUserApcDispatcher")`/`…CallbackDispatcher` and returns a naked `int3` (`0xCC`) stub, defeating ACE’s TPShell probe.  
2. **`ntoskrnl.exe` em‑backports** – implements/stubs 17 kernel functions ACE calls (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, …).  
3. **`NtDelayExecution` via QPC** – replaces relative waits with high‑resolution QueryPerformanceCounter busy‑wait.  
4. **Wintrust signature‑check bypass** – hides `winex11.drv`/`winewayland.drv` from ACE detection (removed later).

These were verified on **Linux** (Ubuntu 25.04, wine‑11.2‑staging) and are the basis for the macOS port.

---

## 3. Why macOS Is Harder Than Linux

### 3.1 Rosetta 2 Translation Layer
- CrossOver Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to ARM64.
- The **int3 hack** is guarded by `#ifdef __x86_64__` → it **only compiles into an x86_64 Wine** (the Rosetta‑translated build). A native arm64 CrossOver would lose it.
- Rosetta mishandles self‑modifying code, DEP/execute faults, and exception delivery (Mach vs Windows signals).

### 3.2 ACE Kernel Driver Checks
- ACE ships a real Windows kernel driver `ACE-BASE.sys` (CVE‑2024‑22830). Stock Wine cannot load a real kernel driver.
- Endfield’s live ACE runs in a **user‑mode‑capable path**, but still calls into `ntoskrnl.exe` kernel APIs that Wine leaves unimplemented.
- New **ACE‑CORE** drivers (v1.0.2202.6217) perform kernel‑image integrity checks (`MmGetVirtualForPhysical`, IDT entry `KiPageFault`, PE fields) that **fail on macOS**.

### 3.3 Exception Dispatch Loop (Stage‑1 Protector Failure)
- Inside `EndfieldBase.dll` (TenProtect “tpshell”), VMProtect triggers execute‑faults (`c0000005`), drives control flow through SEH, and jumps to constant address `0x6CD268`.
- Under Rosetta/Wine, this becomes a **collided‑unwind → stack overflow** loop, aborting before ACE even starts.
- This is **not** a generic Wine bug; it matches known VMProtect/TenProtect patterns (WineHQ Bug 45083, CVE‑2024‑22830).

---

## 4. Solution Approach

A **minimal 64‑bit‑only Wine** built under Rosetta 2 is created, then **three core modules** are surgically swapped into a copy of CrossOver:

| Module | Location (in CrossOver) | Purpose |
|--------|------------------------|---------|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em‑backports (ACE driver stubs) |

After swapping, a **bottle** (`Arknights Endfield`, Windows 11 64‑bit, D3DMetal + DLSS + MSync) is created and installed via the **Gryphline launcher** with the flag **`-force-d3d11`** (DirectX 11).

### 4.1 Building the Patched Wine