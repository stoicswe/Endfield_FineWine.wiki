# Patch and Script Reference

This page documents every patch applied to CrossOver's Wine and every script that builds, deploys, and operates the FineWine patched CrossOver. It is the engineering reference for the **How It Works** section — the user-facing guides ([installation.md](installation.md), [graphics-performance.md](graphics-performance.md), [troubleshooting.md](troubleshooting.md)) tell you *what to do*; this page tells you *what is happening*.

---

## Overview

The patched CrossOver is produced by a pipeline with four stages:

```text
source (CrossOver 26.3 Wine 11.0)
  → 1. apply patches  (git apply, ~31 patches across 5 families)
  → 2. build         (make, x86_64 under Rosetta 2)
  → 3. package       (copy the 3–5 patched modules into a staging area)
  → 4. swap          (deploy into a copy of CrossOver.app, re-seal, verify)
```

The **FineWine Patcher.app** GUI does all four stages automatically. The shell scripts below are the manual, auditable equivalent — and the app mirrors them step for step.

Everything in this page is reproducible from a clean checkout:

```bash
./scripts/build-wine.sh all          # 1+2: apply patches and build
./scripts/swap-into-crossover.sh     # 3+4: package and deploy
./scripts/create-bottle.sh           # create the game bottle
```

---

## Patch inventory

Patches live in [`patches/`](../patches/README.md), organized by target Wine version and stage. The current tree targets **CrossOver 26.3 / Wine 11.0** (x86_64, Rosetta 2). Each patch is a unified diff; the series applies cleanly with `git apply` in the order shown.

### Stage 1 — macOS / Rosetta fixes (`patches/x64/stage1-macos/`)

These are the **novel discoveries** — bugs in how Rosetta 2 delivers CPU faults for x86_64 instructions on Apple Silicon. They live in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case).

| Patch | What it fixes | Mechanism |
|---|---|---|
| `0000-...` | **Rosetta faults on a plain multi-byte NOP** (`0F 1F`). VMProtect/TenProtect emits hundreds of thousands of these; Rosetta raises `EXC_BAD_INSTRUCTION` on some forms, triggering an infinite SEH recursive fault loop and stack overflow before the game loads. | Adds a `case 0x1F` to `handle_cet_nop` that decodes the NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. The NOP has zero side effects, so skipping is semantically exact. |
| `0001-...` | **Rosetta mis-classifies a privileged instruction** (`mov reg, cr3`). ACE's kernel driver reads `CR3` as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE expects. Under Rosetta it arrives as an *invalid opcode* fault → Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE failed with "driver error 13". | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |

Both are general CrossOver-on-Apple-Silicon bugs (they affect any VMProtect/TenProtect/kernel-anti-cheat title) and are worth upstreaming to CodeWeavers (WineHQ bug 45083 is the reference).

### Stage 2 — dw-proton ACE patches (`patches/x64/stage2-dwproton/`)

Ported from Linux's [dw-proton](https://dawn.wine/) (Dawn Winery), which solved ACE anti-cheat execution under Proton. These patches were rebased onto CrossOver's Wine 11.0 tree.

#### `misc/` — the two dispatcher and timing fixes

| Patch | What it fixes | Mechanism |
|---|---|---|
| `0002` (int3 spoof) | **tpshell / VMProtect dispatcher probe.** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to hook them and detect the environment. | In `dlls/kernel32/module.c` `get_proc_address()`, when the process is `Endfield.exe` (or `EM-Win64-Shipping.exe`) or `PROTON_ENABLE_INT3_HACK=1`, return a naked 4×`int3` (`0xCC`) stub instead of the real dispatcher address. The protector's SEH catches the breakpoint and proceeds. **Guarded by `#ifdef __x86_64__`** — only compiles into an x86_64 Wine build. |
| `0003` (int3 gate) | Limits the int3 spoof to the named processes and env override. | `needs_int3_hack()` caches the decision; matches `Endfield.exe` or `EM-Win64-Shipping.exe` via `wcsicmp`, plus the env var. |
| `0004` (QPC timing) | **ACE timing sensitivity.** Relative (negative) waits computed via `NtQueryPerformanceCounter` instead of `NtQuerySystemTime`. | In `dlls/ntdll/unix/sync.c`, the negative-timeout branch spins on `select()` until QPC reaches the target. Commit message: *"Some applications are very timing sensitive."* |

#### `em-backports/` — ntoskrnl kernel functions

ACE communicates with its kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Stock Wine leaves these unimplemented, causing the documented "unimplemented function in ntoskrnl.exe" abort.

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
| 0014 | `create_process_object` fix | fix in `dlls/ntoskrnl.exe/ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

`create_process_object` (0014) is the only process-creation patch — there is no wineserver patch — and is the one most likely to conflict with a future rebase.

#### `ace-core/` — the ACE-CORE regression fixes (Oct 2026)

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new hardened `ACE-CORE*.sys` driver that deliberately bugchecks during `DriverEntry`. These patches are ported from the downstream [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield) fork.

| # | What it fixes |
|---|---|
| `0001` | Implement the 7 new ntoskrnl exports the CORE driver imports: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete`. Necessary plumbing — but **not sufficient** on its own. |
| `0002` | Update the driver security cookie once relocation has happened. |
| `0003` | **`KeBugCheckEx 0x65636157` ("Wace")** — the `DriverInit` return-address kernel-bits test. Sets bits 48–63 of the return address so ACE's "invoked by the kernel?" check passes. Also patches `instr.c` (`vectored_handler` kernel-bit `Rip` fixup). |
| `0004` | `MmCopyMemory` export (stub) + `MM_COPY_ADDRESS` in `wdm.h`. |
| `0005` | `DriverExtension->ServiceKeyName` must be the bare service name, not the full registry path. |
| `0006` | Real `PsGetProcessExitStatus` (was a `@ stub`). |
| `0007` | **`lsass.exe` requirement.** ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one. Adds `programs/lsass` + starts it from `wineboot`; ships `lsass.exe` + a patched `wineboot.exe`. |
| `0008`–`0009` | Kernel objects for **tokens** and **directories** — the `wineserver` must be shipped for these to take effect. |
| `0010` | **MDL/section-view implementations** (`MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, etc.) + `dwproton/0007` (keep section views mapped while a locked MDL uses them). Fixes the NULL-deref that produced the "exception in the security component" dialog. |
| `0011` | Parity stubs: `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption`. |
| `0012` | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` — hardening for other ACE builds. |
| `0013` | Align em-backports to current upstream (cosmetic correctness). |
| `0014` | `NsiCancelChangeNotification` waits for the cancelled request to complete — fixes the adapter-list crash (`GetAdaptersAddresses`). |
| `0015`–`0017` | `ObRegisterCallbacks` dispatch + `IoThreadToProcess` + process/thread notify routines. **Negative** — the `Tace` watchdog is not callback-driven. Kept as correctness improvements. |

The `Tace` bug check (`KeBugCheckEx 0x65636154`) remains a cosmetic kernel-component watchdog timeout: the user-mode ACE path keeps the game fully playable.

### Stage 1 (ARM) — CrossOver ARM patches (`patches/ARM/`)

For the experimental native-arm64 CrossOver build (preview 20261111, Wine 11.21). See [19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md).

| Patch | What it fixes |
|---|---|
| `misc/0008`–`0011` | General ARM fixes. |
| `stage1-macos/0000`, `0008`, `0011`, `0013` | macOS-specific ARM fixes. |
| `ace-core/0003`–`0006`, `0015` | ACE-CORE patches for ARM. |
| `stage1-macos/0010` | `wdfldr.sys` stub for the ARM64 ACE drivers. |
| `stage1-macos/0011` | Value names with trailing nulls. |
| `stage1-macos/0012` | Import stubs + `PsGetProcessPeb`. |
| `stage1-macos/0013` | Reads of the kernel-mode shared page. |
| `stage1-macos/0014` | `KeCapturePersistentThreadState` + the adapter-list crash fix (`NsiCancelChangeNotification`). |

The ARM build also carries `ArmNtdllFix` — a table of known CrossOver ARM builds with their stock/fixed hashes and the byte-level edits for the `RtlIsEcCode` bounds check and the `RtlWalkFrameChain` `!func` check.

### Runtime patches (`patches/runtime/`)

Applied to the FineWine standalone runtime (upstream Wine 11.21, arm64 + ARM64X). See [20-finewine-runtime-spike.md](project-information/20-finewine-runtime-spike.md).

| Patch | What it does |
|---|---|
| `0001` | MSync on Wine 11.21. |
| `0002` | **x18 and low memory** — `NtCurrentTeb()` reads the TEB from thread-specific data slot 6; the shared data page moves from `0x7ffe0000` to `0x17ffe0000`. Lets upstream Wine start on a stock Mac without the `com.apple.developer.cross-architecture-support` entitlement. |
| `0003` | **Writable and executable pages** — maps a page writable and switches it between writable and executable from the fault handler. Needed for FEX's translation cache and generated code. |
| `0004` | Reads of `0x7ffe0000` by x64 programs (FEX turns them into plain loads). |
| `0005` | x18 repair in the fault handler for third-party ARM64 code. |
| `0006` | DLL path order for DXMT. |
| `0007` | Direct3D 12 works alongside DXMT (builds Wine's Claims a second time as `winedxgi.dll`). |
| `0008` | Apple GPU reported by both Direct3D layers. |
| `0011` | Game Mode loader (the `FineWine Game.app` bundle). |
| `0012` | Full-screen presentation + Metal HUD menu. |
| `0013` | `<prefix>/.finewine-alive` marker so `lsof` can trace a Wine process to its prefix. |
| `0014` | 32-bit VC/DX runtime installer stand-in. |
| `0016` | Zero-pages for small deallocations. |
| `0029` | CJK font replacements. |
| `0031` | Thread-creation performance fix (the 420 s → 0.2 s `mach_vm_map` search). |
| `0033` | No "displays changed" event on every game activation. |
| `0034` | Memory log (`FINEWINE_MEMORY_TRACE`). |
| `0035` | ARM64EC code map — commit on first read. |

### MoltenVK patches (`patches/moltenvk/`)

| Patch | What it adds |
|---|---|
| `0001`–`0003` | Vulkan ray tracing: `VK_KHR_acceleration_structure`, `VK_KHR_ray_query`, `VK_KHR_ray_tracing_pipeline` (merged into one compute shader on the ray-query path). |
| `0004` | DLSS as MetalFX for Direct3D 12 and Vulkan, with frame generation. |

### DXMT patches (`patches/dxmt/`)

| Patch | What it does |
|---|---|
| `0001` | DXMT's Claims passes Direct3D 12 swap chains to Wine's `w