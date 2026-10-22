# Spoofing and Detection — Endfield_FineWine Engineering Reference

> **Page:** Engineering Reference → spoofing_and_detection
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon
> **Related:** [installation.md](installation.md), [graphics-performance.md](graphics-performance.md), [troubleshooting.md](troubleshooting.md), [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md), [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)

## Overview

This page documents the **spoofing and detection** mechanisms employed by Endfield_FineWine to run Arknights: Endfield on Apple Silicon macOS via a custom-patched CrossOver Wine. The game's anti-cheat (ACE — Anti-Cheat Expert, a rebrand of TenProtect) and protector (VMProtect/TenProtect "tpshell") employ various checks to detect and reject Wine/CrossOver environments. This page catalogs the spoofing techniques, detection avoidance strategies, and the engineering rationale behind each.

> **⚠️ Scope note:** This documentation assumes the reader has built and deployed the patched CrossOver as described in [installation.md](installation.md). It is intended for engineers, advanced users, and contributors who need to understand or extend the compatibility layer.

---

## 1. ACE Anti-Cheat Spoofing

ACE employs multiple detection vectors: it resolves `ntdll.dll` and `kernel32.dll` exports, checks kernel driver availability, and performs timing-sensitive waits. The dw-proton project (Dawn Winery) provided the foundational patches, which this repository ports and extends.

### 1.1 `KiUser*Dispatcher` int3 Stub (misc 0002/0003)

**File:** `dlls/kernel32/module.c`

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks or probe the environment. Returning a naked `int3` (`0xCC`) stub defeats this probe.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, L'/'))) name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\n\tint3\n\tint3\n\tint3");
}

# endif

```python

**Usage in `get_proc_address()`:**

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Key points:**
- Guarded by `#ifdef __x86_64__` — only compiles in x86_64 Wine under Rosetta 2
- Process-name gate: matches `Endfield.exe` or `EM-Win64-Shipping.exe`
- Environment override: `PROTON_ENABLE_INT3_HACK=1`
- **Do not remove** the `needs_int3_hack()` guard when porting to other games

### 1.2 `ntoskrnl.exe` Em-Backports (stage2-dwproton)

**Files:** `dlls/ntoskrnl.exe/{ntoskrnl.c, .spec, _private.h, sync.c}`

ACE's kernel driver (`ACE-BASE.sys`) calls various `ntoskrnl.exe` exports that stock Wine does not implement. The em-backports provide stubs/implementations.

**Confirmed exports in `11.0-7`** (see [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)):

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
| `PsGetContextThread` | implement |
| `KeTryToAcquireGuardedMutex` | implement |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `create_process_object` fix | fix in `ntoskrnl.c` |
| `PsGetProcessExitStatus` | stub (residual) |

**Build integration:** Applied by `scripts/build-wine.sh` between the `misc` and `stage1-macos` patch sets. Verified to compile with `make dlls/ntoskrnl.exe/all`.

### 1.3 `NtDelayExecution` QPC Reimplementation (misc 0004)

**File:** `dlls/ntdll/unix/sync.c`

ACE performs timing checks sensitive to sleep granularity. Relative waits are reimplemented using `NtQueryPerformanceCounter` + busy-`select()` loop.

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
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

**Commit message:** *"Some applications are very timing sensitive."* ⚠️ **macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync timing may diverge (risk #4 in [08](08-risks-unknowns-open-questions.md)).

---

## 2. Rosetta 2 Instruction Handling Fixes

Two novel Rosetta 2 bugs were discovered and fixed in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler` and `handle_cet_nop`). These are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect-protected game.

### 2.1 Multi-byte `0F 1F` NOP Skip

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`) by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH recursive fault loop and stack overflow.

**Fix:** Decode the `0F 1F` instruction length (mod/rm, SIB byte, displacement) and advance `RIP` past it.

**Location:** `dlls/ntdll/unix/signal_x86_64.c` — `handle_cet_nop` case addition for `0x1F`.

**Result:** VMProtect executes smoothly without crashing. This is the **stage-1 critical path** — without it, the game faults before ACE even loads.

### 2.2 `mov cr3` Privileged Instruction Classification

**Problem:** ACE's kernel driver (`ACE-BASE.sys`) reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, this generates a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails verification, and aborts with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely. This is the **stage-2 critical path** — without it, ACE reports `driver error 13` and the game fails to launch.

### 2.3 General CrossOver Bug

Both fixes are general CrossOver-on-Apple-Silicon bugs (they affect any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon, cf. WineHQ Bug 45083). They are worth upstreaming to CodeWeavers.

---

## 3. Graphics Backend Selection and Spoofing

Once ACE passes, the graphics backend determines renderability. Endfield defaults to Vulkan/DX12 but requires DirectX 11 or Vulkan for CrossOver.

### 3.1 Backend Options

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 3.2 Recommended Configuration (October 2026)

```bash

# DXMT + DX11 + TAAU (recommended)

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Or with GPTK4/D3DMetal 4 (highly recommended for performance)

# GPTK4 upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame-gen, HDR)

# Install from Apple's "Evaluation environment for Windows games" DMG

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```sql

> **⚠️ DLSS under DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing a black screen. Use **TAAU** or **AMD FSR3** with that build. DLSS upscaling works through MetalFX only with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 does not ship that DXMT fix.

### 3.3 Backend Selection in CrossOver GUI

CrossOver 26 Advanced Settings expose five per-bottle backends:

- `Auto` — lets the game choose (defaults to Vulkan for Endfield)
- `DXMT` — DirectX 11 → Metal (recommended)
- `D3DMetal` — DirectX 11/12 → Metal (GPTK path)
- `DXVK` — DirectX 10/11 → Vulkan → MoltenVK
- `Wine (wined3d)` — stock Wine D3D11

**GUI keys (verified 2026-09 against `cxbottle.conf`):**

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D
