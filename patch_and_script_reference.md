# Patch & Script Reference

Complete technical reference for all patches and scripts in the Endfield_FineWine project.

---

## Table of Contents

- [Patch Inventory](#patch-inventory)
  - [Stage 1: macOS/Rosetta Fixes (`patches/x64/stage1-macos/`)](#stage-1-macosrosetta-fixes-patchesx64stage1-macos)
  - [Stage 2: dw-proton Anti-Cheat Port (`patches/x64/stage2-dwproton/`)](#stage-2-dw-proton-anti-cheat-port-patchesx64stage2-dwproton)
  - [ACE-CORE Regression Fixes (`patches/x64/stage2-dwproton/ace-core/`)](#ace-core-regression-fixes-patchesx64stage2-dwprotonace-core)
  - [MoltenVK Patches (`patches/x64/moltenvk/`)](#moltenvk-patches-patchesx64moltenvk)
- [Script Reference](#script-reference)
  - [Build Scripts](#build-scripts)
  - [Deployment Scripts](#deployment-scripts)
  - [Bottle & Launch Scripts](#bottle--launch-scripts)
  - [NotProton Integration](#notproton-integration)
  - [Diagnostic Scripts](#diagnostic-scripts)
  - [Patcher App Scripts](#patcher-app-scripts)
- [Module Swap Architecture](#module-swap-architecture)
- [Patch Application Order](#patch-application-order)
- [Environment Variables](#environment-variables)
- [Related Documentation](#related-documentation)

---

## Patch Inventory

### Stage 1: macOS/Rosetta Fixes (`patches/x64/stage1-macos/`)

These are **novel discoveries** fixing Rosetta 2 bugs that affect VMProtect/TenProtect protectors and ACE anti-cheat on Apple Silicon.

| Patch File | Target File | Purpose |
|------------|-------------|---------|
| `0001-ntdll-Add-0F-1F-NOP-skip-to-handle_cet_nop.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Decodes and skips multi-byte `0F 1F` NOP instructions that Rosetta 2 incorrectly faults on (EXC_BAD_INSTRUCTION). VMProtect emits 100k+ of these. |
| `0002-ntdll-Deliver-PRIV_INSTRUCTION-for-mov-cr3.patch` | `dlls/ntdll/unix/signal_x86_64.c` | When Rosetta 2 raises an invalid-opcode fault for privileged `mov reg, cr3` (ACE anti-VM probe), deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` to match Linux behavior. |
| `0003-ntdll-Add-debug-logging-for-illegal-instruction.patch` | `dlls/ntdll/unix/signal_x86_64.c` | Optional debug `ERR` line for `CWC-ILLEGAL-INSTR` — harmless (fires 0× in practice), remove for production. |

**Technical Details:**

```c
// In handle_cet_nop(), new case for 0F 1F multi-byte NOPs:
case 0x1F: {
    // Decode modrm byte to determine instruction length
    // modrm = *rip; rip++;
    // if ((modrm & 0xC0) == 0x00) { /* no SIB, check for disp32 */ }
    // else if ((modrm & 0xC0) == 0x40) { /* disp8 */ }
    // else if ((modrm & 0xC0) == 0x80) { /* disp32 */ }
    // if ((modrm & 0x07) == 0x04) { /* SIB byte follows */ }
    // Advance RIP past instruction
    break;
}

// In segv_handler(), before defaulting to ILLEGAL_INSTRUCTION:
if (is_privileged_instr(faulting_rip)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION (0xC0000096)
    // instead of EXCEPTION_ILLEGAL_INSTRUCTION (0xC000001D)
}
```javascript

**Why These Matter:** These are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect/kernel-anti-cheat title. Worth upstreaming to CodeWeavers (reference WineHQ Bug 45083).

---

### Stage 2: dw-proton Anti-Cheat Port (`patches/x64/stage2-dwproton/`)

Ported from the **dw-proton (Dawn Winery)** project — the Linux Proton fork that solved ACE anti-cheat for Endfield. These patches implement missing `ntoskrnl.exe` kernel functions and spoof dispatcher probes.

#### em-backports (`em-backports/`) — 17 `ntoskrnl.exe` Functions

| Patch | Function | Type | Notes |
|-------|----------|------|-------|
| `0001` | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire |
| `0002` | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| `0003` | `PsGetProcessSessionId` | Implement | Process session ID |
| `0004` | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| `0005` | `PsGetThreadProcess` | Implement | Thread → process |
| `0006` | `KeRegisterBugCheckCallback` | Stub | Bug check callbacks |
| `0007` | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callbacks |
| `0008` | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister reason callbacks |
| `0009` | `MmGetVirtualForPhysical` | Semi-stub | Virtual ↔ physical |
| `0010` | `PsGetProcessImageFileName` | Implement | Process image name |
| `0011` | `SeLocateProcessImageName` | Implement | Locate image name |
| `0012` | `PsReferencePrimaryToken` | Implement | Token reference |
| `0013` | `PsGetContextThread` | Implement | Thread context (no arch guard) |
| `0014` | `create_process_object` fix | Fix | `dlls/ntoskrnl.exe/ntoskrnl.c` |
| `0015` | `SeLocateProcessImageName` follow-up | Fix | |
| `0016` | `KeCapturePersistentThreadState` | Stub | Persistent thread state |
| `0017` | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| `0018` | `PsGetProcessPeb` | Implement | Process PEB |

#### misc-dw (`misc/`) — Hacks & Timing Fixes

| Patch | File | Purpose | Arch Guard |
|-------|------|---------|------------|
| `0001` | `dlls/mmdevapi` | Allow winealsa under `PROTON_USE_WINEALSA` | Portable |
| `0002` | `dlls/kernel32/module.c` | **int3-stub spoof** for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` | `#ifdef __x86_64__` |
| `0003` | `dlls/kernel32/module.c` | **Gate the int3 hack** via `needs_int3_hack()` (process name + env) | `#ifdef __x86_64__` |
| `0004` | `dlls/ntdll/unix/sync.c` | **`NtDelayExecution` via QPC** busy-wait for timing-sensitive apps | Portable |
| `0005` | `dlls/wdfldr.sys` | Add stub DLL | Portable |
| `0006` | `dlls/wdfldr.sys` | Semi-implement `WdfVersionBind` | Portable |
| `0007` | `dlls/wdfldr.sys` | Populate `WdfDriverMiniportUnload` table | Portable |
| `0008` | `dlls/ntoskrnl.exe` | Stub `KeGetCurrentIrql` | Portable |
| `0009` | `dlls/win32u` | Fix `NtUserEnableMouseInPointer` | Portable |
| `0010` | `dlls/kernelbase/loader.c` | HACK: delay return for `VersionService.exe` (process-gated) | Portable |
| `0011` | `dlls/ntdll` | Stop unwinding on access violation | Portable |
| `0012` | `dlls/winex11` | Skip some overlay windows | X11-only (macOS irrelevant) |

#### Key Patch Details

**int3-stub spoof (`misc/0002` + `0003`):**
```c
// dlls/kernel32/module.c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/'))) name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\n\tint3\n\tint3\n\tint3\n\t");
}

# endif

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```html

**NtDelayExecution QPC (`misc/0004`):**
```c
// dlls/ntdll/unix/sync.c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;  // QPC 100ns ticks → µs
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

---

### ACE-CORE Regression Fixes (`patches/x64/stage2-dwproton/ace-core/`)

Added in **October 2026** to fix the `ACE-CORE*.sys` driver regression (issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43)). Ported from `mary-ext/crossover-wine-endfield`.

| Patch | Origin | Purpose |
|-------|--------|---------|
| `0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch` | Local | Implements 7 new `ntoskrnl.exe` imports: `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete` |
| `0002-ntoskrnl-Align-em-backports-to-upstream.patch` | `upstream/*` | Aligns em-backports to current upstream (calling conventions, implementations) |
| `0003-ntoskrnl-DriverInit-return-address-kernel-bits.patch` | `dwproton/0004` (`09a9cb034e`) | **Critical:** ORs `0xFFFF800000000000` into `DriverInit` return address so ACE-CORE's kernel-address check passes |
| `0004-ntoskrnl-MmCopyMemory-stub.patch` | `dwproton/0005` | `MmCopyMemory` export + `MM_COPY_ADDRESS` in `wdm.h` |
| `0005-ntoskrnl-DriverExtension-ServiceKeyName.patch` | `dwproton/0006` | `DriverExtension->ServiceKeyName` = bare service name |
| `0006-ntoskrnl-Security-cookie-after-relocation.patch` | `upstream/0006` | Update driver security cookie post-relocation |
| `0007-ntoskrnl-Real-PsGetProcessExitStatus.patch` | `macos/0005` | Real implementation (was `@ stub`) |
| `0008-ntoskrnl-Token-kernel-object.patch` | `upstream/0024` | Token kernel object constructor for `ObReferenceObject` |
| `0009-ntoskrnl-Directory-kernel-object.patch` | `upstream/0002` | Directory kernel object |
| `0010-ntoskrnl-MDL-implementations.patch` | `upstream/0037,0039,0040,0042` + `dwproton/0007` | `MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, `MmUnlockPages`, `MmBuildMdlForNonPagedPool`, `MmUnmapLockedPages` + section-view deferral |
| `0011-ntoskrnl-Parity-stubs.patch` | Downstream | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| `0012-ntoskrnl-Inbv-PsGetProcessExitProcessCalled.patch` | Downstream | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |
| `0013-ntoskrnl-PsGetContextThread-thunk.patch` | `dwproton/0008` | `PsGetContextThread` as thunk around helper |
| `0014-programs-lsass-stub.patch` | `macos/0007` | **Critical:** Adds `programs/lsass` stub + starts from `wineboot` (ACE-CORE scans for `lsass.exe`) |
| `0015-ntoskrnl-ObRegisterCallbacks-real.patch` | Local | Real `ObRegisterCallbacks`/`ObUnRegisterCallbacks` with pre/post dispatch |
| `0016-ntoskrnl-IoThreadToProcess.patch` | Local | `IoThreadToProcess` (PETHREAD → PEPROCESS) for Ob callback |
| `0017-ntoskrnl-Process-thread-notify-routines.patch` | Local | Real `PsSetCreateProcessNotifyRoutine[Ex]`, `PsSetCreateThreadNotifyRoutine`, `PsRemoveCreateThreadNotifyRoutine` |
| `0018-server-CrossProcessObCallbacks.patch` | Local | Wineserver-side `IRP_CALL_OB` routing for cross-process Ob notifications |
| `0019-server-CrossProcessImageLoadNotify.patch` | Local | Wineserver-side `IRP_CALL_IMG` for user-mode load-image notifications |

**Critical Fixes Explained:**

1. **`0003` (DriverInit return address):** ACE-CORE inspects the return address on the stack
