# The dw-proton ACE Patches

This page explains the **dw-proton (Dawn Winery) anti-cheat patch set** — the group of Wine
modifications that let *Arknights: Endfield*'s **ACE (Anti-Cheat Expert)** run under Wine, and
which form the core of what FineWine ports into CrossOver. If you want to understand *why* the game
launches at all under a patched CrossOver, this is the page to read.

> **Scope note.** This is compatibility work: the patches make Wine behave enough like Windows for
> ACE's own initialization path to proceed. They do **not** disable, bypass, or defeat the
> anti-cheat. See the [repository README's scope and ethics section](https://github.com/stoicswe/Endfield_FineWine#readme).

---

## Overview

On Linux, the [dw-proton / Dawn Winery](https://dawn.wine/) Proton fork is what makes Endfield
launch. GE-Proton's maintainer identified the enabling change as a single commit —
`b816be489049a10453b470c6a12dcf552ea41773`, described loosely as *"4 misc patches imported from
upstream wine."* FineWine ports that patch set (and its successors) onto CrossOver's Wine 11.0.

The patches fall into three practical groups:

| Group | What it does | Where it lives in the tree |
|---|---|---|
| **`em-backports`** | Implements/stubs the `ntoskrnl.exe` kernel exports ACE's driver probes | `dlls/ntoskrnl.exe/` |
| **`misc-dw` (the HACKs)** | The `KiUser*Dispatcher` int3 spoof and the `NtDelayExecution` QPC rework | `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c` |
| **wintrust bypass** *(historical)* | An old signature-check evasion — **removed upstream, macOS-irrelevant** | `dlls/wintrust/` (gone) |

The sections below cover each group, the exact code, and how the patches behave on Apple Silicon.

---

## Background: why ACE blocks the game

**ACE = Anti-Cheat Expert**, Tencent's anti-cheat — a rebrand of **TenProtect ("TP")**, renamed in
2021. That lineage matters: the original dw-proton patch that made Endfield launch once carried the
comment `/* workaround for tpshell */`, tying the fix directly to the TenProtect "TPShell" layer.

ACE ships a real Windows **kernel driver** (`ACE-BASE.sys`) plus a **user-mode** component
(`ACE-Base64.dll`, `ACE-Service64.exe`). Wine cannot load a real Windows kernel driver, so any ACE
title that *hard-requires* the `.sys` is a dead end. Endfield is launchable because its live ACE
takes a **user-mode-capable path** — but that user-mode code still:

1. calls into `ntoskrnl.exe` kernel APIs that stock Wine leaves **unimplemented**, and
2. resolves ntdll dispatcher entry points (`KiUserApcDispatcher`, `KiUserCallbackDispatcher`) to
   hook them / probe the environment.

The dw-proton patches address both. For the full picture of ACE's architecture, see
[01 — ACE Anti-Cheat & Endfield specifics](01-ace-anticheat-and-endfield.md).

---

## A structural finding: `patches/wine/` no longer exists

Older write-ups (and GE-Proton issue #433) reference a `patches/wine/` folder in dwproton. **That
folder was deleted between releases `11.0-1` and `11.0-2`.** The Wine patches were baked directly
as commits into a **submodule Wine fork**:

```text
Wine fork:      dawn.wine/dawn-winery/wine-dwproton.git   (branch: base)
Release 11.0-7: wine submodule pinned at e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6
```html

**Implication for anyone porting these patches:** diff the `wine-dwproton` `base` branch against
its upstream Wine base — do **not** look for `patches/wine/`. The file-based layout
(`0001-em-backports/`, `0002-misc-dw/`) shown below is from the last snapshot that still had it
(`10.0-26`); it is the cleanest representation, and every patch was confirmed still applied in
`11.0-7`.

> `dawn.wine` sits behind an Anubis proof-of-work wall for automated fetches. Accessible mirrors:
> `github.com/dawn-winery/dwproton-mirror`, `github.com/NelloKudo/wine-dwproton`, and
> `github.com/TomerGamerTV/dwproton` (historical `patches/wine/` tree).

---

## Patch family 1 — `em-backports` (`ntoskrnl.exe` implementations)

Author **Etaash Mathamsetty**. Plain portable C, **no arch guards**. These satisfy ACE's
kernel-driver probing of `ntoskrnl.exe` exports that stock Wine leaves unimplemented (the
documented *"unimplemented function in ntoskrnl.exe"* hang). All 18 were confirmed present in
`11.0-7`'s `ntoskrnl.exe.spec`.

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
| 0014 | **`create_process_object` fix** | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

**Notes for implementers:**

- `create_process_object` (0014) is the *only* process-creation patch — there is **no wineserver
  patch** in this family — and it is the one most likely to conflict with CrossOver's tree.
- A superset of extra functions (synchronization barriers, `KeIpiGenericCall`,
  `MmMapLockedPagesSpecifyCache`, `INT`-instruction emulation) lives in the companion
  [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl)
  project. If a build reveals an `ntoskrnl` function dw-proton doesn't cover, pull it from there.

---

## Patch family 2 — `misc-dw` (the HACKs)

Mixed authors. This is larger than "just the int3 hack + `NtDelayExecution`."

| # | Patch | Author | Purpose | Arch |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi (`mkrsym1`) | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | `win32u` fix `NtUserEnableMouseInPointer` | dw | mouse-in-pointer | portable |
| 0010 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0011 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0012 | HACK `winex11` skip some overlay windows | dw | overlay | X11-only (**macOS-irrelevant**) |

The two load-bearing macOS patches are **0002/0003** (the int3 spoof) and **0004** (the QPC
timing fix), detailed next.

---

## Patch A — the int3-stub dispatcher spoof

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
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env,
