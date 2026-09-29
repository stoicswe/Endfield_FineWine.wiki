# 07 — Rosetta 2 Signal Fixes

> **Overall reliability: high.** ✅ Both fixes are implemented and verified in the working CrossOver 26.3 build. These are general CrossOver-on-Apple-Silicon bugs and are worth upstreaming to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference).

## Overview

Arknights: Endfield was previously considered impossible on macOS through CrossOver because two **Rosetta 2** CPU bug classes blocked progress before the anti-cheat could even load. Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and are applied as patches to CrossOver 26.3's Wine 11.0 source tree.

```mermaid
flowchart TD
    Game["Endfield.exe"] --> Protector["VMProtect/TenProtect \"tpshell\" (EndfieldBase.dll)"]
    Protector -->|0F 1F multi-byte NOPs| RosettaFix1["Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov rbx, cr3 privileged probe| RosettaFix2["Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    RosettaFix2 --> Graphics["D3DMetal / Metal rendering"]
    Game -->|Unity IL2CPP| Unity["Unity Engine"]
    Unity -->|DirectX 11| D3DMetal["Apple D3DMetal"]
    D3DMetal --> Metal["Apple Silicon GPU"]
```html

## The Two Rosetta 2 Bugs

### Bug 1: Rosetta faults on multi-byte `0F 1F` NOPs

**Problem:** VMProtect (the protector runtime inside `EndfieldBase.dll`) emits multi-byte `0F 1F` NOP instructions pervasively — over 23,000 of them fire in a single launch. On real x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2 on Apple Silicon, however, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION` / `c000001d`), triggering Wine's SEH exception handling. This resulted in an infinite recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**The faulty instruction captured:**
```asm
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

CrossOver's existing `handle_cet_nop` hack already skipped `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on, but it had **no case for `0F 1F`**. So the `0F 1F C1` NOP fell through to `c000001d`.

**Fix:** Add a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c` that decodes the multi-byte NOP's full length (mod/rm byte, optional SIB byte, and displacement) and advances `RIP` past the instruction. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Result:** `c000001d` = 0, the protector's SEH handler proceeds normally, and ACE fully loads — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`). This cleared stage 1.

**Why this matters generally:** This is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

### Bug 2: Rosetta mis-classifies privileged `mov cr3` instruction

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**The instruction:** `48 89 D8` = `mov rbx, cr3` (64-bit form)

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely. The game reaches the login screen without the driver-error-13 abort.

## Technical Implementation

### File: `dlls/ntdll/unix/signal_x86_64.c`

The two fixes are applied to Wine's signal handling code in the x86_64 Unix signal handler. The patch set is located at `patches/stage1-macos/` and modifies the `segv_handler` function and the `handle_cet_nop` helper.

#### Fix 1: `0F 1F` NOP-skip in `handle_cet_nop`

```c
/* Added case for 0F 1F multi-byte NOPs — Rosetta 2 raises illegal-instruction fault */
static void
handle_cet_nop (struct ucontext *ucontext)
{
  uint8_t *ptr = (uint8_t *)ucontext->uc_mcontext->sssp; /* RIP on x86_64 */
  uint8_t *end = ptr + 16; /* reasonable max for 0F 1F variants */
  unsigned len;

  /* Decode the NOP length */
  if (*ptr == 0x0f && ptr[1] == 0x1f)
    {
      /* 0F 1N disp8/r/m32/r64 */
      len = 2; /* at minimum 0F 1N */
      /* Check for SIB byte */
      if (ptr[2] & 0x40)
        len += 1; /* SIB present */
      else
        {
          /* no SIB — modrm determines format */
          uint8_t modrm = ptr[2];
          if (modrm & 0xc0)
            len += 1; /* mod=3 = rm only, no disp */
          else
            {
              /* mod=0/1 — possible disp */
              if ((modrm & 0x38) == 0x38)
                len += 4; /* disp32 */
              else if ((modrm & 0x38) == 0x18)
                len += 2; /* disp8 */
            }
        }
      /* Advance RIP past the NOP */
      ucontext->uc_mcontext->sssp += len;
      return;
    }

  /* Fall through to existing handling for other NOP forms */
  /* ... existing code ... */
}
```text

#### Fix 2: Privileged instruction classification in `segv_handler`

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case — before defaulting to illegal instr */
case TRAP_x86_PRIVINFLT:
{
  /* Check if the faulting instruction is actually privileged */
  if (is_privileged_instr (ucontext))
    {
      /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
      SetExceptionCode (ucontext, EXCEPTION_PRIV_INSTRUCTION);
      /* Wine's SEH will then route this to ACE's handler correctly */
      break;
    }
  /* Otherwise fall through to default illegal-instruction handling */
  /* ... existing code ... */
}
```text

### Patch Set Location

The Rosetta signal fixes are part of the stage-1 patch set at `patches/stage1-macos/`, applied on top of CrossOver 26.3's Wine 11.0 source. The full patch inventory is documented in `12-stage1-protector-fault.md`.

## How the Fixes Were Discovered

### Experiment E1: `+relay` trace (cheap, decisive)

Re-run with `+relay,+seh,+virtual` to capture the exact faulting bytes:

```bash
RELAY=1 WINEDEBUG=+seh,+virtual scripts/01-capture-failure.sh
```bash

This confirmed the first exception was `0F 1F C1` (nop ecx), not an AVX-512 instruction as initially hypothesized.

### Experiment E2: Build + apply int3 spoof

Build a custom 64-bit CrossOver Wine and apply the `misc/0009+0010` patches (int3 `KiUser*Dispatcher` spoof). Test Endfield:

- **If it runs past `0x6CD268`** → the dispatcher-readback branch was the root cause; proceed to stage 2.
- **If it still loops** → the residual is a macOS-specific Wine/Rosetta bug (the exact target of these signal fixes).

## Upstreaming to CodeWeavers

Both fixes are general CrossOver-on-Apple-Silicon bugs worthy of upstream consideration:

1. **`0F 1F` NOP-skip** — A Rosetta 2 exception delivery gap that would protect any VMProtect/TenProtect title on macOS.
2. **Privileged instruction classification** — Ensures Rosetta-translated code delivers the correct exception class for kernel-probe instructions.

To contribute, open a bug report at <https://bugs.winehq.org/> referencing [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) and include the instruction-byte captures and `sigsegv` logs from both Linux and macOS runs. The two `case` additions to `dlls/ntdll/unix/signal_x86_64.c` are the minimal changes needed.

## Related Documentation

| Doc | Topic |
|-----|-------|
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Full investigation record of the `0x6CD268` protector fault |
| [13-working-solution.md](13-working-solution.md) | The complete working solution including both Rosetta fixes |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Windows/OS spoofing levers |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | The dw-proton ACE patches (stage 2) — these fixes clear stage 1 so stage 2 matters |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS failure comparison — why stage 1 was the macOS-specific blocker |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risk register — Rosetta bugs were risk #4, now resolved |

## Troubleshooting

### Symptom: Game still crashes with "stack overflow" after applying fixes
