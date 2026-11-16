# dwproton_ace_patches — “ACE Anti‑Cheat Port” for Arknights: Endfield

**Location:** *How It Works* section of the **Endfield_FineWine** wiki  
**Page title:** `dwproton_ace_patches`  

---

## Table of Contents

1. [Overview](#overview)  
2. [Why This Exists](#why-this-exists)  
3. [Background & Motivation](#background--motivation)  
4. [Patch Families](#patch-families)  
5. [Detailed Patch Inventory](#detailed-patch-inventory)  
6. [Commit History & Versions](#commit-history--versions)  
7. [Porting to CrossOver (Build → Swap → Sign → Launch)](#porting-to-crossover)  
8. [Integrating Mod Chains (EFMI / Proxy `d3d11`)](#integrating-mod-chains)  
9. [Known Issues & Risks](#known-issues--risks)  
10. [References](#references)

---

## 1. Overview

`dwproton_ace_patches` is the collection of **Wine patches** that make **Arknights: Endfield** launch on Apple Silicon macOS through CrossOver’s Wine layer. They bridge two layers:

1. **VMProtect / TenProtect (“tpshell”) protector** inside `EndfieldBase.dll` (anti‑tamper VM protection).  
2. **ACE Anti‑Cheat Expert (ACE)** kernel driver (`ACE-BASE.sys`) and its user‑mode components.

Before these patches, Endfield was rated **“Installs, Will Not Run”** because macOS’s Rosetta 2 translation broke how the protector handles illegal instructions and how Windows’ kernel APIs are exposed. The patches restore the exact behavior that worked on Linux (via **dwproton**) while adapting it to CrossOver’s Wine 11.0 on x86_64 under Rosetta 2.

> ⚠️ These patches are **cosmetic compatibility work only**. They do **not** bypass anti‑cheat, nor modify game logic, nor circumvent DRM. Running the game in unsupported configurations may violate its Terms of Service. See the repository **LICENSE**.

---

## 2. Why This Exists

CrossOver ships a custom Wine built for macOS. On Apple Silicon, the whole 64‑bit process is translated by **Rosetta 2** (x86_64 → ARM64). Stock Wine does **not**:

- Implement the real `ntoskrnl.exe` kernel drivers that ACE calls.  
- Deliver Windows’ exception‑dispatch semantics correctly under Rosetta 2.  
- Provide the correct CPU fingerprint (CPUID brand string `VirtualApple`, missing AVX‑512).

The result is a fatal exception‑loop inside `EndfieldBase.dll` (the “tpshell” VMProtect/TenProtect runtime) before ACE even loads, followed by a hard‑coded execute‑fault at address `0x6CD268` that triggers a **collided unwind → stack overflow**. ACE never gets a chance to initialize.

The **dwproton** fork (Dawn Winery) solved exactly this on Linux with four “misc” patches plus em‑backports. Those same fixes were needed for macOS, but they had to be rebuilt for CrossOver’s Wine architecture. This repo contains the **minimal load‑bearing subset** ready to port.

---

## 3. Background & Motivation

| Item | Detail |
|------|--------|
| **Game** | *Arknights: Endfield* (Unity IL2CPP, Unity Engine version 2021.3.34f5) |
| **Target platform** | Apple Silicon Mac (M‑series); Intel not supported |
| **OS** | macOS 15 (Sequoia) or newer tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3 (licensed from CodeWeavers) |
| **Goal** | Run Endfield past the protector, pass ACE, render via Apple’s **D3DMetal**, reach login screen and playable gameplay |

The full engineering write‑up lives in **`[13-working-solution.md]`** and **`[10-milestone-1-results.md]`**. This page explains the **core patches**, their individual roles, and how to integrate them.

---

## 4. Patch Families

The patches are grouped into three families. Each is a mix of **C/C++ source changes** and **build‑time tooling tweaks**.

### 4.1 Em‑Backports (`ntoskrnl.exe`)

Etaash Mathamsetty implements/stubs 18 kernel functions required by ACE’s `ACE-CORE` driver. All marked **implement** except a few stubs.

| # | Function | Status |
|---|----------|--------|
| 0001 | `KeAcquireGuardedMutex` | ✅ implement |
| 0002 | `KeReleaseGuardedMutex` | ✅ implement |
| 0003 | `PsGetProcessSessionId` | ✅ implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | ✅ implement |
| 0005 | `PsGetThreadProcess` | ✅ implement |
| 0006 | `KeRegisterBugCheckCallback` | ❌ stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | ❌ stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | ❌ stub |
| 0009 | `MmGetVirtualForPhysical` | semi‑stub |
| 0010 | `PsGetProcessImageFileName` | ✅ implement |
| 0011 | `SeLocateProcessImageName` | ✅ implement |
| 0012 | `PsReferencePrimaryToken` | ✅ implement |
| 0013 | `PsGetContextThread` | ✅ implement |
| 0014 | `create_process_object` fix | ✅ fix |
| … | *(and others)* | see **[02-dwproton-ace-patches.md]**` |

These backports satisfy ACE’s kernel‑driver probes (`ACE-BASE.sys`). They are **not** just function implementations—they also handle memory‑tracking and thread callbacks.

### 4.2 Misc‑DW Hacks (General “Optimize Wine for Windows Games”)

A larger, mixed bag of hacks that improve performance and hide Wine traces. Highlights:

| # | Patch | Author | Purpose |
|---|-------|--------|---------|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag (portable) |
| 0002 | **int3‑stub spoof of `KiUserApcDispatcher` / `KiUserCallbackDispatcher`** | Ziia Shi | Defeat ACE dispatcher probe (`/* workaround for tpshell */` comment was removed in v1.0) |
| 0003 | Gate `needs_int3_hack()` (limit to `Endfield.exe` or `EM-Win64-Shipping.exe`) | NelloKudo | Only enable when needed |
| 0004 | `NtDelayExecution` via Q