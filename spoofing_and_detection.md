# Endfield_FineWine — Engineering Reference: Spoofing & Detection

## Overview

This page documents the **spoofing and detection mechanisms** employed in the Endfield_FineWine project to enable Arknights: Endfield to run on Apple Silicon macOS under CrossOver Wine. The project addresses three independent layers of compatibility challenges:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`) — exception-based anti-tamper
2. **ACE (Anti-Cheat Expert)** — kernel driver + user-mode orchestrator
3. **Graphics translation pipeline** — DirectX → Metal translation

All spoofing techniques are implemented as patches to CrossOver's Wine source, deployed via `scripts/swap-into-crossover.sh`, and verified through the build/swap/sign pipeline.

> **⚠️ Scope note:** This documentation covers user-space spoofing only. Kernel-mode anti-cheat (signed drivers) is structurally impossible on macOS — see [research/Windows_ARM_Translations.md §2](research/Windows_ARM_Translations.md#2-anti-cheat-the-structural-constraints).

---

## 1. Rosetta 2 Signal-Handling Fixes

### 1.1 Problem: Multi-byte NOP (`0F 1F`) Faults

**Root cause:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (23,227+ per launch). Under Rosetta 2, these forms erroneously raise `EXC_BAD_INSTRUCTION` instead of being treated as valid no-ops.

**Fix:** Added `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that decodes the NOP length (modrm + optional SIB + displacement) and advances `RIP` past the instruction.

**Code reference** (`patches/x64/stage1-macos/`):

```c
/* Decode 0F 1F multi-byte NOP length and skip it */
case 0x1F:
    /* modrm byte at RIP+1, optional SIB at RIP+2, disp8/disp32 at RIP+3/RIP+4 */
    uint8_t modrm = instruction_bytes[1];
    uint8_t sib = 0;
    int disp = 0;
    int offset = 2;
    
    if (modrm & 0xC0) { /* SIB follows */
        sib = instruction_bytes[2];
        offset = 3;
    }
    /* decode displacement based on modrm fields */
    /* advance RIP past the entire instruction */
    rip += 2 + offset + disp_length;
    break;
```text

**Result:** The protector's exception-based control flow proceeds without stack overflow. This is a general CrossOver-on-Apple-Silicon bug (affects any VMProtect/TenProtect-protected title) and is worth upstreaming to CodeWeavers with Bug 45083 as reference.

### 1.2 Problem: Privileged Instruction (`mov rbx, cr3`) Mis-classification

**Root cause:** ACE kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, this generates a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Code reference** (`patches/x64/stage1-macos/`):

```c
/* In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION: */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION */
    /* Match Linux behavior for ACE's anti-VM check */
}
```text

**Result:** ACE's anti-VM check passes completely. The two fixes together clear stage 1 — the protector runs and ACE loads.

---

## 2. Anti-Cheat (ACE) Spoofing Mechanisms

### 2.1 Int3 Dispatcher Spoof (`KiUserApcDispatcher` / `KiUserCallbackDispatcher`)

**Purpose:** ACE resolves these two ntdll dispatcher entry points via `GetProcAddress` to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Implementation:** In `dlls/kernel32/module.c`:

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{
    asm("int3\n\t" "int3\n\t" "int3\n\t" "int3\n\t");
}

# endif

/* In get_proc_address(): */

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0))
    {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Gate:** Process name must end in `Endfield.exe` or `EM-Win64-Shipping.exe`, or `PROTON_ENABLE_INT3_HACK=1` env var is set.

**⚠️ Arch constraint:** `#ifdef __x86_64__` — only compiles into x86_64 Wine builds. A native arm64 CrossOver would not include this fix.

### 2.2 `NtDelayExecution` QPC Reimplementation

**Purpose:** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

**Implementation:** In `dlls/ntdll/unix/sync.c`, the negative-timeout branch:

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

**⚠️ macOS concern:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy-wait timing may diverge.

### 2.3 `ntoskrnl.exe` Em-Backports (17 kernel routines)

**Purpose:** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions.

**List of backported functions** (from [02-dwproton-ace-patches.md]):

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
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `PsGetContextThread` | implement (no arch `#ifdef`) |
| `KeCapturePersistentThreadState` | stub |
| `create_process_object` fix | fix in `ntoskrnl.c` |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |

**Note:** The `create_process_object` fix (0014) is the only process-creation patch — there is no wineserver patch.

### 2.4 ACE-CORE Regression (Oct 2026)

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE<version>.sys` driver. The new driver's `DriverEntry` maps and enters, then calls `KeBugCheckEx 0x65636157` — i.e., ACE deliberately aborts.

**Root cause:** ACE-CORE validates the kernel image itself (anti-emulator / anti-hook integrity checks: signature-scan `MmGetVirtualForPhysical`, parse `ntoskrnl.exe`, read `KeServiceDescriptorTableShadow`, read the IDT `KiPageFault` entry). Wine cannot satisfy those checks.

**Downstream fix** (ported into `patches/x64/stage2-dwproton/ace-core/`):

1. **`ace-core/0003`** — sets bits 48–63 of the `DriverInit` return address so ACE's "invoked by the kernel?" check passes
2. **`ace-core/0007`** — adds `lsass.exe` stub and starts it from `wineboot`; ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` when none exists

**Status:** The fix is ported into this repo; compilation is verified. Actual launch has not been re-tested here.

---

## 3. Graphics Backend Spoofing

### 3.1 Backend Selection via `CX_GRAPHICS_BACKEND`

CrossOver 26 exposes five per-bottle backends:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High Resolution Mode | — | disables pixel doubling |

**`cxbottle.conf` keys** (verified 2026-09 against CrossOver 26.3.0):

```conf
"DXMT_ENABLE_NVEXT" = "1"
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "0"
```text

### 3.2 DXMT vs D3DMetal vs DXVK

| Backend | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **DXVK** | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

**DXMT details:** DXMT (`3Shain/dxmt`) is its own D3D11→Metal translation layer. GPTK4/D3DMetal changes do not alter DXMT rendering. CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

### 3.3 GPTK4 / D3DMetal 4 Upgrade

**⚠️ Important:** GPTK4 is macOS 27-era software. On macOS 26, CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

**Performance gains** (M4 Pro, 24 GB): 120 FPS on Max settings with DXMT + `-force-d3d11` + TAAU. Without GPTK4, performance may be significantly worse.

**Installation:** Mount Apple's "Evaluation environment for Windows games" DMG and use the patcher or `swap-into-crossover.sh` to install it. The patcher can also install GPTK4 if you mount the DMG first — it is never bundled or redistributed.

---

## 4. Environment Variable Spoofing

### 4.1 `CX_GRAPHICS_BACKEND`

Sets the graphics backend per process via `cxcompatdb.so`. Our scripts bake `@loader_path/../../../lib64` rpath into `ntdll.so` using `install_name_tool`, ensuring D3DMetal initializes correctly.

### 4.2 `DXMT_ENABLE_NVEXT`

Enables DLSS upscaling through MetalFX when the DXMT NGX fix is present. Stock CrossOver 26.3's DXMT 0.80 has a bug; use TAAU or FSR3 instead, or apply the NGX fix.

### 4.3 `WINEMSYNC`

Controls Mach semaphore synchronization. MSync is on by default in bottle creation. Can be disabled for specific bottles: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh`.

### 4.3 `PROTON_ENABLE_INT3_HACK`

Force-enable the int3 dispatcher spoof regardless of process name. Used in dw-proton testing.

### 4.4 `FEX_HIDEHYPERVISORBIT`

Under CrossOver ARM, clears the CPUID hypervisor present bit. Relevant for ACE client behavior on ARM64EC.

### 4.5 `ROSETTA_ADVERTISE_AVX`

CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`
