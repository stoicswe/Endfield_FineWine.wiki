# dwproton ACE Patches

> **Section:** How It Works · **Project:** Endfield_FineWine · **Status:** Implemented and verified
>
> This page documents the **dw-proton (Dawn Winery) ACE anti-cheat patches** that were ported to CrossOver's Wine to allow **Arknights: Endfield** to launch on Apple Silicon macOS. It covers what the patches are, how they work, how they were adapted for CrossOver, and how to build and deploy them.

---

## Table of Contents

1. [Overview](#overview)
2. [Why These Patches Are Needed](#why-these-patches-are-needed)
3. [Patch Inventory](#patch-inventory)
4. [Detailed Patch Analysis](#detailed-patch-analysis)
  - [The int3 Dispatcher Spoof](#the-int3-dispatcher-spoof)
  - [NtDelayExecution QPC Timing](#ntdelayexecution-qpc-timing)
  - [ntoskrnl.exe Em-Backports](#ntoskrnlexe-em-backports)
  - [Historical: Wintrust Signature Bypass](#historical-wintrust-signature-bypass)
5. [Architecture & Portability](#architecture--portability)
6. [Building & Applying the Patches](#building--applying-the-patches)
7. [Deployment into CrossOver](#deployment-into-crossover)
8. [Troubleshooting](#troubleshooting)
9. [Related Documentation](#related-documentation)

---

## Overview

**dw-proton** (also known as Dawn Winery) is a Proton fork focused on running gacha and anti-cheat-protected games on Linux. Its maintainers reverse-engineered Tencent's **ACE (Anti-Cheat Expert)** anti-cheat — a rebrand of TenProtect ("TP") — and produced a set of Wine patches that allow **Arknights: Endfield** to launch under Wine on Linux.

This project ports those same patches to **CrossOver's Wine 11.0** (the version bundled with CrossOver 26.3) so that Endfield can run on Apple Silicon macOS under Rosetta 2.

> **What this is not:** These patches do **not** bypass or disable ACE. They adjust the Wine environment so that ACE's own initialization and kernel-driver shim can run uninterrupted, exactly as dw-proton does on Linux. You still own the game and accept its Terms of Service risk.

---

## Why These Patches Are Needed

Endfield uses ACE, which consists of:

- A **Windows kernel driver** (`ACE-BASE.sys`, later `ACE-CORE*.sys`)
- **User-mode components** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`)
- A **protector layer** (VMProtect/TenProtect "tpshell" in `EndfieldBase.dll`)

Wine cannot load a real Windows kernel driver. Endfield is launchable because its live ACE can run in a **user-mode-capable path**, but that user-mode code still:

1. Calls into `ntoskrnl.exe` kernel APIs that stock Wine leaves unimplemented.
2. Probes the environment to detect Wine/virtualization.
3. Performs timing-sensitive checks that fail under translation.

The dw-proton patches address all three categories. Without them, Endfield aborts before reaching the login screen — CodeWeavers rates it *"Installs, Will Not Run."*

---

## Patch Inventory

The complete port consists of **8 files, ~394 lines**, split into two logical families:

| Family | Origin | Files | Purpose |
|--------|--------|-------|---------|
| **Stage 1 — macOS/Rosetta fixes** | Endfield_FineWine (novel) | `dlls/ntdll/unix/signal_x86_64.c` | Two Rosetta 2 signal-handling bug fixes (NOP skip + privileged instruction classification) |
| **Stage 2 — dw-proton port** | dw-proton / Dawn Winery | `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c`, `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}`, `dlls/win32u/vulkan.c` | int3 dispatcher spoof, QPC timing, 17 `ntoskrnl.exe` em-backports, build fix |

The patches live in the repository under:

- `patches/stage1-macos/` — the Rosetta fixes
- `patches/stage2-dwproton/` — the dw-proton set

See [patches/README.md](../patches/README.md) for the full patch inventory and licensing (LGPL-2.1-or-later).

---

## Detailed Patch Analysis

### The int3 Dispatcher Spoof

**File:** `dlls/kernel32/module.c`  
**Author:** Ziia Shi (original), NelloKudo (gating)  
**Architecture:** x86_64 only (`#ifdef __x86_64__`)

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks and detect the environment. Wine's real dispatchers differ from Windows in both address and prologue bytes, so the protector computes a wrong branch target and crashes.

The patch intercepts `GetProcAddress` for these two symbols and returns a naked `int3` (`0xCC`) stub instead:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/')))  name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```python

And in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```html

**Behavior:**
- The gate matches processes named `Endfield.exe` or `EM-Win64-Shipping.exe`.
- It can be force-enabled with `PROTON_ENABLE_INT3_HACK=1`.
- The stub satisfies the protector's hook without exposing real dispatcher addresses.

> **⚠️ macOS caveat:** This patch only compiles into an **x86_64** Wine build. A native arm64 CrossOver Wine would compile it out entirely. The DIY build path produces x86_64 Wine under Rosetta 2, so the guard is satisfied today.

---

### NtDelayExecution QPC Timing

**File:** `dlls/ntdll/unix/sync.c`  
**Author:** Etaash Mathamsetty

ACE performs timing checks sensitive to sleep granularity. Stock Wine implements relative waits (negative timeouts) using `NtQuerySystemTime`, which can be too coarse under translation. The patch replaces relative waits with high-resolution **QueryPerformanceCounter (QPC)** spin loops:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

**Commit message:** *"Some applications are very timing sensitive."*

> **⚠️ macOS concern:** Validated on Linux x86_64. Under Rosetta 2 + CrossOver MSync, timing may diverge. Monitor for intermittent ACE timeouts during extended play sessions.

---

### ntoskrnl.exe Em-Backports

**Files:** `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}`  
**Author:** Etaash Mathamsetty

ACE's driver (`ACE-BASE.sys`) expects standard NT kernel exports. Wine 11.0 leaves many unimplemented, causing `"unimplemented function ntoskrnl.exe.X, aborting"` errors. The patch backports **17 kernel routines**:

| # | Function | Implementation Type |
|---|----------|---------------------|
| 1 | `KeAcquireGuardedMutex` | Implement |
| 2 | `KeReleaseGuardedMutex` | Implement |
| 3 | `PsGetProcessSessionId` | Implement |
| 4 | `PsGetProcessCreateTimeQuadPart` | Implement |
| 5 | `PsGetThreadProcess` | Implement |
| 6 | `KeRegisterBugCheckCallback` | Stub |
| 7 | `KeRegisterBugCheckReasonCallback` | Stub |
| 8 | `KeDeregisterBugCheckReasonCallback` | Stub |
| 9 | `MmGetVirtualForPhysical` | Semi-stub |
| 10 | `PsGetProcessImageFileName` | Implement |
| 11 | `SeLocateProcessImageName` | Implement |
| 12 | `PsReferencePrimaryToken` | Implement |
| 13 | `PsGetContextThread` | Implement |
| 14 | `create_process_object` fix | Fix in `ntoskrnl.c` |
| 15 | `SeLocateProcessImageName` follow-up | Fix |
| 16 | `KeCapturePersistentThreadState` | Stub |
| 17 | `MmGetPhysicalMemoryRanges` | Implement |

Each export is added to `ntoskrnl.exe.spec` with `@ stdcall` declarations, and implementations live in `ntoskrnl.c` / `sync.c`.

> **Note:** `create_process_object` (patch 14) is the only process-creation patch and is the most likely to conflict with CrossOver's `winecx` tree. Verify clean application during the build step.

---

### Historical: Wintrust Signature Bypass

**Status:** Removed from dw-proton (was present in early `b816be489`)

This patch forced `err = 0` in `WINTRUST_DefaultVerify` when verifying `winex11.drv` or `winewayland.drv`, hiding Wine's graphics drivers from ACE signature checks.

- **macOS-irrelevant:** CrossOver uses `winemac.drv`, not `winex11.drv`/`winewayland.drv`.
- **Not carried forward:** dw-proton dropped it in release `11.0-7`. Do not attempt to port it.

---

## Architecture & Portability

| Patch | x86_64 under Rosetta 2 | Native arm64 CrossOver |
|-------|------------------------|------------------------|
| int3 dispatcher spoof | ✅ Compiles (`#ifdef __x86_64__`) | ❌ Compiles out entirely |
| NtDelayExecution QPC | ✅ Portable | ✅ Portable |
| ntoskrnl em-backports | ✅ Portable C | ✅ Portable C |
| wdfldr / misc stubs | ✅ Portable | ✅ Portable |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. This is compatible with the DIY FOSS build path but collides with CrossOver's native-arm64 direction (CrossOver 27 retires 32-bit bottles and Intel Macs; native arm64 is in progress).

---

## Building & Applying the Patches

### Prerequisites

| Requirement | Details |
|-------------|---------|
| Mac | Apple Silicon (M-series); Intel not supported |
| macOS | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | **26.3**, licensed, from codeweavers.com |
| Xcode CLT | `xcode-select --install` |
| Homebrew | [brew.sh](https://brew.sh) |
| Disk / time | ~5 GB; ~20–60 min build |

Install dependencies:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

### Step 1: Clone and Build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One-shot build: deps → fetch → apply patches → configure → build

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### Step 2: Verify Patch Application

Confirm the patches applied cleanly:

```bash
git diff --stat HEAD
```bash

You should see modifications to:
- `dlls/ntdll/unix/signal_x86_64.c`
- `dlls/kernel32/module.c`
- `dlls/ntdll/unix/sync.c`
- `dlls/ntoskrnl.exe/ntoskrnl.c`
- `dlls/ntoskrnl.exe/ntoskrnl.exe.spec`
- `dlls/ntoskrnl.exe/sync.c`
- `dlls/win32u/vulkan.c`

### Step 3: Build Output

The build produces a minimal 64-bit-only Wine tree under `build/wine-build64/`. Only three modules are needed for deployment:

| Module | Build Path | Responsibility |
|--------|------------|----------------|
| `ntdll.so` | `dlls/ntdll/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` | int3 dispatcher
