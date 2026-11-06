# Rosetta 2 Signal Fixes

The two novel Rosetta 2 bug fixes that make **Arknights: Endfield** run on Apple Silicon macOS under CrossOver Wine. Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and address bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

> **Why this matters:** These are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect-protected title. They are worth upstreaming to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference).

---

## Table of Contents

1. [Overview](#overview)
2. [Bug 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)](#bug-1-rosetta-faults-on-a-multi-byte-nop-0f-1f)
3. [Bug 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)](#bug-2-rosetta-mis-classifies-privileged-instructions-mov-reg-cr3)
4. [Code Location and Implementation](#code-location-and-implementation)
5. [Interaction with the Anti-Cheat Port](#interaction-with-the-anti-cheat-port)
6. [Testing and Verification](#testing-and-verification)
7. [Upstreaming](#upstreaming)
8. [See Also](#see-also)

---

## Overview

Arknights: Endfield uses **VMProtect / TenProtect** ("tpshell") protector layer in `EndfieldBase.dll` and **ACE (Anti-Cheat Expert)** anti-cheat. Both rely on x86_64 exception handling semantics that don't translate correctly through Rosetta 2. The two fixes below restore Windows-compatible exception behavior on Apple Silicon.

```mermaid
flowchart TD
    Game["Endfield.exe (x86_64 under Rosetta 2)"]
    Game --> NOP["0F 1F NOP (thousands per launch)"]
    NOP --> Rosetta1["Rosetta 2 raises EXC_BAD_INSTRUCTION"]
    Rosetta1 --> Fix1["Fix 1: Decode & skip NOP faults"]
    Fix1 --> ACE["ACE Anti-CHECK (mov rbx, cr3)"]
    ACE --> Rosetta2["Rosetta 2 raises invalid opcode fault"]
    Rosetta2 --> Fix2["Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Fix2 --> Success["✅ Protector runs, ACE loads"]
```html

---

## Bug 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)

### The Problem

VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands per launch (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects.

Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Instruction affected:**
```text
0F 1F C1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

### The Fix

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction. Since a `0F 1F /0` NOP has zero side effects, skipping it is semantically exact and safe.

**Before the fix:**
```c
// Wine's existing handle_cet_nop() had no case for 0F 1F
// The NOP fell through to c000001d (EXCEPTION_ILLEGAL_INSTRUCTION)
```text

**After the fix** (in `dlls/ntdll/unix/signal_x86_64.c`, `segv_handler` → `TRAP_x86_PRIVINFLT` case):

```c
case 0x1F:  // NEW: handle multi-byte 0F 1F NOPs
{
    // Decode the multi-byte NOP length
    // mod/rm byte, optional SIB byte, optional displacement
    BYTE modrm = ...;  // faulting instruction bytes
    BYTE sib = ...;
    int disp_size = ...;
    
    // Advance RIP past the entire NOP instruction
    // 0F 1F has zero side effects, so skipping is semantically exact
    CONTEXT_Rip(context) += instruction_length;
    return;  // Continue execution
}
```html

### Result

- `c000001d` (illegal instruction) = 0 occurrences
- `0x6CD268` (protector's mis-computed recovery) = 0 occurrences  
- Stack overflow = 0 occurrences
- **The protector runs, and ACE fully loads**

> **Why this matters generally:** This is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. [Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## Bug 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Fix location:** `dlls/ntdll/unix/signal_x86_64.c`, `segv_handler` function

```c
// In segv_handler, before the default EXCEPTION_ILLEGAL_INSTRUCTION path:
if (is_privileged_instr(faulting_address)) {
    // Rosetta 2 mis-classifies privileged instructions (e.g., mov reg, cr3)
    // as invalid opcode faults instead of General Protection Faults.
    // Deliver EXCEPTION_PRIV_INSTRUCTION to match Linux/x86 behavior.
    handle_exception(context, EXCEPTION_PRIV_INSTRUCTION, 0);
    return;
}
// Fallback: truly illegal instruction
handle_exception(context, EXCEPTION_ILLEGAL_INSTRUCTION, 0);
```text

### Result

- ACE's anti-VM check (`mov rbx, cr3`) passes completely
- **"driver error 13"** no longer occurs
- ACE kernel driver initializes successfully

---

## Code Location and Implementation

Both fixes are applied via patches in the `patches/x64/stage1-macos/` directory:

| Patch File | Purpose |
|---|---|
| `patches/x64/stage1-macos/0001-ntdll-signal_x86_64-0F-1F-NOP-skip.patch` | Bug 1: Skip multi-byte NOP faults |
| `patches/x64/stage1-macos/0002-ntdll-signal_x86_64-privileged-instr.patch` | Bug 2: Deliver EXCEPTION_PRIV_INSTRUCTION |

**Full file path in Wine source:** `dlls/ntdll/unix/signal_x86_64.c`

**Build integration:** Applied by `scripts/build-wine.sh` during the `apply` phase, after the dw-proton stage-2 patches and before the final build.

### The Complete segv_handler Logic (Simplified)

```c
static void segv_handler(void *addr, ucontext_t *context)
{
    // ... existing CrossOver CET NOP handling ...
    
    // Bug 1 fix: Handle 0F 1F multi-byte NOPs that Rosetta 2 wrongly faults on
    if (faulting_instruction_matches(0x0F, 0x1F)) {
        decode_and_skip_nop(context);
        return;
    }
    
    // Bug 2 fix: Rosetta 2 mis-classifies privileged instructions
    // (e.g., mov reg, cr3) as invalid opcode instead of #GP
    if (is_privileged_instr(faulting_address)) {
        handle_exception(context, EXCEPTION_PRIV_INSTRUCTION, 0);
        return;
    }
    
    // Default: truly illegal instruction
    handle_exception(context, EXCEPTION_ILLEGAL_INSTRUCTION, 0);
}
```text

---

## Interaction with the Anti-Cheat Port

These Rosetta fixes work in tandem with the **dw-proton anti-cheat port** (stage 2 patches):

```text
Stage 1 (Rosetta fixes)          Stage 2 (dw-proton port)
─────────────────────────        ──────────────────────────
• 0F 1F NOP skip                  • KiUser*Dispatcher int3 spoof
• Privileged instr → PRIV_INSTR   • 17 ntoskrnl.exe backports
                                  • NtDelayExecution QPC timing
                                  • ACE-CORE driver init fixes
         │                                  │
         └────────────┬─────────────────────┘
                      ▼
            ✅ Protector runs
            ✅ ACE loads
            ✅ Game reaches login
```json

**Why both are needed:**
- **Stage 1** clears the VMProtect/TenProtect protector (`EndfieldBase.dll`) — without these fixes, the game never reaches ACE at all
- **Stage 2** satisfies ACE's kernel-driver API requirements — the dw-proton patches provide the `ntoskrnl.exe` exports and timing fixes ACE needs

---

## Testing and Verification

### Test Configuration

| Component | Value |
|---|---|
| Hardware | Apple M4 Pro (12-core), 24 GB |
| macOS | 27.0 |
| CrossOver | 26.3.0 (patched) |
| Wine base | 11.0 (x86_64 under Rosetta 2) |

### Verification Checklist

- [x] `c000001d` (illegal instruction) = 0 in game process
- [x] `0x6CD268` execute-fault = 0
- [x] Collided unwind loop = 0
- [x] Stack overflow = 0
- [x] `ACE-Base64.dll` loads
- [x] `ACE-Service64.exe` loads
- [x] `ACE-Setup64.exe` loads
- [x] `ACE-BASE.sys` kernel driver registers (`\Device\ACE-BASE`)
- [x] No "driver error 13"
- [x] Game reaches login screen

### How to Verify Yourself

```bash

# 1. Build the patched Wine with both fixes applied

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Launch with debug logging to verify no illegal-instruction faults

CX_LOG="$HOME/endfield-verify.log" \
  CX_DEBUGMSG="+seh,+virtual" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# 5. Check the log for the absence of fault signatures

grep -c "c000001d" "$HOME/endfield-verify.log"    # expect 0
grep -c "collided unwind" "$HOME/endfield-verify.log"  # expect 0
grep -c "stack overflow" "$HOME/endfield-verify.log"   # expect 0
```javascript

---

## Upstreaming

These two fixes are **general CrossOver-on-Apple-Silicon bugs** that affect more than just Endfield. They should be upstreamed to CodeWeavers:

1. **The `0F 1F` NOP skip** belongs in CrossOver's `handle_cet_nop()` function alongside the existing `0F 1E` (RDSSP) case. Any VMProtect/TenProtect-protected title benefits.

2. **The privileged instruction fix** belongs in `segv_handler()` before the default `EXCEPTION_ILLEGAL_INSTRUCTION` path. Any kernel-anti-cheat that probes CR3 (or other privileged registers) benefits.

**Reference:** [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) — a VMProtect-3.x 64-bit app (MetaTrader 5) with the identical exception family, marked NEW and never solved publicly.

---

## See Also

| Document | Description |
|---|---|
| [13 — The Working Solution](13-working-solution.md) | The complete patch set and how the fixes fit together |
| [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) | The investigation that led to the `0F 1F` NOP fix |
| [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) | The stage 2 anti-cheat port that works alongside these fixes |
| [installation.md](installation.md) | How to build and deploy the patched Wine |
| [07 — Rosetta and Windows Spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and Wine-hiding levers |
