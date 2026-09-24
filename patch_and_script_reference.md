# Patch & Script Reference

> A consolidated reference for every patch, script, and tool in the Endfield_FineWine project. For the engineering narrative of *why* each patch exists and how they were discovered, see [13-working-solution.md](13-working-solution.md), [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md), and [12-stage1-protector-fault.md](12-stage1-protector-fault.md). For usage instructions, see [installation.md](installation.md).

---

## Table of Contents

- [Overview](#overview)
- [Patch Reference](#patch-reference)
  - [Stage 1 — macOS Rosetta Fixes](#stage-1--macos-rosetta-fixes)
  - [Stage 2 — dw-proton ACE Patches](#stage-2--dwproton-ace-patches)
  - [Build Fix](#build-fix)
  - [Patch Application Order](#patch-application-order)
- [Script Reference](#script-reference)
  - [Build Scripts](#build-scripts)
  - [Deploy Scripts](#deploy-scripts)
  - [Bottle & Launch Scripts](#bottle--launch-scripts)
  - [Utility & Debug Scripts](#utility--debug-scripts)
- [Patcher App (FineWine Patcher.app)](#patcher-app-finewine-patcherapp)
- [File Layout](#file-layout)
- [Licensing](#licensing)

---

## Overview

The project consists of **two layers of patches** applied to CrossOver 26.3's Wine (Wine 11.0) source, plus a set of **shell scripts** that automate building, deploying, and running the patched Wine. The patches fall into two categories:

| Layer | Purpose | Scope |
|---|---|---|
| **Stage 1** (`stage1-macos/`) | Fix macOS-specific Rosetta 2 bugs that prevent the VMProtect/TenProtect protector from running | macOS-only; general CrossOver-on-Apple-Silicon bugs |
| **Stage 2** (`stage2-dwproton/`) | Port the dw-proton ACE anti-cheat bypass patches from Linux Proton | Cross-platform; originally for Linux, adapted for CrossOver |

The scripts orchestrate the full pipeline: fetch CrossOver source → apply patches → build → swap into CrossOver → create the game bottle → launch.

---

## Patch Reference

### Stage 1 — macOS Rosetta Fixes

> **Location:** `patches/stage1-macos/`
> **Applied to:** `dlls/ntdll/unix/signal_x86_64.c`
> **Target:** CrossOver 26.3's Wine 11.0 (`build/wine-src`)
> **Status:** ✅ Verified working (2026-07-14)

These two fixes address **Rosetta 2 bugs** in how it delivers CPU faults for x86 instructions. They are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

#### Fix 1: `0F 1F` NOP-skip

**Problem:** Rosetta 2 raises an illegal-instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION`, `c000001d`) on a plain multi-byte NOP (`0F 1F /0`, e.g. `nop ecx`). Wine's existing `handle_cet_nop` function skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on, but has **no case for `0F 1F`**.

**Impact:** VMProtect/TenProtect emits `0F 1F` NOPs pervasively (23,227+ per launch). Each one Rosetta rejects, causing the protector's SEH handler to enter a collided-unwind loop → stack overflow → game relaunches indefinitely.

**Fix:** Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
// In dlls/ntdll/unix/signal_x86_64.c, handle_cet_nop():
// Add case 0x1F to the existing switch statement:
case 0x1F:  // multi-byte NOP (0F 1F /0..7) — Rosetta wrongly faults on these
{
    unsigned char *ip = (unsigned char *)addr;
    // Decode modrm to determine NOP length
    unsigned char modrm = ip[2];
    int nop_len = 3; // base: 0F 1F xx
    if (modrm >= 0x40) nop_len += 1; // SIB byte
    if ((modrm & 0x7f) >= 0x80 || (modrm & 0x7f) == 0x05) nop_len += 4; // displacement
    rip += nop_len;
    break;
}
```html

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

#### Fix 2: Privileged instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION`

**Problem:** ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On Linux this generates a `#GP` fault → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH expects. Under Rosetta 2, the same instruction arrives as an *invalid-opcode* fault, so Wine reports `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE fails with driver-error-13.

**Fix:** On the Rosetta path, call Wine's existing `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux behavior).

```c
// In the TRAP_x86_PRIVINFLT case of segv_handler():
// After the existing handle_cet_nop check, add:
if (is_privileged_instr(addr)) {
    // Rosetta mis-classifies privileged instructions as illegal opcode.
    // Match Linux behavior: deliver PRIV_INSTRUCTION, not ILLEGAL_INSTRUCTION.
    *pStatus = EXCEPTION_PRIV_INSTRUCTION;
    return STATUS_SUCCESS;
}
```text

**Result:** ACE's driver check passes. The game proceeds past the anti-cheat initialization.

#### Optional Debug Line

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

### Stage 2 — dw-proton ACE Patches

> **Location:** `patches/stage2-dwproton/`
> **Origin:** [dw-proton](https://dawn.wine/dawn-winery/dwproton) (Dawn Winery), commit `b816be489049a10453b470c6a12dcf552ea41773`
> **Wine fork:** `dawn.wine/dawn-winery/wine-dwproton.git`, branch `base`, release `11.0-7`
> **License:** LGPL-2.1-or-later (Wine's license) — these are modifications to Wine

These patches make Endfield launch on Linux by defeating ACE's anti-cheat and implementing missing kernel functions. They are ported here for CrossOver on macOS.

#### Patch Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

**Author:** Etaash Mathamsetty. Plain portable C, no arch guards. These satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented.

All 18 confirmed present in `ntoskrnl.exe.spec`:

| # | Function | Status |
|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement |
| 0002 | `KeReleaseGuardedMutex` | implement |
| 0003 | `PsGetProcessSessionId` | implement |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement |
| 0005 | `PsGetThreadProcess` | implement |
| 0006 | `KeRegisterBugCheckCallback` | stub |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub |
| 0009 | `MmGetVirtualForPhysical` | semi-stub |
| 0010 | `PsGetProcessImageFileName` | implement |
| 0011 | `SeLocateProcessImageName` | implement |
| 0012 | `PsReferencePrimaryToken` | implement |
| 0013 | `PsGetContextThread` | implement |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

> **Note:** `create_process_object` (0014) is the *only* process-creation patch and is the one most likely to conflict with CrossOver's tree.

#### Patch Family 2 — `misc-dw` (the HACKs)

Mixed authors. Larger than earlier drafts stated — not just the int3 hack + `NtDelayExecution`.

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | HACK `kernelbase` delay return for `VersionService.exe` | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

#### The int3-stub hack (verbatim, current `11.0-7`) ⭐

The single most Endfield-specific and most arch-fragile fix. In `dlls/kernel32/module.c`:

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
static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

**Mechanism:**
