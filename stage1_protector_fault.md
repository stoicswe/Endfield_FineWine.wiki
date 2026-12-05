# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Status:** ✅ Solved — kept as the investigation record.  
> **Section:** Project History → `project-information/12-stage1-protector-fault.md`  
> **Related:** [13 — The Working Solution](13-working-solution.md), [10 — Milestone 1 Results](10-milestone-1-results.md), [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md)

The Stage 1 protector fault was the **critical path blocker** that prevented *Arknights: Endfield* from launching on Apple Silicon macOS under CrossOver. It occurs inside `EndfieldBase.dll` (Tencent's TenProtect/"tpshell" anti-tamper runtime) **before** the ACE anti-cheat ever loads. The fault is fixed by a Rosetta 2 NOP-handling patch in Wine's x86_64 Unix signal handler.

---

## 1. Overview

| Property | Detail |
|---|---|
| **Component** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") |
| **Failure stage** | Stage 1 — protector self-check, before ACE bootstrap |
| **Platform** | Apple Silicon, x86_64 Wine under Rosetta 2 |
| **CrossOver** | 26.3 / 27.0 Preview |
| **Root cause** | Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on multi-byte `0F 1F` NOPs |
| **Fix** | `0F 1F` NOP-skip in `dlls/ntdll/unix/signal_x86_64.c` |
| **Patch location** | `patches/x64/stage1-macos/` |

> **Important:** Stage 1 must clear before Stage 2 (the dw-proton ACE patches) becomes relevant. On stock CrossOver, the game never reaches ACE initialization.

---

## 2. The Failure Signature

Captured on an Apple M3, macOS 26.5.2, CrossOver 26.3.0, using `scripts/01-capture-failure.sh` with `CX_LOG` and `--wait-children`.

### 2.1 What loads successfully

- `Endfield.exe` loads at `0x140000000` (its preferred base, not relocated).
- `EndfieldBase.dll` loads at `0x6FFFFC060000` (relocated from preferred `0x180000000`).
- **No ACE module loads** — `ACE-Base64.dll`, `ACE-Service64.exe`, and `ACE-BASE.sys` are never reached.

### 2.2 The exception chain

1. `EndfieldBase.dll` performs heavy anti-debug / environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class | Hex | Meaning | Hits |
   |---|---|---|---|
   | `ProcessDebugPort` | `0x07` | Anti-debug | 21 |
   | `ProcessWow64Information` | `0x1a` | Architecture / environment detection | 71 |
   | `ProcessExecuteFlags` | `0x22` | DEP state | 137 |
   | (debug/priority-related) | `0x0c` | — | 350 |
   | `ProcessCookie` / image info | `0x24` / `0x25` | — | few |

2. Execution **jumps to the unmapped absolute address `0x6CD268`** and attempts to execute it:
   - `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` — an **execute/DEP fault**, not a data read.
   - `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

3. The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`) catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**:
   - `unwind_exception_handler detected collided unwind`
   - The handler re-invokes itself over and over.
   - Each re-fault nests a fresh exception frame.
   - After ~273 iterations, the guard page is hit → `virtual_setup_exception stack overflow` → `abort_thread(1)`.

4. The process **relaunches** (a fresh `Endfield.exe` PID appears) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced because this is a handled-exception loop, not an unhandled crash.

### 2.3 One-line trace excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

---

## 3. Root Cause Analysis

### 3.1 The faulting instruction

Instrumentation of Wine's illegal-instruction handler captured the exact bytes that faulted:

```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** VMProtect emits `0F 1F` NOPs pervasively — **23,227 of them fire in a single launch** — and each one Rosetta rejects.

### 3.2 Why Wine's existing handler missed it

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT` case in `dlls/ntdll/unix/signal_x86_64.c`) already contains a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so the NOP fell through to `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`).

### 3.3 The collided-unwind loop

The `0x6CD268` execute-fault is the protector's **mis-computed recovery** from the illegal instruction. Because the fault happens inside an `RtlUnwindEx` handler, Wine reports it as a "collided unwind" and resumes the original unwind — correct, Windows-faithful behavior. The resumed unwind re-invokes the handler continuation, which re-jumps to the same `0x6CD268`, re-faults, and nests another frame. This repeats until stack exhaustion.

> **Wine is not buggy here.** The collided-unwind loop and stack overflow are portable C, byte-identical on macOS and Linux. The root cause is that `0x6CD268` is mapped+executable on Linux but unmapped on macOS after relocation.

---

## 4. The Fix

### 4.1 Patch location

- **File:** `dlls/ntdll/unix/signal_x86_64.c`
- **Function:** `handle_cet_nop` (within `segv_handler`, `TRAP_x86_PRIVINFLT` case)
- **Patch set:** `patches/x64/stage1-macos/`

### 4.2 What the patch does

Adds a `case 0x1F` to `handle_cet_nop` that:

1. Decodes the multi-byte NOP's length (ModR/M byte, optional SIB byte, and displacement).
2. Advances `RIP` past the instruction.
3. Returns successfully so execution continues normally.

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
/* Conceptual shape of the fix */
case 0x1F:  /* multi-byte NOP, group 0F 1F */
    /* Decode instruction length: modrm, optional SIB, displacement */
    rip += nop_instruction_length;
    return EXCEPTION_CONTINUE_EXECUTION;
```

### 4.3 Verification results

| Metric | Before fix | After fix |
|---|---|---|
| `c000001d` (illegal instruction) faults | 23,227+ per launch | 0 |
| Jumps to `0x6CD268` | Constant | 0 |
| Stack overflow | Every launch | 0 |
| Protector execution | Crashes before ACE | Runs successfully |
| ACE bootstrap | Never reached | Fully loads |

After the fix, **ACE fully loads**:
- `ACE-Base64.dll`
- `ACE-Setup64.exe`
- `ACE-Service64.exe`
- Kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`)

This achieves **exact parity with working Linux/dw-proton** — the game then proceeds to Stage 2, where the `ntoskrnl.exe.KeAcquireGuardedMutex` abort is fixed by dw-proton's em-backports.

---

## 5. Related Patches and Files

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — Endfield_FineWine** | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | Build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patch directories:
- `patches/x