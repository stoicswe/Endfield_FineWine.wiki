# Patch and Script Reference

Complete reference for all patches and build/deploy scripts in the FineWine repository. This page serves as the definitive index for understanding what each patch does and how each script is used.

---

## Table of Contents

- [Patch Organization](#patch-organization)
- [Patch Reference by Category](#patch-reference-by-category)
- [Script Reference](#script-reference)
- [Build Pipeline Overview](#build-pipeline-overview)
- [Patch Application Order](#patch-application-order)
- [Common Workflows](#common-workflows)

---

## Patch Organization

The repository organizes patches by target component and architecture:

```javascript
patches/
├── x64/                    # x86_64 (Rosetta 2) patches
│   ├── stage1-macos/       # Rosetta 2 signal-handling fixes
│   └── stage2-dwproton/    # Anti-cheat patches ported from dw-proton
│       ├── em-backports/   # ntoskrnl.exe kernel function implementations
│       ├── misc/           # int3 spoof, NtDelayExecution QPC, etc.
│       └── ace-core/       # ACE-CORE driver support (20 patches)
├── ARM/                    # ARM64 (CrossOver Preview ARM) patches
│   ├── stage1-macos/       # ARM64EC stack walk, NSI fixes
│   └── stage2-dwproton/    # ARM subset of anti-cheat patches
├── runtime/                # FineWine standalone runtime patches (0001–0152)
├── dxmt/                   # DXMT (Direct3D 11 → Metal) patches
├── moltenvk/               # MoltenVK (Vulkan → Metal) patches
├── kosmickrisp/            # KosmicKrisp (Mesa Vulkan on Metal) patches
├── vkd3d-proton/           # vkd3d-proton (Direct3D 12) patches
├── fex/                    # FEX (x86_64 emulator) patches
├── dxvk/                   # DXVK (Direct3D 9/10/11 → Vulkan) patches
├── mtld3d/                 # mtld3d (Direct3D 9 → Metal) patches
├── gldirect/               # GLDirect (OpenGL → Direct3D 9) patches
└── spike-32bit/            # Historical 32-bit spike patches
```text

---

## Patch Reference by Category

### 1. Rosetta 2 Signal Fixes (`patches/x64/stage1-macos/`)

These two fixes are the **novel discoveries** that made Endfield run on macOS. Both are in `dlls/ntdll/unix/signal_x86_64.c`.

| Patch | File | Description |
|-------|------|-------------|
| `0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch` | `signal_x86_64.c` | **Combined fix**: handles both multi-byte NOP faults and privileged instruction mis-classification |
| `0000-macos-rosetta-signal-fixes-nop-and-privinstr.patch` | `signal_x86_64.c` | Split version: NOP skip fix only |
| `0002-macos-rosetta-signal-fix-privinstr.patch` | `signal_x86_64.c` | Split version: privileged instruction fix only |
| `0003-macos-rosetta-signal-fix-nop.patch` | `signal_x86_64.c` | Split version: NOP skip fix only |
| `0004-macos-rosetta-signal-fix-nop-decode.patch` | `signal_x86_64.c` | Improved NOP length decoding |
| `0005-macos-rosetta-signal-fix-privinstr-decode.patch` | `signal_x86_64.c` | Improved privileged instruction detection |
| `0006-macos-rosetta-signal-fix-nop-lock.patch` | `signal_x86_64.c` | Handles LOCK-prefixed NOPs |
| `0007-macos-rosetta-signal-fix-privinstr-lock.patch` | `signal_x86_64.c` | Handles LOCK-prefixed privileged instructions |
| `0008-macos-rosetta-signal-fix-nop-sib.patch` | `signal_x86_64.c` | SIB byte handling in NOP decode |
| `0009-macos-rosetta-signal-fix-privinstr-sib.patch` | `signal_x86_64.c` | SIB byte handling in privileged decode |
| `0010-macos-rosetta-signal-fix-nop-disp.patch` | `signal_x86_64.c` | Displacement handling in NOP decode |
| `0011-macos-rosetta-signal-fix-privinstr-disp.patch` | `signal_x86_64.c` | Displacement handling in privileged decode |
| `0012-macos-rosetta-signal-fix-nop-modrm.patch` | `signal_x86_64.c` | ModRM byte handling in NOP decode |
| `0013-macos-rosetta-signal-fix-privinstr-modrm.patch` | `signal_x86_64.c` | ModRM byte handling in privileged decode |

**Key Technical Details:**

- **NOP Fix (Bug 1)**: VMProtect emits thousands of `0F 1F` multi-byte NOPs. Rosetta 2 faults on some forms. The fix decodes the instruction length (prefixes, ModRM, SIB, displacement) and advances `RIP` past it.
- **Privileged Instruction Fix (Bug 2)**: ACE's kernel driver probes `CR3` via `mov rbx, cr3`. On real hardware this raises `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Rosetta 2 raises invalid opcode instead. The fix checks `is_privileged_instr()` and delivers the correct exception code.

> **Reference**: [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md), [technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes)

---

### 2. Anti-Cheat Patches (`patches/x64/stage2-dwproton/`)

Ported from [dw-proton](https://github.com/dawn-winery/dwproton) (Dawn Winery). These make ACE anti-cheat run under Wine.

#### em-backports (`em-backports/`) — 17 patches

Implement/stub `ntoskrnl.exe` kernel functions that ACE's driver calls.

| Patch | Function | Type |
|-------|----------|------|
| `0001` | `KeAcquireGuardedMutex` | Implement |
| `0002` | `KeReleaseGuardedMutex` | Implement |
| `0003` | `PsGetProcessSessionId` | Implement |
| `0004` | `PsGetProcessCreateTimeQuadPart` | Implement |
| `0005` | `PsGetThreadProcess` | Implement |
| `0006` | `KeRegisterBugCheckCallback` | Stub |
| `0007` | `KeRegisterBugCheckReasonCallback` | Stub |
| `0008` | `KeDeregisterBugCheckReasonCallback` | Stub |
| `0009` | `MmGetVirtualForPhysical` | Semi-stub |
| `0010` | `PsGetProcessImageFileName` | Implement |
| `0011` | `SeLocateProcessImageName` | Implement |
| `0012` | `PsReferencePrimaryToken` | Implement |
| `0013` | `PsGetContextThread` | Implement |
| `0014` | `create_process_object` fix | Fix |
| `0015` | `SeLocateProcessImageName` follow-up | Fix |
| `0016` | `KeCapturePersistentThreadState` | Stub |
| `0017` | `MmGetPhysicalMemoryRanges` | Implement |
| `0018` | `PsGetProcessPeb` | Implement |

#### misc (`misc/`) — 4 patches

| Patch | Description |
|-------|-------------|
| `0009` | **int3-stub spoof**: `GetProcAddress` returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` (guarded by `needs_int3_hack()` matching `Endfield.exe` or `EM-Win64-Shipping.exe`) |
| `0010` | **Gate for int3 hack**: `needs_int3_hack()` with `PROTON_ENABLE_INT3_HACK=1` override |
| `0011` | **NtDelayExecution QPC timing**: Relative waits use `NtQueryPerformanceCounter` instead of system clock |
| `0008` | `KeGetCurrentIrql` stub |

#### ace-core (`ace-core/`) — 20 patches (added Oct 2026)

Support for the new `ACE-CORE*.sys` driver that replaced `ACE-BASE.sys`.

| Patch | Description |
|-------|-------------|
| `0001` | Implement 7 new ACE-CORE imports (`PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete`) |
| `0002` | Driver security cookie update after relocation |
| `0003` | **DriverInit return-address kernel-bit fix**: OR `0xFFFF800000000000` into return address so ACE's "invoked by kernel?" check passes |
| `0004` | `MmCopyMemory` stub + `MM_COPY_ADDRESS` |
| `0005` | `DriverExtension->ServiceKeyName` = bare service name |
| `0006` | `PsGetContextThread` thunk |
| `0007` | **MDL/section-view fix**: Keep section views mapped while locked MDL uses them (`ZwUnmapViewOfSection` deferral) |
| `0008` | Token kernel objects (server-side) |
| `0009` | Directory kernel objects (server-side) |
| `0010` | `dwproton/0007` — section view mapping fix |
| `0011` | Parity stubs: `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` |
| `0012` | Parity stubs: `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |
| `0013` | Align em-backports to current upstream |
| `0014` | `PsGetContextThread` as thunk (required for ACE-CORE pre-login) |
| `0015` | Real `ObRegisterCallbacks` dispatch (in-process) |
| `0016` | `IoThreadToProcess` (needed by Ob callback) |
| `0017` | Process/thread notify routines implementation |
| `0018` | Cross-process Ob notifications (server-side `IRP_CALL_OB`) |
| `0019` | Cross-process load-image notifications (server-side `IRP_CALL_IMG` + replay) |
| `0020` | Stop echoing driver host's own handle opens (fixes echo loop) |

> **Reference**: [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md), [14-ace-core-regression.md](project-information/14-ace-core-regression.md), [technical.md#3-the-anti-cheat-port-from-linux-dw-proton](technical.md#3-the-anti-cheat-port-from-linux-dw-proton)

---

### 3. ARM64 Patches (`patches/ARM/`)

For CrossOver Preview ARM (native ARM64 Wine, no Rosetta).

| Patch | Description |
|-------|-------------|
| `stage1-macos/0000` | ARM64EC `RtlIsEcCode` bounds check (logo freeze fix) |
| `stage1-macos/0008` | `winemac`/`dwmapi` launcher transparency (black margin fix) |
| `stage1-macos/0010` | Generated `configure` drift rebase |
| `stage1-macos/0011` | `RtlWalkFrameChain` NULL function entry check (world-load crash fix) |
| `stage1-macos/0012` | `PsGetProcessPeb` upstream alignment |
| `stage1-macos/0013` | `KeCapturePersistentThreadState` (now upstream in 11.21) |
| `stage1-macos/0014` | `NsiCancelChangeNotification` wait for cancelled change notifications (adapter-list crash fix) |
| `stage2-dwproton/misc/0008` | `KeGetCurrentIrql` stub |
| `stage2-dwproton/misc/0009` | int3-stub spoof (x86_64 only — compiles out on ARM) |
| `stage2-dwproton/misc/0010` | Gate for int3 hack |
| `stage2-dwproton/misc/0011` | NtDelayExecution QPC timing |
| `stage2-dwproton/ace-core/0003–0006` | ACE-CORE support subset |
| `stage2-dwproton/ace-core/0015` | Process/thread notify routines |

> **Reference**: [19-arm-wine-11.21.md](project-information/19-arm-wine-11.21.md), [17-arm-logo-freeze.md](project-information/17-arm-logo-freeze.md)

---

### 4. FineWine Runtime Patches (`patches/runtime/`) — 0001–0152

Patches applied to upstream Wine for the standalone FineWine app runtime.

| Range | Area | Key Patches |
|-------|------|-------------|
| 0001 | MSync | Mach semaphore synchronization |
| 0002 | ARM64 macOS | x18 register preservation, low memory workaround |
| 0003 | Memory | Writable/executable page switching (JIT support) |
| 0004 | Shared data | `0x7ffe0000` read emulation for x64 programs |
| 0005 | x1
