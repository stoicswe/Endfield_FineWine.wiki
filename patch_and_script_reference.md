# Patch & Script Reference

This page is the definitive technical reference for the **patches** and **scripts** that make up the Endfield_FineWine project. It covers what each patch does, how the scripts work together, the build and deployment workflow, and troubleshooting for patch- and script-related issues.

> **Scope:** This reference covers the *tooling* (patches to Wine, build/deploy scripts, the Patcher.app GUI). It does **not** cover game installation, graphics tuning, or general troubleshooting — see [installation.md](installation.md), [graphics-performance.md](graphics-performance.md), and [troubleshooting.md](troubleshooting.md) for those topics.

---

## 1. Overview

Endfield_FineWine is not a standalone game or a modified CrossOver distribution. It is a set of:

1. **Patches** to CrossOver's Wine (LGPL-2.1-or-later) that fix Rosetta 2 signal handling and port the Linux dw-proton anti-cheat compatibility work.
2. **Scripts** (Bash/Swift) that build the patched Wine, swap the patched modules into a copy of CrossOver, re-sign the bundle, create the game bottle, and launch the game.
3. **Documentation** explaining the engineering behind each stage.

The project follows a **surgical module swap** model: instead of replacing the entire CrossOver application, only three core Wine modules are swapped into a copy of CrossOver 26.3:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## 2. Patch Reference

### 2.1 Patch Directory Layout

```python
patches/
├── README.md                          # Patch inventory + licensing (LGPL, dw-proton provenance)
├── stage1-macos/                      # Novel Rosetta 2 fixes (Endfield_FineWine authors)
│   └── 0001-signal-x86_64-nop-skip.patch
├── stage2-dwproton/                   # Ported from Linux dw-proton (Dawn Winery)
│   ├── misc/                          # int3 spoof, NtDelayExecution QPC, etc.
│   ├── em-backports/                  # ntoskrnl.exe kernel function implementations
│   └── ace-core/                      # ACE-CORE regression fixes (Oct 2026)
│       ├── 0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch
│       ├── 0002…0019                  # DriverInit return bits, lsass stub, MDL impls, etc.
└── moltenvk/                          # MoltenVK patches (optional, for Vulkan renderer)
```python

### 2.2 Stage 1: Rosetta 2 Fixes (`patches/stage1-macos/`)

These are **novel discoveries** specific to CrossOver on Apple Silicon. They fix bugs in how Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Patch: `signal_x86_64.c` — Multi-byte NOP Skip + Privileged Instruction Classification

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Bug 1 — Rosetta faults on `0F 1F` multi-byte NOPs**

VMProtect/TenProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware these are valid no-ops. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game loads.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

**Bug 2 — Rosetta mis-classifies `mov reg, cr3`**

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** VMProtect executes smoothly; ACE's anti-VM check passes completely.

---

### 2.3 Stage 2: dw-proton Port (`patches/stage2-dwproton/`)

These patches are ported from the Linux **[dw-proton / Dawn Winery](https://dawn.wine/)** project, which solved ACE anti-cheat execution under Proton.

#### Patch: `kernel32/module.c` — `KiUser*Dispatcher` int3 Spoof

**Purpose:** tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers.

**Mechanism:** The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub (`0xCC` × 4), satisfying the hook without exposing real dispatcher addresses.

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

**Gating:** Limited to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or force-enabled via `PROTON_ENABLE_INT3_HACK=1`.

> ⚠️ **Architecture note:** This patch is `#ifdef __x86_64__`-guarded. It only compiles into an x86_64 Wine build (the Rosetta-translated build used by this project). A native arm64 CrossOver build would compile it out entirely.

#### Patch: `ntdll/unix/sync.c` — `NtDelayExecution` via QPC Timing

**Purpose:** ACE performs timing checks sensitive to sleep granularity.

**Mechanism:** Replaces relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops using `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`, avoiding anti-cheat timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```javascript

#### Patch: `ntoskrnl.exe` — 17 Kernel Backports

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. The following functions are backported:

| # | Function | Status |
|---|----------|--------|
| 1 | `KeAcquireGuardedMutex` | implement |
| 2 | `KeReleaseGuardedMutex` | implement |
| 3 | `PsGetProcessSessionId` | implement |
| 4 | `PsGetProcessCreateTimeQuadPart` | implement |
| 5 | `PsGetThreadProcess` | implement |
| 6 | `KeRegisterBugCheckCallback` | stub |
| 7 | `KeRegisterBugCheckReasonCallback` | stub |
| 8 | `KeDeregisterBugCheckReasonCallback` | stub |
| 9 | `MmGetVirtualForPhysical` | semi-stub |
| 10 | `PsGetProcessImageFileName` | implement |
| 11 | `SeLocateProcessImageName` | implement |
| 12 | `PsReferencePrimaryToken` | implement |
| 13 | `PsGetContextThread` | implement |
| 14 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 15 | `SeLocateProcessImageName` follow-up fix | fix |
| 16 | `KeCapturePersistentThreadState` | stub |
| 17 | `MmGetPhysicalMemoryRanges` | implement |

---

### 2.4 ACE-CORE Regression Fixes (`patches/stage2-dwproton/ace-core/`)

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE<version>.sys` driver that aborts during `DriverEntry` with `KeBugCheckEx 0x65636157`. These patches address that regression.

| Patch | Downstream ID | What It Fixes |
|-------|--------------|---------------|
| `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | **`KeBugCheckEx 0x65636157`** — sets bits 48–63 of the `DriverInit` return address so ACE's "invoked by the kernel?" check passes. Also patches `instr.c` (`vectored_handler` kernel-bit `Rip` fixup). |
| `ace-core/0007` | `macos/0007` | ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one. Adds `programs/lsass` + starts it from `wineboot`. |
| `ace-core/0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` must be the bare service name, not the full registry path. |
| `ace-core/0004` | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` export (stub) + `MM_COPY_ADDRESS` in `wdm.h`. |
| `ace-core/0002` | `upstream/0006` | Update the driver security cookie once relocation has happened. |
| `ace-core/0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was a `@ stub`). |
| `ace-core/0010` | `dwproton/0007` (`84407729bf`) | Keep section views mapped while a locked MDL uses them. |
| `ace-core/0014` | `dwproton/0008` (`dac7007ad0`) | `PsGetContextThread` as a thunk around a helper. |
| `ace-core/0015` | — | Real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` with pre/post callback dispatch. |
| `ace-core/0016` | — | `IoThreadToProcess` (`PETHREAD → PEPROCESS`). |
| `ace-core/0017` | — | Real process/thread notify routines (`PsSetCreateProcessNotifyRoutineEx`, etc.). |
| `ace-core/0019` | — | User-mode load-image notifications (`PsSetLoadImageNotifyRoutineEx`). |
| `ace-core/0008` | `upstream/0024` | Token kernel object constructor for `wineserver`. |
| `ace-core/0009` | `upstream/0002` | Directory kernel object constructor for `wineserver`. |

> **Note:** The whole 31-patch series applies clean
