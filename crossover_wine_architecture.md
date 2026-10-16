# Endfield_FineWine — CrossOver Wine Architecture

## Overview

This page provides a comprehensive technical deep-dive into the **CrossOver Wine architecture** as implemented in the Endfield_FineWine project. It explains how the patched Wine builds, module swaps, and architecture decisions enable Arknights: Endfield to run on Apple Silicon macOS.

> **Status (2026-09-23):** ✅ Working on M4 Pro (120 FPS DXMT), M3, and base M4 (16 GB, memory-limited). The architecture combines Rosetta 2 signal fixes, dw-proton anti-cheat patches, surgical module replacement, and graphics backend selection.

---

## 1. Architecture Philosophy

The Endfield_FineWine project follows a **minimal-patch, surgical-swap** approach:

- **Build a minimal 64-bit-only Wine** from CrossOver 26.3 source (Wine 11.0 ABI)
- **Swap only 3 core modules** into a CrossOver.app copy, letting CrossOver provide everything else (D3DMetal, fonts, TLS, etc.)
- **No `win32on64` / 32-bit support** — Endfield is 64-bit only; this avoids the CodeWeavers patched clang/LLVM requirement
- **Rosetta 2 underpinning** — the DIY FOSS build produces x86_64 binaries translated by Rosetta 2; this is where the `#ifdef __x86_64__` int3 hack compiles

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"]
    Game -->|x86_64 code| Rosetta["Rosetta 2 (x86_64 → arm64)"]
    Rosetta -->|signal fixes| ntdll["patched ntdll.so"]
    ntdll -->|ACE int3 spoof| kernel32["patched kernel32.dll"]
    kernel32 -->|ntoskrnl em-backports| ntoskrnl["patched ntoskrnl.exe"]
    ntdll -->|QPC timing| QPC["NtDelayExecution via QPC"]
    Game -->|DX11 (-force-d3d11)| DXMT["DXMT (D3D11→Metal)"]
    DXMT -->|Metal 3/4| Metal["Apple Silicon GPU"]
    Game -->|DX12→vkd3d| Vulkan["MoltenVK (Vulkan→Metal)"]
    Vulkan -->|1.4.2+| Metal
```html

**Key design decisions:**

| Decision | Rationale |
|---|---|
| 64-bit-only Wine | Endfield is 64-bit; avoids `win32on64` / patched clang requirement |
| Minimal module swap | Only `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` differ from stock CrossOver |
| Rosetta 2 base | CrossOver on Apple Silicon is x86_64 under Rosetta 2; this is the supported path |
| Module swap over full rebuild | Preserves CrossOver's D3DMetal/GPTK/DXMT integrations; only 3 files change |

---

## 2. The Three Patched Modules

Instead of rebuilding the entire CrossOver app, we surgically replace these three modules:

| Module | CrossOver Path | Purpose |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling: `0F 1F` NOP skip, `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUserApcDispatcher`/`KiUserCallbackDispatcher` int3 stub spoof (defeats tpshell) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 emulated NT kernel functions for ACE (guarded mutexes, process queries, etc.) |

### 2.1 `ntdll.so` — Rosetta 2 Signal Handler

The two core fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

**Fix 1: `0F 1F` NOP skip**
- VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`)
- Rosetta 2 erroneously raises `EXCEPTION_ILLEGAL_INSTRUCTION`
- **Fix:** Decode instruction length and advance `RIP` past the NOP

**Fix 2: `mov cr3` privileged instruction classification**
- ACE kernel driver reads `CR3` as an anti-VM probe
- Rosetta 2 generates `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `#GP`
- **Fix:** Call Wine's `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`

```c
/* signal_x86_64.c segv_handler — TRAP_x86_PRIVINFLT case */
case 0x1F: /* 0F 1F multi-byte NOP */
    /* decode modrm/sib/disp length, advance RIP */
    RIP += decode_nop_length(faulting_opcode);
    break;

/* Privileged instruction fix */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    SetExceptionCode(EXCEPTION_PRIV_INSTRUCTION);
    /* ACE's SEH handler catches this and continues */
}
```text

**rpath injection:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` ensures `cxcompatdb.so` can find `libgnutls.30.dylib` for D3DMetal initialization.

### 2.2 `kernel32.dll` — int3 Dispatcher Spoof

Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return four `int3` (`0xCC`) breakpoints:

```c
/* kernel32/module.c get_proc_address() */

# ifdef __x86_64__

if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 ||
     strcmp(function,"KiUserCallbackDispatcher")==0))
{
    FIXME("HACK: returning int3 stub instead of %s", function);
    return (FARPROC)&int3_stub;
}

# endif

```javascript

**Gate:** matches process name `Endfield.exe` or `EM-Win64-Shipping.exe`, or `PROTON_ENABLE_INT3_HACK=1`.

### 2.3 `ntoskrnl.exe` — 17 Em-Backports

Implements/stubs the kernel functions ACE's driver (`ACE-BASE.sys`) calls:

| Function | Status |
|---|---|
| `KeAcquireGuardedMutex` | implement |
| `KeReleaseGuardedMutex` | implement |
| `PsGetProcessSessionId` | implement |
| `PsGetProcessCreateTimeQuadPart` | implement |
| `PsGetThreadProcess` | implement |
| `PsGetProcessImageFileName` | implement |
| `SeLocateProcessImageName` | implement |
| `PsReferencePrimaryToken` | implement |
| `MmGetVirtualForPhysical` | semi-stub |
| `KeRegisterBugCheckCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetContextThread` | implement |
| `KeCapturePersistentThreadState` | stub |
| `PsGetProcessPeb` | implement |
| `KeTryToAcquireGuardedMutex` | implement |
| `KeSetSystemGroupAffinityThread` | implement |
| `KeRevertToUserGroupAffinityThread` | implement |
| `ObDereferenceObjectDeferDelete` | implement |

---

## 3. Module Swap Deployment

The swap is automated in `scripts/swap-into-crossover.sh`:

```bash

# 1. Copy CrossOver.app (must be 26.3 matching the build)

cp -a /Applications/CrossOver.app build/CrossOver_patched.app

# 2. Swap the 3 patched modules

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# ntdll.so (with rpath)

cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# kernel32.dll

cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" \
    "$CXR/lib/wine/x86_64-windows/kernel32.dll"

# ntoskrnl.exe

cp "$B/dlls/ntoskrnl.exe/x86_
