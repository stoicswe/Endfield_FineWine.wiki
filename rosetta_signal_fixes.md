# Rosetta 2 Signal Handling Fixes

## Overview

The **Rosetta 2 signal handling fixes** are two novel bug discoveries in Apple's Rosetta 2 translation layer that were identified and resolved within Wine's x86_64 Unix signal handler. These fixes are foundational to making **Arknights: Endfield** run on Apple Silicon macOS under CrossOver — they clear the VMProtect/TenProtect protector layer that previously blocked the game from launching entirely.

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and address bugs in how Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

> **Key point:** These are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect-protected title, not just Endfield. They are worth reporting to CodeWeavers (with WineHQ Bug 45083 as reference).

---

## The Problem: Why These Fixes Matter

Before these fixes, Arknights: Endfield was universally considered impossible on macOS. CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. The game failed before the anti-cheat (ACE) layer was even reached — it died inside the **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`), which is the anti-tamper layer that runs before ACE.

The protector emits specific x86_64 instruction patterns that Rosetta 2 mis-translates, causing exception faults that triggered infinite recursive exception-handling loops and stack overflows.

---

## Fix 1: Multi-byte NOP (`0F 1F`) Exception Loops

### The Bug

**Problem:** VMProtect/TenProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

### The Exception Sequence

Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM) section. The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

**The instruction (captured via instrumentation):**
```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

Rosetta 2 raises an illegal-instruction fault on a plain NOP. Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already had a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it had no case for `0F 1F`.** So our NOP fell through to `c000001d`.

VMProtect emits `0F 1F` NOPs pervasively — **23,227 of them fire in one launch** — and each one Rosetta rejects.

### The Fix

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Location:** `dlls/ntdll/unix/signal_x86_64.c`

### Result

- `c000001d` = 0
- `0x6CD268` = 0
- Stack overflow = 0
- **The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`).
- This is exact parity with working Linux/dw-proton.

---

## Fix 2: Privileged Instruction (`mov cr3`) Classification

### The Bug

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Location:** `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case)

### Result

ACE's anti-VM check passes completely. The game proceeds past the ACE initialization stage.

---

## Technical Deep Dive

### Where the Fixes Live

Both fixes are in a single file:

```javascript
dlls/ntdll/unix/signal_x86_64.c
```javascript

The `segv_handler` function handles both cases:

```c
// Simplified conceptual structure of the patched handler
static void segv_handler(int sig, siginfo_t *siginfo, void *ucontext)
{
    // ... existing context setup ...
    
    // FIX 1: Handle multi-byte NOP (0F 1F) that Rosetta wrongly faults on
    case TRAP_x86_ILLEGAL_INSTR:
        if (handle_cet_nop(rip, &context))  // includes new 0F 1F case
            return;  // NOP skipped, execution resumes correctly
        
        // FIX 2: Check if the faulting instruction is privileged
        // (e.g., mov reg, cr3) which Rosetta mis-classifies
        if (is_privileged_instr(rip))
        {
            // Deliver EXCEPTION_PRIV_INSTRUCTION (matching Linux behavior)
            // instead of EXCEPTION_ILLEGAL_INSTRUCTION
            return handle_privileged_instruction(&context);
        }
        
        // Default: deliver EXCEPTION_ILLEGAL_INSTRUCTION
        // ...
}
```javascript

### The `handle_cet_nop` Extension

The existing `handle_cet_nop` function already handled CET-space NOPs (`0F 1E`). The fix adds the `0F 1F` case:

```c
// Conceptual patch structure
static BOOL handle_cet_nop(void *rip, CONTEXT *context)
{
    const BYTE *ip = (const BYTE *)context->Rip;
    
    // Existing: handle 0F 1E (CET RDSSP NOPs)
    if (ip[0] == 0x0F && ip[1] == 0x1E)
    {
        // ... existing CET NOP handling ...
    }
    
    // NEW: handle 0F 1F (multi-byte NOPs) - Rosetta 2 bug fix
    if (ip[0] == 0x0F && ip[1] == 0x1F)
    {
        // Decode the multi-byte NOP length
        // 0F 1F is a multi-byte NOP with ModRM byte (and optional SIB + displacement)
        BYTE modrm = ip[2];
        DWORD nop_len = 3;  // 0F 1F + ModRM minimum
        
        // Handle SIB byte if present (ModRM.mod == 0 && ModRM.rm == 5)
        if ((modrm & 0xC7) == 0x05)  // mod=0, rm=101 (disp32 or SIB)
        {
            // Could be disp32 (EIP-relative) or SIB
            // Full decode logic here
            nop_len += 4;  // displacement
        }
        // Additional SIB/displacement handling as needed
        
        context->Rip += nop_len;
        return TRUE;
    }
    
    return FALSE;
}
```text

### The `is_privileged_instr` Check

```c
// In segv_handler, before the default EXCEPTION_ILLEGAL_INSTRUCTION path:
case TRAP_x86_PRIVINFLT:
    // Existing: handle_cet_nop for CET NOPs
    if (handle_cet_nop(rip, &context))
        return;
    
    // NEW: Check if instruction is privileged (e.g., mov cr3)
    // Rosetta 2 mis-classifies privileged instructions as invalid opcode
    // rather than General Protection Fault (#GP)
    if (is_privileged_instr(rip))
    {
        // Deliver EXCEPTION_PRIV_INSTRUCTION (matching Linux behavior)
        // rather than EXCEPTION_ILLEGAL_INSTRUCTION
        return deliver_exception(&context, EXCEPTION_PRIV_INSTRUCTION, ...);
    }
    
    // Fall through to default EXCEPTION_ILLEGAL_INSTRUCTION
    // ...
```text

---

## Discovery Process

### The Investigation

The fixes were discovered through a systematic investigation of the stage-1 protector fault:

1. **Capture the real failure signature** on stock CrossOver using `scripts/01-capture-failure.sh` with `CX_LOG` + `--wait-children`
2. **Instrument the illegal-instruction handler** to log the faulting bytes
3. **Found the root cause:** `0F 1F` NOPs that Rosetta 2 wrongly faults on
4. **Identified the second bug** during ACE initialization: `mov cr3` mis-classification

### Key Evidence

- **23,227** `0F 1F` NOPs fire in a single launch, each one Rosetta rejects
- The `0x6CD268` execute-fault was a **symptom**, not the root cause — it was the protector's mis-computed recovery from the illegal instruction
- The fixes achieved **exact parity** with working Linux/dw-proton behavior

---

## Impact and Significance

### What These Fixes Enable

| Before Fixes | After Fixes |
|---|---|
| Game dies in protector loop before ACE loads | Protector runs smoothly |
| `c000001d` illegal instruction faults | NOPs skipped correctly |
| `0x6CD268` execute-fault → collided unwind → stack overflow | ACE fully loads |
| "Installs, Will Not Run" | Game reaches login screen |

### General Applicability

These are **not Endfield-specific** — they are Rosetta 2 translation bugs that affect:

- Any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon
- Any Windows kernel anti-cheat that uses privileged instruction probes (`mov cr3`, `sgdt`, `slidt`, etc.)
- The broader WineHQ Bug 45083 class of VMProtect exception recursion under Wine-on-macOS

### Upstreaming

The fixes belong upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case. They should be reported to CodeWeavers with Bug 45083 as reference.

---

## Patch Location

The complete patch set lives in:

```text
patches/x64/stage1-macos/
```text

Applied to `dlls/ntdll/unix/signal_x86_64.c` during the build process (`scripts/build-wine.sh`).

The patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## Related Documentation

| Document | What it covers |
|---|---|
| [13-working-solution.md](project-information/13-working-solution.md) | ✅ The complete working solution, full patch set, deploy, and graphics/rpath lessons |
| [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) | The stage-1 investigation record — how the root cause was found |
| [10-milestone-1-results.md](project-information/10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](project-information/11-linux-vs-macos-comparison.md) | Linux-vs-macOS log comparison |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | The dw-proton ACE patches (stage 2) |
| [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine-hiding levers |
| [installation.md](installation.md) | How to build and deploy the patched CrossOver |

---

## Code Reference

The fixes are implemented in:

- **File:** `dlls/ntdll/unix/signal_x86_64.c`
- **Function:** `segv_handler` (the x86_64 Unix signal handler)
- **Helper:** `handle_cet_nop` (extended with `0F 1F` case)
- **Helper:** `is_privileged_instr` (used for the `mov cr3` classification)
- **Patch directory:** `patches/x64/stage1-macos/`

---

## Troubleshooting

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify:
- The swap paths are correct
- You launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver
- The `ntdll.so` has the correct `LC_RPATH` (`@loader_path/../../../lib64`) so `cxcompatdb.so` can load

### Game still dies in protector loop

The `0F 1F` NOP fix isn't applied. Verify:
- The patched `ntdll.so` is in place (`lib/wine/x86_64-unix/ntdll.so`)
- The build applied the `stage1-macos` patches
- You're running the patched app, not stock CrossOver

### White/blank screen after game update

A game update may reset the renderer to DirectX 12. Re-select **Launch with DirectX 11** in the Gryphline launcher. See [troubleshooting.md](troubleshooting.md).

---

## Ethical Note

These fixes are **compatibility work** in the same category as Valve's Proton on Linux — they make Wine look enough like Windows for the protector and anti-cheat's own init path to proceed. They do **not** bypass or disable anti-cheat; they allow ACE to run uninterrupted as it does on Windows.
