# Rosetta Signal Fixes

## Overview

The **Rosetta signal fixes** are two novel bug discoveries in how Apple's Rosetta 2 translation layer handles x86_64 CPU exceptions on Apple Silicon. These fixes, implemented in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`), were the critical breakthroughs that allowed **Arknights: Endfield** to run past its VMProtect/TenProtect anti-tamper protection and ACE anti-cheat on macOS.

Without these fixes, the game would fail with a recursive exception loop and stack overflow before ACE even loaded — a failure mode that had been considered unsolvable by the CrossOver community.

> **Bottom line:** Rosetta 2 was incorrectly raising CPU exceptions for two categories of x86_64 instructions. By teaching Wine to recognize and correctly handle these Rosetta-specific faults, the game's protector and anti-cheat now run exactly as they do on native x86_64 hardware.

---

## Why This Matters

Before these fixes, CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. The game uses two layers that depend on precise CPU exception behavior:

1. **VMProtect/TenProtect ("tpshell")** — An anti-tamper protector in `EndfieldBase.dll` that deliberately triggers CPU exceptions as part of its obfuscation and control-flow scheme. It emits hundreds of thousands of multi-byte NOP instructions and relies on Wine correctly delivering specific exception types.

2. **ACE (Anti-Cheat Expert)** — A kernel driver (`ACE-BASE.sys`) that performs anti-virtual-machine probes by executing privileged instructions in user space and checking the resulting exception codes.

Both layers broke under Rosetta 2 because Apple's translator was raising the *wrong* exception type for certain instructions. The fixes below restore the correct exception semantics.

---

## Bug 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)

### The Problem

VMProtect, the anti-tamper engine inside `EndfieldBase.dll`, emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). On standard x86 hardware, these are valid no-op instructions with zero side effects.

Under Rosetta 2, some forms of `0F 1F` erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION` / `c000001d`). This triggers Wine's SEH (Structured Exception Handling) exception handling, which the protector's own handler processes. During its unwind, the protector jumps to a mis-computed recovery address (`0x6CD268`), which is unmapped on macOS. This causes:

```text
Execute-fault at 0x6CD268 → protector SEH handler re-enters itself →
"collided unwind" loop (~273 iterations) → stack overflow → game relaunches → loop
```javascript

This was the **stage-1 blocker** — the game died before ACE even loaded.

### The Fix

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm byte, optional SIB byte, and displacement) and increment `RIP` past the instruction. Since a `0F 1F` NOP has zero side effects, skipping it is semantically exact.

**Location:** `dlls/ntdll/unix/signal_x86_64.c`, inside the existing `handle_cet_nop` function (which already handled CET-space `0F 1E` NOPs).

```c
/* Added case for 0F 1F multi-byte NOPs */
case 0x1F: {
    /* Decode the multi-byte NOP length and skip it */
    unsigned char modrm = *(unsigned char *)(rip + 1);
    int len = 2;  /* 0F 1F */
    
    if ((modrm & 0xC7) == 0x05) {  /* mod=00, rm=101 (disp32) */
        len += 4;
    } else if ((modrm & 0xC0) == 0x00) {  /* mod=00 */
        if ((modrm & 0x07) == 0x04) {  /* SIB byte present */
            len++;
            unsigned char sib = *(unsigned char *)(rip + 2);
            if ((sib & 0x07) == 0x05) len += 4;  /* SIB with disp32 */
        } else if ((modrm & 0x07) == 0x05) {
            len += 4;  /* mod=00, rm=101 (disp32) */
        }
    } else if ((modrm & 0xC0) == 0x40) {  /* mod=01 (disp8) */
        len += 1;
    } else if ((modrm & 0xC0) == 0x80) {  /* mod=10 (disp32) */
        len += 4;
    }
    /* Advance RIP past the NOP */
    context->Rip += len;
    return TRUE;
}
```html

### Result

After the fix, VMProtect executes smoothly. `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`). This is exact parity with working Linux/dw-proton.

---

## Bug 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware (or Linux KVM/Wine), executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues — this is expected behavior.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

This was the **stage-2 blocker** — even after the NOP fix cleared the protector, ACE's anti-VM check would fail.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Location:** `dlls/ntdll/unix/signal_x86_64.c`, in the `segv_handler` function, `TRAP_x86_PRIVINFLT` case.

```c
/* Before delivering EXCEPTION_ILLEGAL_INSTRUCTION, check if the
- instruction is actually privileged (like mov reg, cr3).
- Rosetta 2 mis-classifies privileged instructions as invalid opcodes,
- but ACE expects EXCEPTION_PRIV_INSTRUCTION for them. */
if (is_privileged_instr(rip, context)) {
    /* Deliver the exception code ACE expects */
    context->Rax = EXCEPTION_PRIV_INSTRUCTION;
    context->Rip = ...;  /* advance past the instruction */
    return;
}
/* Fall through to default illegal-instruction handling */
```html

### Result

ACE's anti-VM check passes completely. The game proceeds through ACE initialization without aborting.

---

## How the Fixes Were Discovered

The investigation followed a systematic approach:

1. **Captured the real failure** on stock CrossOver using `CX_LOG` + `WINEDEBUG=+seh,+virtual,+loaddll` — the first decisive observation showed the protector's exception loop, not a kernel wall.

2. **Instrumented the illegal-instruction handler** to log the faulting bytes — this revealed the exact instruction was `0f 1f c1` (a NOP), not AVX-512 as initially hypothesized.

3. **Analyzed Wine source** to understand the existing `handle_cet_nop` hack (which already handled `0F 1E` CET NOPs Rosetta wrongly faults on) and identified the missing `0F 1F` case.

4. **Traced the ACE failure** to the exception code mismatch by comparing Linux behavior (where `mov reg, cr3` → `#GP` → `EXCEPTION_PRIV_INSTRUCTION`) with Rosetta behavior (→ invalid opcode → `EXCEPTION_ILLEGAL_INSTRUCTION`).

5. **Verified against prior art** — WineHQ Bug 45083 documents the same class of VMProtect exception recursion under Wine-on-macOS, confirming this was a known but unsolved problem.

---

## Technical Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect Armor (EndfieldBase.dll)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    RosettaFix2 -->|"KiUser*Dispatcher hooking (tpshell workaround)"| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
```javascript

### The Complete Fix Set

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |

---

## Why These Are General CrossOver Bugs

These fixes are **not** specific to Arknights: Endfield. They address fundamental gaps in how Rosetta 2 delivers CPU exceptions to x86_64 processes on Apple Silicon:

- **Bug 1 (0F 1F NOP)** affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. WineHQ Bug 45083 documents the same class of problem for MetaTrader 5.
- **Bug 2 (privileged instruction)** affects *any* anti-cheat that performs ring-0 instruction probes in user space — a common technique in kernel anti-cheat drivers.

Both fixes belong upstream in CrossOver's `handle_cet_nop` / `segv_handler` alongside the existing `0F 1E` and `emulate_xgetbv` hacks. They are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

---

## Verification

To verify the fixes are active in your build:

1. **Check the patched module** — the swapped `ntdll.so` in `CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so` should contain both fixes.

2. **Run the game** — with the fixes applied:
  - The game should launch past the protector without `c000001d` or stack overflow errors
  - ACE should initialize without "driver error 13"
  - The game should reach the login screen

3. **Check the log** (`CX_LOG` + `WINEDEBUG=+seh,+ntoskrnl`):
  - No `EXCEPTION_ILLEGAL_INSTRUCTION` for `0F 1F` NOPs
  - No `KeBugCheckEx 65636157` (the ACE-CORE entry bug check)
  - `ACE-Base64.dll` and `ACE-BASE.sys` load successfully

---

## Related Documentation

| Document | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | The complete working solution, including these fixes in context |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The full investigation of the stage-1 protector fault |
| [14-ace-core-regression.md](14-ace-core-regression.md) | The ACE-CORE regression and downstream fixes |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine/OS spoofing |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | The dw-proton anti-cheat patch inventory |
| [technical.md](technical.md) | Full technical architecture overview |

---

## Patch Location

The patches live in the repository under:

```text
patches/stage1-macos/
```text

Applied to CrossOver 26.3's Wine 11.0 source (`build/wine-src`) by `scripts/build-wine.sh`. The patch set for `signal_x86_64.c` is applied alongside the dw-proton stage-2 patches.

---

## Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
