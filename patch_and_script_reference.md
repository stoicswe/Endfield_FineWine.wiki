# Patch & Script Reference

Complete reference for all patches and scripts in the Endfield_FineWine project. This page serves as the authoritative index for the patch sets, build scripts, deployment tools, and runtime utilities that make Arknights: Endfield run on Apple Silicon macOS.

---

## Table of Contents

- [Patch Architecture Overview](#patch-architecture-overview)
- [Stage 1: macOS-Specific Rosetta Fixes](#stage-1-macos-specific-rosetta-fixes)
- [Stage 2: dw-proton Anti-Cheat Port](#stage-2-dw-proton-anti-cheat-port)
- [ACE-CORE Regression Fixes](#ace-core-regression-fixes)
- [MoltenVK Patches](#moltenvk-patches)
- [ARM64 Patches](#arm64-patches)
- [Build & Deployment Scripts](#build--deployment-scripts)
- [Runtime & Utility Scripts](#runtime--utility-scripts)
- [NotProton Integration Scripts](#notproton-integration-scripts)
- [Patcher App (GUI)](#patcher-app-gui)
- [Patch Application Order](#patch-application-order)
- [Script Execution Flow](#script-execution-flow)

---

## Patch Architecture Overview

The patch set is organized into **stages** that correspond to the technical milestones discovered during development. Each stage addresses a distinct compatibility layer:

```text
┌─────────────────────────────────────────────────────────────────┐
│                    ENDFIELD_FINEWINE PATCH STACK                │
├─────────────────────────────────────────────────────────────────┤
│  STAGE 1: macOS/Rosetta Fixes (patches/x64/stage1-macos/)      │
│  ├─ 0001: 0F 1F multi-byte NOP skip in signal handler          │
│  ├─ 0002: mov cr3 → EXCEPTION_PRIV_INSTRUCTION delivery        │
│  └─ 0003–0010: Launcher black margin fixes (winemac.drv)       │
├─────────────────────────────────────────────────────────────────┤
│  STAGE 2: dw-proton ACE Port (patches/x64/stage2-dwproton/)    │
│  ├─ em-backports/ (17 ntoskrnl.exe kernel functions)           │
│  ├─ misc/ (int3 KiUser*Dispatcher spoof, NtDelayExecution QPC) │
│  └─ ace-core/ (7 new imports + DriverInit return-address fix)  │
├─────────────────────────────────────────────────────────────────┤
│  MOLTENVK: Vulkan fixes (patches/x64/moltenvk/)                │
│  ├─ Swapchain recreation fix (black screen on FPS change)      │
│  ├─ Snowy Forest GPU hang fix                                  │
│  └─ TAAU/FSR3 artifact fixes                                   │
├─────────────────────────────────────────────────────────────────┤
│  ARM64: Experimental ARM support (patches/ARM/stage1-macos/)   │
│  └─ ARM64EC EcCodeBitMap bounds check fix                      │
└─────────────────────────────────────────────────────────────────┘
```text

**License Note**: All patches in `patches/` are modifications to Wine and remain **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](../patches/README.md) for details.

---

## Stage 1: macOS-Specific Rosetta Fixes

**Location**: `patches/x64/stage1-macos/`

These patches fix two fundamental bugs in how **Rosetta 2** delivers CPU exceptions for x86_64 instructions on ARM64 hardware. Both reside in `dlls/ntdll/unix/signal_x86_64.c` in Wine's x86_64 Unix signal handler.

### 0001-ntdll-Handle-0F-1F-multi-byte-NOPs.patch

| Property | Value |
|----------|-------|
| **File** | `dlls/ntdll/unix/signal_x86_64.c` |
| **Function** | `handle_cet_nop()` / `segv_handler()` |
| **Issue** | VMProtect/TenProtect emits thousands of `0F 1F` multi-byte NOPs (e.g., `0F 1F C1` = `nop ecx`). Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on these, triggering Wine's SEH handling and causing an infinite collided-unwind loop → stack overflow. |
| **Fix** | Added `case 0x1F` to `handle_cet_nop()` that decodes the instruction length (mod/rm, optional SIB, displacement) and advances `RIP` past the NOP. Zero side effects — semantically exact. |
| **Impact** | Clears **Stage 1** protector fault. VMProtect executes smoothly, ACE loads. Affects any VMProtect/TenProtect title on CrossOver/Apple Silicon. |
| **Upstream** | General CrossOver-on-Apple-Silicon bug; worth reporting to CodeWeavers (ref WineHQ Bug 45083). |

**Code snippet** (conceptual):
```c
/* In handle_cet_nop(), after the existing 0F 1E (RDSSP) case: */
case 0x1F:  /* Multi-byte NOP: 0F 1F /0 */
    /* Decode modrm byte to determine length */
    if (rip[1] == 0x1F) {
        uint8_t modrm = rip[2];
        int len = 3;  /* 0F 1F modrm */
        if ((modrm & 0xC7) == 0x05) {  /* disp32 */
            len += 4;
        } else if ((modrm & 0xC0) != 0xC0) {  /* not register */
            if ((modrm & 0x07) == 0x04) {  /* SIB */
                len += 1;
                uint8_t sib = rip[3];
                if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
                    len += 4;  /* disp32 */
                }
            } else if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x05) {
                len += 4;  /* disp32 */
            } else if ((modrm & 0xC0) == 0x40) {
                len += 1;  /* disp8 */
            } else if ((modrm & 0xC0) == 0x80) {
                len += 4;  /* disp32 */
            }
        }
        gregs[REG_RIP] += len;
        return TRUE;
    }
    break;
```javascript

### 0002-ntdll-Deliver-PRIV-INSTRUCTION-for-mov-cr3.patch

| Property | Value |
|----------|-------|
| **File** | `dlls/ntdll/unix/signal_x86_64.c` |
| **Function** | `segv_handler()` |
| **Issue** | ACE kernel driver (`ACE-BASE.sys`) reads `CR3` control register (`mov rbx, cr3`) as anti-VM probe. On real x86/Linux KVM: `#GP` → Wine delivers `EXCEPTION_PRIV_INSTRUCTION`. On Rosetta 2: invalid opcode fault → Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received wrong exception code, failed verification, aborted with **"driver error 13"**. |
| **Fix** | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |
| **Impact** | Clears ACE driver anti-VM check. ACE initializes fully. |

**Code snippet** (conceptual):
```c
/* In segv_handler(), TRAP_x86_PRIVINFLT case: */
if (is_privileged_instr(rip, &gregs[REG_RIP])) {
    /* Rosetta mis-classifies privileged instructions as illegal opcode.
    - Deliver PRIV_INSTRUCTION to match Linux/Windows behavior. */
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}
```text

### 0003–0010: Launcher Black Margin Fixes (winemac.drv)

| Patch | File | Purpose |
|-------|------|---------|
| `0003-winemac-SetLayeredWindowAttributes-preserve-alpha.patch` | `dlls/winemac.drv/window.c` | Prevent `SetLayeredWindowAttributes` from disabling per-pixel alpha after `UpdateLayeredWindow` enabled it |
| `0004-winemac-WineMetalView-non-opaque.patch` | `dlls/winemac.drv/metal_view.m` | Make `WineMetalView` and its layer non-opaque with clear background |
| `0005-winemac-WineMetalLayer-refuse-opaque.patch` | `dlls/winemac.drv/metal_layer.m` | Refuse `setOpaque:YES` on `WineMetalLayer` |
| `0006-winemac-updateLayer-skip-with-metal-view.patch` | `dlls/winemac.drv/window.c` | Skip drawing window surface when a Metal view exists in descendant hierarchy |
| `0007-winemac-DwmEnableBlurBehindWindow-property.patch` | `dlls/winemac.drv/window.c` | Set `__wine_dwm_blur_behind` window property for Qt blur-behind windows |
| `0008-winemac-WindowPosChanged-pickup-dwm.patch` | `dlls/winemac.drv/window.c` | Pick up DWMAPI property change in `WindowPosChanged` regardless of Cocoa window existence |
| `0009-dwmapi-DwmEnableBlurBehindWindow-stub.patch` | `dlls/dwmapi/dwmapi.c` | Stub `DwmEnableBlurBehindWindow` to set property and no-op `SetWindowPos` |
| `0010-dwmapi-SetWindowPos-noop.patch` | `dlls/dwmapi/dwmapi.c` | Make `SetWindowPos` no-op for DWMAPI blur-behind windows |

**Collective Impact**: Fixes the black margin around the Gryphline launcher (QtWebEngine/CEF window with rounded corners and shadow). The launcher now has real transparent corners and soft shadow. Game window stays opaque.

**Verification**: Measured with `screencapture -o -l <window-id>` — corner RGBA goes from `(0,0,0,255)` to `(0,0,0,0)`, 6.9% fully transparent pixels.

---

## Stage 2: dw-proton Anti-Cheat Port

**Location**: `patches/x64/stage2-dwproton/`

Port of the Linux **dw-proton (Dawn Winery)** anti-cheat patches that make Endfield launch under Proton. Adapted for CrossOver's Wine 11.0 (`winecx` fork).

### em-backports/ — 17 ntoskrnl.exe Kernel Functions

| # | Patch File | Function | Type | Notes |
|---|------------|----------|------|-------|
| 0001 | `ntoskrnl-Implement-KeAcquireGuardedMutex.patch` | `KeAcquireGuardedMutex` | Implement | Guarded mutex acquire |
| 0002 | `ntoskrnl-Implement-KeReleaseGuardedMutex.patch` | `KeReleaseGuardedMutex` | Implement | Guarded mutex release |
| 0003 | `ntoskrnl-Implement-PsGetProcessSessionId.patch` | `PsGetProcessSessionId` | Implement | Process session ID |
| 0004 | `ntoskrnl-Implement-PsGetProcessCreateTimeQuadPart.patch` | `PsGetProcessCreateTimeQuadPart` | Implement | Process creation time |
| 0005 | `ntoskrnl-Implement-PsGetThreadProcess.patch` | `PsGetThreadProcess` | Implement | Thread → process |
| 0006 | `ntoskrnl-Stub-KeRegisterBugCheckCallback.patch` | `KeRegisterBugCheckCallback` | Stub | Bug check callback |
| 0007 | `ntoskrnl-Stub-KeRegisterBugCheckReasonCallback.patch` | `KeRegisterBugCheckReasonCallback` | Stub | Bug check reason callback |
| 0008 | `ntoskrnl-Stub-KeDeregisterBugCheckReasonCallback.patch` | `KeDeregisterBugCheckReasonCallback` | Stub | Deregister reason callback |
| 0009 | `ntoskrnl-SemiStub-MmGetVirtualForPhysical.patch` | `MmGetVirtualForPhysical` | Semi-stub | Physical → virtual |
| 0010 | `ntoskrnl-Implement-PsGetProcessImageFileName.patch` | `PsGetProcessImageFileName` | Implement | Process image name |
| 0011 | `ntoskrnl-Implement-SeLocateProcessImageName.patch` | `SeLocateProcessImageName` | Implement | Locate image name |
| 0012 | `ntoskrnl-Implement-PsReferencePrimaryToken.patch` | `PsReferencePrimaryToken` | Implement | Token reference |
| 0013 | `ntoskrnl-Implement-PsGetContextThread.patch` | `PsGetContextThread` | Implement | Thread context |
| 0014 | `ntoskrnl-Fix-create_process_object.patch` | `create_process_object` | Fix | Process creation fixup |
| 0015 | `ntoskrnl-Fix-SeLocateProcessImageName-followup.patch` | `SeLocateProcessImageName` | Fix | Follow-up fix |
| 0016 | `ntoskrnl-Stub-KeCapturePersistentThreadState.patch` | `KeCapturePersistentThreadState` | Stub | Thread state capture |
| 0017 | `ntoskrnl-Implement-MmGetPhysicalMemoryRanges.patch` | `MmGetPhysicalMemoryRanges` | Implement | Physical memory ranges |
| 0018 | `ntoskrnl-Implement-PsGetProcessPeb.patch` | `PsGetProcessPeb` | Implement | Process PEB |

**Key Implementation Details**:

- **Guarded Mutex** (`0001`, `0002`): Uses `InterlockedCompareExchange` on `mutex->Count` with `FM_LOCK_BIT`. Non-blocking acquire (`KeTryToAcquireGuardedMutex` added in ACE-CORE fixes) succeeds only when mutex was free.
- **`create_process_object` fix (0014)**: Only process-creation patch in the set; most likely to conflict with CrossOver's `winecx` tree.
- **`PsGetContextThread` (0013)**: No `#ifdef __x86_64__` guard — portable C using Wine's arch-abstracted types.
- **Exports**: All added to `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` as `@ stdcall`.

### misc/ — Dispatcher Spoof & Timing

| # | Patch File | Purpose | Architecture Guard |
|---|------------|---------|-------------------|
| 0001 | `mmdevapi-Allow-winealsa.patch` | ALSA driver under env flag | Portable |
| 0002 | `kernel32-Int3-stub-KiUserApcDispatcher.patch` | **Int3 spoof for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | ⚠
