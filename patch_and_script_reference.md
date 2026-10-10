# Patch & Script Reference

This page documents every patch and script in the Endfield_FineWine project. It is the definitive reference for how the compatibility layer is assembled, what each component does, and how to use them.

---

## Table of Contents

1. [Patch Inventory](#patch-inventory)
2. [Stage 1: macOS Rosetta Fixes](#stage1-macos-rosetta-fixes)
3. [Stage 2: dw-proton Anti-Cheat Ports](#stage2-dwproton-anti-cheat-ports)
4. [Graphics Patches](#graphics-patches)
5. [Script Reference](#script-reference)
6. [How Patches and Scripts Fit Together](#how-patches-and-scripts-fit-together)
7. [Licensing](#licensing)

---

## Patch Inventory

The patch set is organized into two stages plus a graphics family. All patches apply to **CrossOver 26.3's Wine 11.0** source tree.

| Stage | Directory | Origin | Purpose |
|---|---|---|---|
| **Stage 1** | `patches/stage1-macos/` | **Original** — Endfield_FineWine | Fix two Rosetta 2 CPU exception bugs |
| **Stage 2** | `patches/stage2-dwproton/` | dw-proton (Dawn Winery) | Port ACE anti-cheat compatibility patches |
| **Graphics** | `patches/moltenvk/` | mary-ext fork | Patch MoltenVK for Endfield's Vulkan renderer |

**Total:** 8 files, ~394 lines of patches.

---

## Stage 1: macOS Rosetta Fixes

These are the two novel discoveries that make the entire project work. Both live in `dlls/ntdll/unix/signal_x86_64.c` and fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Patch 1: `0F 1F` Multi-Byte NOP Skip

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Location in handler:** `segv_handler` → `handle_cet_nop`  
**Problem:** VMProtect (the anti-tamper protector in `EndfieldBase.dll`) emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This caused an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// In handle_cet_nop(), add a case for 0x1F:
case 0x1F: {
    /* Decode multi-byte NOP length: modrm + optional SIB + displacement */
    BYTE modrm = context->Rax >> 8;  /* simplified — actual decode reads memory */
    unsigned len = 2;  /* 0F 1F */
    if ((modrm & 0xC7) == 0x05) {    /* mod=00, rm=101 (no modrm displacement) */
        /* no SIB, no displacement */
    } else {
        len += 1;  /* modrm byte */
        if ((modrm & 0x07) == 0x04) {  /* SIB present */
            len += 1;
        }
        /* displacement based on mod field */
        if ((modrm & 0xC0) == 0x40) len += 1;      /* mod=01: disp8 */
        else if ((modrm & 0xC0) == 0x80) len += 4; /* mod=10: disp32 */
    }
    context->Rip += len;
    return TRUE;
}
```html

**Result:** VMProtect executes smoothly without crashing. The protector runs, and ACE fully loads.

### Patch 2: Privileged Instruction Classification

**File:** `dlls/ntdll/unix/signal_x86_64c`  
**Location:** `segv_handler` → `TRAP_x86_PRIVINFLT` case  
**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler, TRAP_x86_PRIVINFLT case:
if (is_privileged_instr(context)) {
    // Rosetta mis-classified a privileged instruction as illegal.
    // Deliver EXCEPTION_PRIV_INSTRUCTION to match Linux/Wine behavior.
    return handle_exception(context, EXCEPTION_PRIV_INSTRUCTION, TRUE);
}
// Fall through to default illegal instruction handling...
```text

**Result:** ACE's anti-VM check passes completely. The game reaches the login screen.

### Why These Are General Fixes

Both patches fix **general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect-protected game or any game using kernel anti-cheat. They are worth upstreaming to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference).

---

## Stage 2: dw-proton Anti-Cheat Ports

These patches originate from the **[dw-proton (Dawn Winery)](https://dawn.wine/)** project, which solved ACE anti-cheat execution under Proton on Linux. They have been ported to CrossOver's Wine 11.0.

### Patch 3: `KiUser*Dispatcher` int3 Spoof

**File:** `dlls/kernel32/module.c`  
**Origin:** Ziia Shi (`mkrsym1@gmail.com`), gated by NelloKudo  
**Problem:** tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. Under Wine, these dispatcher entry points differ from Windows in both address and prologue bytes. tpshell reads them and computes a branch target from their contents — under Wine it derives a wrong constant target, causing the `0x6CD268` execute-fault loop.

**Fix:** Spoof `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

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
        if ((p = wcsrchr(name, L'/')))  name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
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

// In get_proc_address():

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```python

**Gate:** Only applies to processes named `Endfield.exe` or `EM-Win64-Shipping.exe`, or when `PROTON_ENABLE_INT3_HACK=1` is set. Guarded by `#ifdef __x86_64__` — this is why the project targets an x86_64 CrossOver build under Rosetta 2.

### Patch 4: `NtDelayExecution` QPC Timing

**File:** `dlls/ntdll/unix/sync.c`  
**Origin:** Etaash Mathamsetty  
**Problem:** ACE performs timing checks sensitive to sleep granularity. Under Rosetta 2 + CrossOver MSync, standard relative waits can diverge enough to trigger anti-cheat timeouts.

**Fix:** Replace relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops.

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

### Patch 5: `ntoskrnl.exe` Em-Backports (17 Functions)

**File:** `dlls/ntoskrnl.exe/ntoskrnl.c` + `.spec`  
**Origin:** Etaash Mathamsetty  
**Problem:** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Stock Wine leaves many of these unimplemented, causing "unimplemented function ntoskrnl.exe" aborts.

**Fix:** Backport implementations and stubs for 17 missing functions:

| # | Function | Type |
|---|---|---|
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
| 14 | `create_process_object` fix | fix in ntoskrnl.c |
| 15 | `SeLocateProcessImageName` follow-up | fix |
| 16 | `KeCapturePersistentThreadState` | stub |
| 17 | `MmGetPhysicalMemoryRanges` | implement |
| 18 | `PsGetProcessPeb` | implement |

### Additional dw-proton Patches

| File | Purpose |
|---|---|
| `dlls/wdfldr.sys/` (3 patches) | Windows Driver Framework loader stubs for `ace-base.sys` to bind against |
| `dlls/ntoskrnl.exe` `KeGetCurrentIrql` | IRQL stub |
| `dlls/win32u/vulkan.c` | `SONAME_LIBVULKAN` fallback (minimal build compiles) |
| `dlls/ntdll/unix/sync.c` | Stop unwinding on access violation |
| `dlls/kernelbase/loader.c` | `VersionService.exe` delay return timing hack |

---

## Graphics Patches

### MoltenVK Patches

**Directory:** `patches/moltenvk/`  
**Origin:** [mary-ext's crossover-wine-endfield fork](https://github.com/mary-ext/crossover-wine-endfield)  
**Purpose:** Fix three remaining issues with Endfield's experimental Vulkan renderer under CrossOver:

1. **GPU hang in Snowy Forest** — teleporting to this area hangs the GPU, causing macOS to kill WindowServer and log the user out
2. **TAAU/FSR3 artifacts** near Recycling Stations
3. **Stutter** until Metal's pipeline cache is built

The FineWine Patcher ships a pre-built patched MoltenVK from version 1.1.0 onward (nightlies included). To build it yourself:

```bash
scripts/build-moltenvk.sh    # needs full Xcode
scripts/package.sh
scripts/apply-modules.sh
```bash

---

## Script Reference

All scripts live in `scripts/`. They are **MIT-licensed**.

### `build-wine.sh`

**Purpose:** One-shot build of the patched Wine. Runs deps → fetch → patch → configure → build.

```bash
./scripts/build-wine.sh all          # full pipeline (~20-60 min)
```python

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Key details:**
- Builds a **64-bit-only Wine** with the standard toolchain (no `cx-llvm` / `win32on64` needed — Endfield is 64-bit only)
- Build is intentionally minimal (no bundled fonts/TLS/graphics libs)
- Output: `build/wine-build64/`

### `swap-into-crossover.sh`

**Purpose:** Deploy the patched Wine into a copy of CrossOver. Swaps only 3 core modules plus optional GPTK4 D3DMetal.

```bash
./scripts/swap-into-crossover.sh
```bash

**What it does:**
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (em-backports)
3. Optionally replaces GPTK4's D3DMetal if `GPTK_DIR` points at it
4. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (critical for `cxcompatdb.so` → D3DMetal)
5. Re-seals the whole bundle with ad-hoc signature
6. Verifies the bundle, then moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

**Optional mod-chain phase** (env-gated):

```bash
