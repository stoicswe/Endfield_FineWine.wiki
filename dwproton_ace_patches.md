# dw-proton ACE Patches

## Overview

**Arknights: Endfield** uses **ACE (Anti-Cheat Expert)** — Tencent's rebrand of TenProtect ("TP") — to secure the game. ACE consists of:

- A **Windows kernel driver** (`ACE-BASE.sys` / `ACE-CORE*.sys`)
- **User-mode components** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`)
- A **protector/anti-tamper layer** (`EndfieldBase.dll` — VMProtect/TenProtect "tpshell")

Under Wine/CrossOver, a real Windows kernel driver cannot load. The **dw-proton (Dawn Winery)** project solved this on Linux by porting a set of Wine patches that satisfy ACE's init path. This page explains how those patches work, what each one does, and how they're integrated into Endfield_FineWine.

> **Bottom line:** These patches do **not** bypass or disable anti-cheat. They make Wine look enough like Windows for ACE's *own* init path to proceed — the same compatibility-work category as Valve's Proton on Linux.

---

## The Problem: Why ACE Blocks Wine

ACE's init sequence has three chokepoints that stock Wine fails:

| # | Chokepoint | What ACE does | Why Wine fails |
|---|---|---|---|
| 1 | **Dispatcher probing** (tpshell) | Resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them and probe the environment | Wine's dispatchers differ from Windows in address *and prologue bytes*; tpshell computes a bad branch target → crash |
| 2 | **Kernel API calls** (`ntoskrnl.exe`) | ACE's driver calls ~25 NT kernel functions (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, etc.) | Stock Wine leaves these unimplemented → `unimplemented function ... aborting` |
| 3 | **Timing checks** | ACE is timing-sensitive; relative sleep waits must be precise | Wine's default `NtDelayExecution` uses coarse timing → ACE times out |

The dw-proton patches address all three. This repo ports them from dw-proton's Wine fork onto CrossOver's Wine 11.0 base.

---

## Patch Set 1: The int3 Dispatcher Spoof (`kernel32.dll`)

**File:** `dlls/kernel32/module.c`  
**Origin:** dw-proton (Ziia Shi / NelloKudo)  
**Arch guard:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build

### What it does

When `Endfield.exe` (or `EM-Win64-Shipping.exe`) calls `GetProcAddress` for either `KiUserApcDispatcher` or `KiUserCallbackDispatcher`, the patch returns a naked **`int3` stub** (four `0xCC` breakpoint bytes) instead of Wine's real dispatcher address.

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function, "KiUserApcDispatcher") == 0 ||
     strcmp(function, "KiUserCallbackDispatcher") == 0))
{
    FIXME("HACK: returning int3 stub instead of %s\n", function);
    return (FARPROC)&int3_stub;
}

# endif

```bash

### Why this works

The tpshell protector reads these dispatcher addresses and computes a branch target from their contents. Under Wine, the dispatchers have different prologue bytes than on real Windows, so tpshell derives a **wrong constant target** — on macOS, this is `0x6CD268`, which is unmapped, causing an execute-fault → collided-unwind loop → stack overflow.

Returning an `int3` stub short-circuits that computation. The protector's own SEH handler catches the `int3` (it expects to catch breakpoints) and proceeds normally.

### Gate conditions

The hack is gated to only fire for the Endfield process, with an env-var override:

```c
static BOOL needs_int3_hack(void)
{
    // Matches: Endfield.exe, EM-Win64-Shipping.exe
    // Or: PROTON_ENABLE_INT3_HACK=1
}
```text

On macOS/CrossOver, the process name gate should match `Endfield.exe` directly. The env override is available as a safety net.

---

## Patch Set 2: `ntoskrnl.exe` Em-Backports (`ntoskrnl.exe`)

**File:** `dlls/ntoskrnl.exe/` (`.c`, `.spec`, `_private.h`, `sync.c`)  
**Origin:** Etaash Mathamsetty (dw-proton)  
**Arch:** Portable C — works on both x86_64 and arm64

ACE's kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) calls NT kernel functions that stock Wine leaves unimplemented. When Wine's loader can't find an export, it returns a stub pointer at `0xF600xx` — if ACE inspects or calls that pointer, it crashes.

The em-backports implement (or semi-stub) each missing function so ACE gets valid return values.

### The 17 core backports

| # | Function | Implementation | Purpose |
|---|---|---|---|
| 1 | `KeAcquireGuardedMutex` | implement | ACE's driver synchronizes via guarded mutexes |
| 2 | `KeReleaseGuardedMutex` | implement | Matching release |
| 3 | `PsGetProcessSessionId` | implement | Session/process metadata ACE reads |
| 4 | `PsGetProcessCreateTimeQuadPart` | implement | Process creation timing |
| 5 | `PsGetThreadProcess` | implement | Thread→process lookup |
| 6 | `KeRegisterBugCheckCallback` | stub | Bug-check callback registration |
| 7 | `KeRegisterBugCheckReasonCallback` | stub | Reason-specific bug-check callback |
| 8 | `KeDeregisterBugCheckReasonCallback` | stub | Cleanup |
| 9 | `MmGetVirtualForPhysical` | semi-stub | Physical→virtual address translation |
| 10 | `PsGetProcessImageFileName` | implement | Process image name (the WineHQ 59411 blocker) |
| 11 | `SeLocateProcessImageName` | implement | Process image location |
| 12 | `PsReferencePrimaryToken` | implement | Process token reference |
| 13 | `PsGetContextThread` | implement | Thread context retrieval |
| 14 | `create_process_object` fix | fix | Process creation path (most likely to conflict with CrossOver's tree) |
| 15 | `SeLocateProcessImageName` follow-up | fix | Correction to #11 |
| 16 | `KeCapturePersistentThreadState` | stub | Persistent thread state capture |
| 17 | `MmGetPhysicalMemoryRanges` | implement | Physical memory layout enumeration |

### The ACE-CORE additions (7 new imports)

When Endfield updated from `ACE-BASE.sys` to `ACE-CORE*.sys` (late 2026), seven new `ntoskrnl.exe` imports appeared. These are implemented in `patches/stage2-dwproton/ace-core/`:

| Export | Implementation |
|---|---|
| `PsGetCurrentThreadTeb` | `return NtCurrentTeb();` |
| `KeIpiGenericCall` | Synchronous fallback `fn(ctx)` (real cross-CPU IPI is `#if 0`) |
| `KeTryToAcquireGuardedMutex` | Non-blocking acquire via `InterlockedCompareExchange` |
| `KeSetSystemGroupAffinityThread` | Query/set via `NtQuery/SetInformationThread` |
| `KeRevertToUserGroupAffinityThread` | Save/restore previous affinity |
| `KeGetProcessorNumberFromIndex` | Validates against `KeQueryActiveProcessorCountEx` |
| `ObDereferenceObjectDeferDelete` | `ObDereferenceObject(obj)` (defer-to-worker is an optimization) |

> ⚠️ **Important caveat:** Implementing the seven exports alone is **not sufficient** to pass ACE-CORE. The new driver performs kernel-image integrity checks (signature-scan `MmGetVirtualForPhysical`, parse `ntoskrnl.exe`, read `KeServiceDescriptorTableShadow`, read IDT `KiPageFault`) and deliberately bugchecks (`0x65636157` = "Wace") when they fail. Additional patches from the downstream `mary-ext/crossover-wine-endfield` fork are required — see the [ACE-CORE regression](project-information/14-ace-core-regression.md) page.

---

## Patch Set 3: `NtDelayExecution` QPC Timing (`ntdll.so`)

**File:** `dlls/ntdll/unix/sync.c`  
**Origin:** Etaash Mathamsetty (dw-proton)  
**Arch:** Portable C

### What it does

Replaces relative (negative-timeout) waits in `NtDelayExecution` with high-resolution **QueryPerformanceCounter (QPC)** spin loops:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

### Why ACE needs this

ACE performs timing checks sensitive to sleep granularity. The default Wine implementation uses `clock_nanosleep` or equivalent, which under Rosetta 2 + CrossOver MSync may have enough jitter to trip ACE's timeouts. The QPC-based busy-wait provides microsecond-precise timing that matches what ACE expects on native Windows.

### macOS caveat

This was validated on Linux x86_64. Under Rosetta 2 (x86_64 → arm64 translation), QPC resolution and `select()` behavior may differ. If ACE intermittently fails on timing, this is the first patch to investigate.

---

## How the Patches Are Applied

### Patch inventory

The patches live in `patches/` and are applied during the build:

```python
patches/
├── stage1-macos/              # Our Rosetta 2 fixes (0F 1F NOP-skip, privileged instr)
├── stage2-dwproton/
│   ├── em-backports/          # 17 ntoskrnl.exe implementations
│   ├── misc/                  # int3 spoof, NtDelayExecution QPC, wdfldr stubs
│   └── ace-core/              # ACE-CORE driver support (7 new imports + DriverInit fix)
└── moltenvk/                  # Patched MoltenVK for Vulkan renderer
```python

### Build order

```bash
./scripts/build-wine.sh all

# Internally:

# 1. deps       → Homebrew packages (bison, mingw-w64, meson, ...)

# 2. fetch      → Download CrossOver 26.3 Wine source (~142 MB)

# 3. apply      → git apply all patches in order:

# stage2-dwproton/em-backports/

# stage2-dwproton/misc/

# stage2-dwproton/ace-core/

# stage1-macos/

# 4. configure  → 64-bit-only, under arch -x86_64 (Rosetta host)

# 5. build      → make -j

```yaml

### Module swap into CrossOver

Only **three core modules** are swapped into the stock CrossOver app — everything else (graphics, fonts, TLS) stays CodeWeavers' original:

| Module | CrossOver path | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + `NtDelayExecution` QPC |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backports + 7 ACE-CORE imports |

Plus, for ACE-CORE support, two additional modules:

| Module | Contains |
|---|---|
| `lsass.exe` | Stub required by ACE-CORE's process-list scan |
| `wineserver` | Token/directory kernel object support |

The swap is automated by `scripts/swap-into-crossover.sh`, which also handles:
- `@loader_path/../../../lib64` rpath injection into `ntdll.so` (so `cxcompatdb.so` can load D3DMetal)
- Bundle identifier change (`com.codeweavers.CrossOvEF`) and launcher seed patching
- Ad-hoc code-signing and quarantine removal

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

A critical detail that's easy to miss: CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves `@rpath` dependencies through the **calling image's** `LC_RPATH`. Our minimal build's `ntdll.so` only carried `@loader_path/`, so `cxcompatdb.so` silently failed to load → no graphics backend applied → d3d11 fell through to wined3d → `80004005` device creation failure.

**Fix** (automated in `swap-into-crossover.sh`):

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## What These Patches Do NOT Do

| Not covered | Why |
|---|---|
| **Bypass anti-cheat** | ACE still runs; the patches only satisfy its init path |
| **Hide Wine exports** (`HideWineExports`) | dw-proton doesn't carry this; on Linux, ACE tolerates Wine's telltale exports. Whether macOS needs it is empirical — try it free via `wine reg add` before rebuilding. |
| **Graphics translation** | D3DMetal/DXMT/DXVK are separate from the ACE patches |
| **The `ACE-CORE` "Tace" bugcheck (`0x65636154`)** | A residual watchdog that fires ~1s after init; harmless for gameplay (user-mode ACE path stays connected) but the kernel component isn't actually running |

---

## Related Documentation

| Page | What it covers |
|---|---|
| [How It Works — Overview](how-it-works.md) | The full architecture: Rosetta fixes, ACE port, graphics pipeline |
| [Rosetta 2 Bug Fixes](how-it-works-rosetta-fixes.md) | The two novel `signal_x86_64.c` discoveries |
| [Graphics & Performance](graphics-performance.md) | D3DMetal, DXMT, DXVK, GPTK4, MoltenVK |
| [ACE-CORE Regression](project-information/14-ace-core-regression.md) | The late-2026 driver change and the additional patches |
| [dw-proton Patch Inventory](project-information/02-dwproton-ace-patches.md) | Full patch-level detail (files, functions, code shape) |
| [Installation](installation.md) | Building, swapping, bottle setup, launching |
| [Troubleshooting](troubleshooting.md)
