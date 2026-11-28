# linux_vs_macos_comparison

**Arknights: Endfield – Running on Linux (Proton/dwproton) vs. Apple Silicon macOS (CrossOver Wine)**  

---

## Table of Contents

1. [Introduction](#1-introduction)  
2. [Background](#2-background)  
3. [Linux (Proton / dwproton) – why it works](#3-linux-win-proton-dwproton--why-it-works)  
4. [macOS (CrossOver Wine) – the actual failure](#4-macos-crossover-wine--the-actual-failure)  
5. [Root Cause: Stage‑1 Protector Fault](#5-root-cause-stage-1-protector-fault)  
6. [Two Follow‑up Questions](#6-two-follow-up-questions)  
7. [Experiments & How to Reproduce](#7-experiments--how-to-reproduce)  
8. [Troubleshooting Tips](#8-troubleshooting-tips)  
9. [Related Documentation](#9-related-documentation)  

---

## 1. Introduction

Running **Arknights: Endfield** on Apple Silicon macOS through CodeWeavers’ CrossOver Wine has been “Installs, Will Not Run”. The project de‑risked this by porting the Linux‑side dw‑proton patches and building a custom x86_64 CrossOver Wine under Rosetta 2.  

This page documents the **Linux vs. macOS execution comparison**, i.e.:

- What went wrong on macOS (before ACE ever loaded).  
- Why the Linux patches did **not** solve it.  
- Where the remaining obstacle lives and how to verify/fix it.  

It is part of the *Project History* archive of **Endfield_FineWine**.

---

## 2. Background

### 2.1 The game

- **Title:** *Arknights: Endfield* (Gryphline/Hypergryph). Unity IL2CPP engine, version `2021.3.34f5`.  
- Previously rated **“Installs, Will Not Run”** on macOS because three independent layers blocked it:  
  1. **VMProtect / TenProtect (“tpshell”)** anti‑tamper base (`EndfieldBase.dll`).  
  2. **ACE Anti‑Cheat Expert** (`ACE-Base.sys`, `ACE-Service64.exe`).  
  3. Graphics translation pipeline (D3DMetal / DirectX 11 → Metal).  

### 2.2 Linux already works (via dw‑proton)

- Porting **dw‑proton** (Dawn Winery) made Endfield launch on Linux.  
- The critical commit is **`b816be489049a10453b470c6a12dcf552ea41773`** (four misc patches).  
- Patches cover:  
  - int3 dispatcher spoof (`kernel32/module.c`)  
  - `ntoskrnl.exe` em‑backports (17 kernel functions)  
  - `NtDelayExecution` via QueryPerformanceCounter (QPC)  
  - wintrust signature‑check bypass (later removed, irrelevant on macOS).  

### 2.3 macOS adds extra layers

- Apple’s Rosetta 2 translates x86_64→arm64.  
- Wine on macOS is an **x86_64 build translated by Rosetta 2**.  
- The whole stack involves **more surface area**: CPU/IDT/timing checks, memory layout, hardware TSO, etc.  
- As stated in the wiki: *“Why macOS is harder than Linux”* lists risks #1–#6, most of them unresolved.

---

## 3. Linux (Proton / dwproton) – why it works

| Step | Linux result |
|------|--------------|
| **ACE anti‑cheat** | Kernel driver `ACE-BASE.sys` loads normally. |
| **Graphics** | Vulkan/MoltenVK or DXMT work. |
| **Game starts** | Clean Wine “unimplemented function … aborting” → graceful exit. |

Key evidence: **WineHQ bug 59411** (Ubuntu 25.04, wine‑11.2‑staging) shows ACE’s kernel driver actually creating `\\Device\ACE-BASE` and DXVK/Vulkan initialising. This is exactly what dw‑proton’s commit `b816be489` fixes.

---

## 4. macOS (CrossOver Wine) – the actual failure

### 4.1 Failure sequence (captured 2026‑07‑14)

1. `EndfieldBase.dll` (the **tpshell** VMProtect/TenProtect base) runs heavy anti‑debug probes (`NtQueryInformationProcess` ProcessDebugPort, ProcessWow64Information, ProcessExecuteFlags…).  
2. From inside its own SEH unwind handler at `EndfieldBase.dll+0x4b02d0`, it **jumps to a hardcoded address `0x6CD268`** (an unmapped location).  
3. Executing at `0x6CD268` raises **EXECUTE‑ACCESS‑VIOLATION** (`c0000005`, `info[0]=8`).  
4. The protector’s SEH handler catches the fault, resumes the unwind, and **re‑inv