# Endfield_FineWine — CrossOver Wine Architecture

## Overview

This document provides a comprehensive technical overview of the compatibility architecture that enables **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. This project represents a significant breakthrough in macOS gaming compatibility, addressing multiple layers of complexity including anti-cheat systems, graphics translation, and Rosetta 2 compatibility.

### Key Achievement

The project successfully addresses the **"Installs, Will Not Run"** rating that CodeWeavers assigned to Arknights: Endfield on macOS. Through surgical patching of CrossOver's Wine and innovative workarounds for Apple Silicon-specific limitations, the game now reaches the login screen and is fully playable.

---

## 1. Technical Architecture Overview

### 1.1 Problem Statement

Arknights: Endfield presented a multi-layered compatibility challenge:

1. **VMProtect/TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DirectX 11)

### 1.2 Solution Architecture

The solution combines three core innovations:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## 2. The Two Novel Rosetta 2 Bug Fixes

### 2.1 Bug 1: Rosetta faults on multi-byte NOP (`0F 1F`)

#### Problem Analysis

VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). While these are valid no-op instructions on standard x86 hardware, Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing an infinite recursive fault loop.

#### Technical Details

- **Instruction pattern**: `0F 1F` followed by ModR/M byte (0xC0-0xFF)
- **Fault type**: `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)
- **Impact**: Infinite SEH recursion → stack overflow before game loads
- **Frequency**: 23,227+ NOPs per launch

#### Fix Implementation

Located in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`):

```c
// Before fix: unhandled 0F 1F case
case 0x0F:
    if (info->exception_code == EXCEPTION_ILLEGAL_INSTRUCTION) {
        // Decode instruction length for 0F 1F multi-byte NOP
        uint8_t *ins = (uint8_t*)rip;
        int len = 2; // 0F 1F
        
        if (ins[2] >= 0xC0 && ins[2] <= 0xFF) { // ModR/M present
            len += 1; // SIB byte
            if (ins[3] & 0xC0 == 0xC0) { // Register direct
                len += 1; // displacement
            }
        }
        
        // Skip the NOP instruction
        rip += len;
        info->exception_code = STATUS_SUCCESS;
    }
    break;
```html

#### Result

- **Before**: `c000001d` + `0x6CD268` collided unwind loop
- **After**: Protector executes smoothly, ACE loads successfully

---

### 2.2 Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

#### Problem Analysis

The ACE kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler expects this exception code and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translates this to `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with **"driver error 13"**.

#### Technical Details

- **Instruction**: `mov rbx, cr3` (privileged control register access)
- **Linux behavior**: `#GP` → `EXCEPTION_PRIV_INSTRUCTION` (ACE accepts)
- **Rosetta 2 behavior**: Invalid opcode → `EXCEPTION_ILLEGAL_INSTRUCTION` (ACE rejects)
- **Impact**: ACE driver initialization fails with error 13

#### Fix Implementation

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
// Before fix: default to illegal instruction
if (info->exception_code == EXCEPTION_ILLEGAL_INSTRUCTION) {
    // Check if instruction is privileged
    if (is_privileged_instr(rip)) {
        // Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior
        info->exception_code = EXCEPTION_PRIV_INSTRUCTION;
    }
}
```html

#### Result

- **ACE's anti-VM check passes completely**
- **Driver initialization succeeds**
- **Game proceeds to login screen**

---

## 3. The Anti-Cheat Port (from Linux dw-proton)

### 3.1 Overview

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. This project ports those patches to CrossOver's Wine 11.0, enabling Endfield to launch on macOS.

### 3.2 Patch Family 1 — `em-backports` (`ntoskrnl.exe` implementations)

**Author**: Etaash Mathamsetty  
**Purpose**: Implement/stub kernel functions ACE calls that stock Wine leaves unimplemented.

| # | Function | Status | Implementation |
|---|---|---|---|
| 0001 | `KeAcquireGuardedMutex` | implement | Guarded mutex primitives |
| 0002 | `KeReleaseGuardedMutex` | implement | Guarded mutex primitives |
| 0003 | `PsGetProcessSessionId` | implement | Process and session metadata |
| 0004 | `PsGetProcessCreateTimeQuadPart` | implement | Process and session metadata |
| 0005 | `PsGetThreadProcess` | implement | Process and session metadata |
| 0006 | `KeRegisterBugCheckCallback` | stub | Bug check callbacks |
| 0007 | `KeRegisterBugCheckReasonCallback` | stub | Bug check callbacks |
| 0008 | `KeDeregisterBugCheckReasonCallback` | stub | Bug check callbacks |
| 0009 | `MmGetVirtualForPhysical` | semi-stub | Memory & thread tracking |
| 0010 | `PsGetProcessImageFileName` | implement | Process and session metadata |
| 0011 | `SeLocateProcessImageName` | implement | Token & security |
| 0012 | `PsReferencePrimaryToken` | implement | Token & security |
| 0013 | `PsGetContextThread` | implement | Memory & thread tracking |
| 0014 | `create_process_object` fix | fix | Process creation fix |
| 0015 | `SeLocateProcessImageName` follow-up | fix | Security fix |
| 0016 | `KeCapturePersistentThreadState` | stub | Memory & thread tracking |
| 0017 | `MmGetPhysicalMemoryRanges` | implement | Memory & thread tracking |
| 0018 | `PsGetProcessPeb` | implement | Process and session metadata |

### 3.3 Patch Family 2 — `misc-dw` (the HACKs)

Mixed authors. Larger than initially stated — includes more than just int3 hack + NtDelayExecution.

| # | Patch | Author | Purpose | Architecture |
|---|---|---|---|---|
| 0001 | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` | dw | ALSA driver under env flag | portable |
| 0002 | **int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher`** | Ziia Shi | defeat ACE dispatcher probe | ⚠️ **x86_64 only** |
| 0003 | **gate the int3 hack** (`needs_int3_hack()`) | NelloKudo | limit to Endfield procs + env override | ⚠️ **x86_64 only** |
| 0004 | **`NtDelayExecution` relative-wait via QPC** | Etaash Mathamsetty | timing-sensitivity | portable |
| 0005 | `wdfldr.sys` add stub dll | dw | Windows Driver Framework loader stub | portable |
| 0006 | `wdfldr.sys` semi-implement `WdfVersionBind` | dw | WDF bind | portable |
| 0007 | `wdfldr.sys` populate `WdfDriverMiniportUnload` table | dw | WDF table | portable |
| 0008 | `ntoskrnl.exe` stub `KeGetCurrentIrql` | dw | IRQL stub | portable |
| 0009 | **HACK `kernelbase` delay return for `VersionService.exe`** | dw | timing HACK (process-gated) | portable |
| 0010 | `ntdll` stop unwinding on access violation | dw | AV unwind fix | portable |
| 0011 | HACK `winex11` skip some overlay windows | dw | overlay | portable (X11-only, **macOS-irrelevant**) |

### 3.4 The int3-stub hack (verbatim, current `11.0-7`)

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

### 3.5 The `NtDelayExecution` QPC patch (verbatim)

`dlls/ntdll/unix/sync.c`, relative-wait (negative-timeout) branch:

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
```sql

---

## 4. Surgical Module Swap Architecture

### 4.1 Architecture Overview

Instead of replacing the entire monolithic CrossOver app, this project builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 4.2 The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 5. Graphics Translation Pipeline

### 5.1 Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **Mods (EFMI)** | ✅ Loads and works |

> **GPTK4 (Game Porting Toolkit v4) is highly recommended.** The performance gains documented here (120fps, 50% RAM reduction) were achieved with the GPTK4 patch installed. Without GPTK4, you may see significantly worse performance and shader translation issues.

### 5.2 Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 5.3 ⚠️ Critical: NVIDIA DLSS Causes Black Screen

> **Do NOT enable NVIDIA DLSS in the in-game graphics settings.**
>
> Selecting NVIDIA DLSS as the upscaling method completely breaks 3D rendering under DXMT, resulting in a full black screen. This is because DLSS requires actual NVIDIA hardware tensor cores — the MetalFX "spoof" that D3DMetal provides is not available through the DXMT code path.
>
> **
