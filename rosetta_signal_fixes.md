# Rosetta 2 Signal Fixes

## Overview

The **Rosetta 2 signal fixes** are two novel bug discoveries in how Apple's Rosetta 2 translation layer handles CPU exceptions for x86_64 instructions on ARM64 hardware. Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and were critical to making **Arknights: Endfield** launch on Apple Silicon macOS.

These fixes address previously unknown Rosetta 2 translation bugs that affect **any** VMProtect/TenProtect-protected game running under CrossOver on Apple Silicon. They are general CrossOver-on-Apple-Silicon bugs and are worth upstreaming to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference).

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect/TenProtect Armor"]
    Armor -->|0F 1F multi-byte NOPs| Fix1["Rosetta Fix 1: Decode & skip NOP faults"]
    Fix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 privileged probe| Fix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Fix2 --> Load["Game loads successfully"]
```html

---

## Fix 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)

### The Problem

VMProtect (the obfuscation/anti-tamper layer used by TenProtect) emits multi-byte `0F 1F` NOPs by the hundreds of thousands per launch (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects.

Under Rosetta 2, however, certain forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Measured impact:** 23,227 `0F 1F` NOPs fired in a single launch, each one rejected by Rosetta 2.

### The Fix

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Location:** `dlls/ntdll/unix/signal_x86_64.c` → `handle_cet_nop()` function

```c
// Added case for 0F 1F NOP handling
case 0x1F: {
    /* Decode multi-byte NOP length: modrm + optional SIB + displacement */
    BYTE modrm = context->Rip[1];
    BYTE sib = 0;
    int len = 2;  /* 0F 1F */

    /* ModRM: mod=11 → no SIB/displacement, otherwise may have SIB+disp */
    if ((modrm & 0xC7) != 0xC0) {  /* mod != 11 */
        if ((modrm & 0x07) == 0x04) {  /* rm == 100 → SIB present */
            sib = context->Rip[2];
            len++;
        }
        /* displacement based on mod field */
        BYTE mod = modrm >> 6;
        if (mod == 0 && (modrm & 0x07) == 0x05) len += 4;  /* RIP-relative */
        else if (mod == 1) len += 1;
        else if (mod == 2) len += 4;
    }
    context->Rip += len;
    return TRUE;  /* handled */
}
```html

### Why This Is Safe

A `0F 1F /0` NOP has **zero side effects** — it does not modify any registers, flags, or memory. Skipping it is semantically exact and safe. The fix is analogous to CrossOver's existing `handle_cet_nop` hack that already skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on.

### Result

After this fix:
- `c000001d` (illegal instruction) = **0 occurrences**
- `0x6CD268` execute-fault = **0 occurrences**
- Stack overflow = **0 occurrences**
- The protector runs, and **ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`)

This achieves **exact parity with working Linux/dw-proton**.

---

## Fix 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Location:** `dlls/ntdll/unix/signal_x86_64.c` → `segv_handler()` → `TRAP_x86_PRIVINFLT` case

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */
if (is_privileged_instr(context))
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION, context);
else
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, context);
```text

### Why This Matters

This fix ensures that ACE's anti-VM check passes completely. Without it, the game fails with driver error 13 before reaching the login screen.

### Result

After this fix:
- ACE's `mov cr3` anti-VM probe **passes completely**
- No more "driver error 13"
- The game proceeds to login and full gameplay

---

## Code Location & Patch Details

Both fixes are in a single file:

| File | Function | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | `handle_cet_nop()` | `0F 1F` multi-byte NOP skip |
| `dlls/ntdll/unix/signal_x86_64.c` | `segv_handler()` | Privileged instruction classification |

The patches live in [`patches/stage1-macos/`](../patches/stage1-macos/) and are applied by `scripts/build-wine.sh` between the `misc` and `stage2-dwproton` patch sets.

### Patch Files

```bash
patches/stage1-macos/
├── 0001-ntdll-Add-0F-1F-NOP-skip-in-handle_cet_nop.patch
└── 0002-ntdll-Deliver-EXCEPTION_PRIV_INSTRUCTION-for-privileged.patch
```bash

---

## Technical Architecture Context

### How the Fixes Fit Into the Stack

```text
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ▼
VMProtect/TenProtect Armor (EndfieldBase.dll)
    │  emits 0F 1F NOPs → Rosetta 2 faults → Fix 1 decodes & skips
    ▼
ACE Anti-Cheat (ACE-BASE.sys, ACE-Base64.dll)
    │  mov cr3 probe → Rosetta mis-classifies → Fix 2 delivers PRIV_INSTRUCTION
    ▼
Unity Engine (unityplayer.dll, GameAssembly.dll)
    │
    ▼
Graphics: DXMT / D3DMetal → Metal → Apple Silicon GPU
```text

### The Signal Handler Flow

```c
/* Simplified flow in signal_x86_64.c */

static BOOL handle_cet_nop(void)
{
    /* Existing: handle 0F 1E (CET RDSSP NOPs) */
    /* NEW: handle 0F 1F (VMProtect multi-byte NOPs) */
    switch (context->Rip[0]) {
    case 0x0F:
        switch (context->Rip[1]) {
        case 0x1E: /* existing CET NOP handling */
        case 0x1F: /* NEW: VMProtect NOP handling */
            decode_and_skip_nop();
            return TRUE;
        }
    }
    return FALSE;
}

void segv_handler(int sig, siginfo_t *si, void *uc)
{
    /* ... existing fault classification ... */
    
    /* NEW: privileged instruction check before defaulting */
    if (fault == TRAP_x86_PRIVINFLT) {
        if (is_privileged_instr(context))
            deliver_exception(EXCEPTION_PRIV_INSTRUCTION, context);
        else
            deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION, context);
    }
}
```text

---

## Why These Fixes Are General

These are **not** Endfield-specific hacks. They fix Rosetta 2 translation bugs that affect **any** VMProtect/TenProtect-protected game under CrossOver on Apple Silicon:

| Bug | Affects | Prior Art |
|---|---|---|
| `0F 1F` NOP fault | Any VMProtect/TenProtect game with multi-byte NOPs | [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) (MetaTrader 5, same exception family) |
| Privileged instruction mis-classification | Any game using `mov reg, cr3` anti-VM probes | [WineHQ Bug 34254](https://bugs.winehq.org/show_bug.cgi?id=34254) (similar terminal signature) |

Both fixes belong upstream in CrossOver's `handle_cet_nop` and `segv_handler` alongside their existing `0F 1E` case.

---

## Related Documentation

| Document | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ Start here — the full working solution, patch set, and deploy |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The investigation that found these fixes |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The original failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Why these fixes were necessary-but-not-sufficient |
| [technical.md](technical.md) | Full technical architecture deep dive |
| [installation.md](installation.md) | How to build and deploy the patched Wine |

---

## Troubleshooting

### "Driver error 13" still appears

Verify that the patched `ntdll.so` is actually loading. Check that you launched the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), not the stock one. The swap paths in `swap-into-crossover.sh` should handle this automatically.

### Game still crashes with stack overflow

Verify that the `0F 1F` NOP fix is applied. Check the build log to confirm `patches/stage1-macos/0001` was applied cleanly. If the patch failed to apply, the NOP skip case won't exist in the compiled binary.

### The fixes don't seem to take effect

Ensure you're running the **patched** CrossOver copy. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created and re-create them from the patched copy.

### Need to report these bugs to CodeWeavers

These are general CrossOver-on-Apple-Silicon bugs. Reference [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) and [Bug 34254](https://bugs.winehq.org/show_bug.cgi?id=34254) when reporting. Include the exact `0F 1F` byte sequence and the `mov cr3` instruction context from your logs.

---

## Patch Inventory

For the complete patch set including these fixes:

| Stage | Patches | Purpose |
|---|---|---|
| `stage1-macos/` | 2 patches | **These Rosetta signal fixes** |
| `stage2-dwproton/` | 29+ patches | dw-proton anti-cheat ports (ntoskrnl, kernel32, sync) |
| `ace-core/` | 17+ patches | ACE-CORE driver regression fixes |

See [`patches/README.md`](../patches/README.md) for the full inventory and licensing information.
