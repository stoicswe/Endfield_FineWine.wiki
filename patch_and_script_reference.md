# Endfield_FineWine Wiki: patch_and_script_reference

## How It Works — Patch & Script Reference

This page serves as the comprehensive reference for all patches and scripts used in the Endfield_FineWine project. It documents the engineering modifications needed to run Arknights: Endfield on Apple Silicon macOS through CrossOver Wine.

> **Status (2026-09-23):** ✅ Project verified working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

---

## 1. Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on Apple Silicon macOS. The project addresses three independent compatibility layers:

1. **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) — Stage 1 blocker
2. **ACE (Anti-Cheat Expert)** — Stage 2 blocker
3. **Graphics translation pipeline** (DX11 → Metal) — Runtime rendering

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

### Key Components

| Component | Purpose | Location |
|---|---|---|
| `patches/stage1-macos/` | Rosetta 2 NOP-skip + privileged-instruction fixes | `dlls/ntdll/unix/signal_x86_64.c` |
| `patches/stage2-dwproton/` | ACE anti-cheat port (17 ntoskrnl backports, int3 spoof, QPC timing) | `dlls/kernel32/module.c`, `dlls/ntdll/unix/sync.c`, `dlls/ntoskrnl.exe/` |
| `scripts/` | Build, deploy, bottle creation, launch operations | `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, etc. |
| `docs/` | Full engineering write-up and research documentation | See [project-information/README.md](../project-information/README.md) |

---

## 2. Patch Reference

### Stage 1: Rosetta 2 Bug Fixes

These patches fix fundamental Rosetta 2 behavior on Apple Silicon that blocks VMProtect/TenProtect protected games.

#### Patch: `signal_x86_64.c` — Two Rosetta Fixes

**File:** `dlls/ntdll/unix/signal_x86_64.c`

**Fix 1: Multi-byte NOP (`0F 1F`) Skip**

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering an infinite SEH recursive fault loop and stack overflow.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

**Fix 2: Privileged Instruction (`mov cr3`) Classification**

- **Problem:** ACE kernel driver (`ACE-BASE.sys`) reads `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware, this generates a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

**Code Snippet — NOP-skip Addition:**

```c
/* Case 0x1F: multi-byte NOP (0F 1F /0–7) — Rosetta 2 fault fix */
case 0x1F:
    /* Decode instruction length: modrm byte determines format */
    uint8_t modrm = opcode[1];
    int len = 2; /* base: opcode + modrm */
    uint8_t mod = (modrm >> 6) & 0x3;
    uint8_t rm = modrm & 0x7;
    
    if (mod == 3) {
        /* RM is register — 2-byte instruction, no displacement */
        len = 2;
    } else {
        /* Effective address — may have SIB byte + displacement */
        if (mod == 0 && rm == 4) {
            /* SIB byte present */
            uint8_t sib = opcode[2];
            uint8_t scale = (sib >> 6) & 0x3;
            uint8_t index = (sib >> 3) & 0x7;
            uint8_t base = sib & 0x7;
            len = 3;
            /* Add displacement if base == 4 or mod == 1/2 */
            if (base == 4) len += 1;
            if (mod == 1 || mod == 2) len += (mod == 1 ? 1 : 2);
        } else {
            /* Displacement present based on mod */
            len = 2 + (mod == 0 ? 4 : mod == 1 ? 1 : 2);
        }
    }
    /* Advance RIP past the NOP — it has zero side effects */
    rip += len;
    break;
```html

**Fix 2 — Privileged Instruction Detection:**

```c
/* In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION: */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
    exception_record->ExceptionFlags = EXCEPTION_NON_CONTINUABLE;
    return EXCEPTION_EXECUTE_HANDLER;
}
/* Default: EXCEPTION_ILLEGAL_INSTRUCTION */
exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
```html

---

### Stage 2: dw-proton Anti-Cheat Port

These patches port the Linux dw-proton (Dawn Winery) anti-cheat solutions to CrossOver's Wine 11.0.

#### Patch A: int3-stub `KiUser*Dispatcher` Spoof

**File:** `dlls/kernel32/module.c`

**Purpose:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks/environment probes. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

**Code Snippet — int3 Stub:**

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\n\tint3\n\tint3\n\tint3");
}

# endif

```python

**Integration in `get_proc_address()`:**

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```javascript

**Gate Logic:**

```c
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
```text

#### Patch B: `NtDelayExecution` via QPC

**File:** `dlls/ntdll/unix/sync.c`

**Purpose:** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

**Code Snippet — QPC-based Wait:**

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10; /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

#### Patch C: `ntoskrnl.exe` Em-Backports (17 functions)

**File:** `dlls/ntoskrnl.exe/` (multiple files: `ntoskrnl.c`, `ntoskrnl.exe.spec`, `sync.c`, `_private.h`)

**Purpose:** Implement/stub the kernel functions ACE calls that stock Wine leaves unimplemented. Full list:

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
| 0013 | `PsGetContextThread` | implement (no arch `#ifdef`) |
| 0014 | `create_process_object` fix | fix in `ntoskrnl.c` |
| 0015 | `SeLocateProcessImageName` follow-up fix | fix |
| 0016 | `KeCapturePersistentThreadState` | stub |
| 0017 | `MmGetPhysicalMemoryRanges` | implement |
| 0018 | `PsGetProcessPeb` | implement |

---

## 3. Script Reference

### Build Scripts

#### `scripts/build-wine.sh`

Builds the patched CrossOver Wine from source.

**Usage:**

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for troubleshooting)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts-build-wine.sh build      # make -j
```yaml

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- **Dependency:** `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old".

#### `scripts/swap-into-crossover.sh`

Deploys the patched Wine into a copy of CrossOver.

**Usage — Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Usage — Manual:**

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x
