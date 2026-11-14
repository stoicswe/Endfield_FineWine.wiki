# dw-proton ACE Patches — How It Works

> **Section:** How It Works · **Page:** `dwproton_ace_patches` · **Project:** Endfield_FineWine
>
> This page documents the **dw-proton (Dawn Winery) Anti-Cheat Expert (ACE) patches** that make *Arknights: Endfield* launch under Wine/CrossOver on Apple Silicon. It is a patch-level inventory: what the patches are, where they live, what they change, and how they are ported into this project's `patches/x64/stage2-dwproton/` set.

---

## 1. Overview

**dw-proton** is the "gacha games" fork of Proton/Wine maintained by Dawn Winery. It carries the Wine patches that allow *Arknights: Endfield* to launch on Linux by satisfying ACE's kernel-driver probes and environment checks.

This project **ports** those patches to CrossOver's Wine 11.0 (CrossOver 26.3) so the game can run on Apple Silicon macOS under Rosetta 2.

> **What this page is not:** a user installation guide. For step-by-step setup, see [installation.md](../installation.md). For the architectural deep dive (Rosetta fixes, module swap, graphics pipeline), see [technical.md](../technical.md).

---

## 2. What dw-proton Solves for Endfield

ACE (Anti-Cheat Expert, Tencent's rebrand of TenProtect/"TP") ships a real Windows kernel driver (`ACE-BASE.sys`) plus user-mode components. Wine cannot load a real Windows kernel driver, so Endfield is only launchable because its live ACE can run in a **user-mode-capable path**. That user-mode code still:

1. Calls Windows kernel APIs (`ntoskrnl.exe`) that stock Wine leaves unimplemented.
2. Probes the environment to detect Wine (dispatcher hooks, timing checks, signature verification).

dw-proton's patches address both problems:

| Problem | dw-proton fix | File |
|---|---|---|
| Missing `ntoskrnl.exe` exports | 17–18 kernel backports/stubs ("em-backports") | `dlls/ntoskrnl.exe/` |
| ACE dispatcher probe (`KiUser*Dispatcher`) | `int3` stub spoof via `GetProcAddress` | `dlls/kernel32/module.c` |
| ACE timing sensitivity | `NtDelayExecution` reimplemented with QPC | `dlls/ntdll/unix/sync.c` |
| (Historical) Wine graphics driver signature check | wintrust bypass — **removed** from current tree | `dlls/wintrust/wintrust_main.c` |

---

## 3. Structural Finding: `patches/wine/` No Longer Exists

Older documentation and GE-Proton issue references point to a `patches/wine/` folder in dw-proton. **That folder was deleted between releases `11.0-1` and `11.0-2`.**

The Wine patches are now baked directly as commits into a **submodule Wine fork**:

```text
Wine fork:      dawn.wine/dawn-winery/wine-dwproton.git   (branch: base)
Release 11.0-7: wine submodule pinned at commit e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
```text

**Implication for implementers:** to get the patches, diff the `wine-dwproton` `base` branch against its upstream Wine base. Do **not** look for `patches/wine/`.

The file-based layout below (`0001-em-backports/`, `0002-misc-dw/`) is from the last snapshot that still had it (`10.0-26`); it is the cleanest representation, and **every patch was confirmed still applied in `11.0-7`** (verified in `ntoskrnl.exe.spec`, `module.c`, `sync.c`, `wintrust_main.c`).

---

## 4. The Fix Commit

GE-Proton's maintainer identified the fix (issue #433) as dw-proton commit **`b816be489049a10453b470c6a12dcf552ea41773`** (author **NelloKudo**, 2026-01-26, "add more timing compatibility patches, re-organize folders").

Despite being loosely described as "just 4 misc patches imported from upstream wine," the commit actually:

- Added the **int3 spoof** patch
- Added the **int3 gate** patch
- Added the **`NtDelayExecution` QPC** patch
- Renamed the wintrust patch (`0003-dna/0018` → `0002-misc/0008`) and renamed the em-backports folder

The "4th patch" mystery from earlier drafts is resolved: it was the **wintrust signature-check bypass**, which has since been **removed** from the tree.

### Key Identifiers

```text
Fix commit:   b816be489049a10453b470c6a12dcf552ea41773  (NelloKudo, 2026-01-26)
Wine fork:    dawn.wine/dawn-winery/wine-dwproton.git   branch: base
Release pin:  11.0-7 → wine submodule e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
Env override: PROTON_ENABLE_INT3_HACK=1
Files:        dlls/kernel32/module.c        (int3 hack)
              dlls/ntdll/unix/sync.c        (NtDelayExecution QPC)
              dlls/ntoskrnl.exe/ntoskrnl.c  (create_process_object fix + em-backports)
              dlls/ntoskrnl.exe/ntoskrnl.exe.spec  (exports)
              dlls/wintrust/wintrust_main.c (historical wintrust bypass — now removed)
```text

Accessible mirrors (dawn.wine is Anubis-walled):
- `github.com/dawn-winery/dwproton-mirror`
- `github.com/NelloKudo/wine-dwproton`
- `github.com/TomerGamerTV/dwproton` (historical `patches/wine/` tree)

---

## 5. Patch Family 1 — em-backports (`ntoskrnl.exe` implementations)

**Author:** Etaash Mathamsetty. Plain portable C, **no arch guards**. These satisfy ACE's kernel-driver (`ace-base.sys`) probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented (the documented "unimplemented function in ntoskrnl.exe" hang). All 18 confirmed present in `11.0-7`'s `ntoskrnl.exe.spec`.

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
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) |
| 0014 | `create_process_object` fix | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

Some carry 2023-dated headers (backports of Etaash's older work); `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, and the `create_process_object` fixup are dated July 2025.

> **`create_process_object` (0014) is the *only* process-creation patch** — there is no wineserver patch — and is the one most likely to conflict with CrossOver's tree.

### Superset Menu

The related **`Etaash-mathamsetty/wine-ntoskrnl`** project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) not all of which are in dwproton. If milestone 1 reveals an `ntoskrnl` function dwproton doesn't cover, pull it from there.

---

## 6. Patch Family 2 — misc-dw (the HACKs)

**Mixed authors.** This is larger than earlier drafts stated — it is not just the int3 hack + `NtDelayExecution`.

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
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

Note the **`wdfldr.sys` stubs** (0005–0007) — the WDF loader is what a driver like `ace-base.sys` would bind against — and a **second process-gated timing HACK** (`VersionService.exe`, 0010), alongside the int3 gate. Both are worth watching if ACE stalls under CrossOver.

---

## 7. Patch A — the int3-stub Hack (verbatim, current `11.0-7`)

> ⭐ **The single most Endfield-specific and most arch-fragile fix.**

In `dlls/kernel32/module.c`:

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
        cache = ret
