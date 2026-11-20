# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Implemented and verified  
> **Affected component:** `dlls/ntdll/unix/signal_x86_64.c` in the patched Wine build

---

## Overview

Arknights: Endfield could not launch on Apple Silicon macOS through CrossOver because of two bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware. These bugs surfaced inside Wine's x86_64 Unix signal handler and caused the game to crash before the ACE anti-cheat even loaded.

The **Rosetta 2 signal fixes** are two novel, Wine-side patches that correct Rosetta's exception delivery so that:

1. Multi-byte `0F 1F` NOP instructions (emitted pervasively by VMProtect/TenProtect) no longer trigger illegal-instruction faults.
2. Privileged instructions such as `mov reg, cr3` are reported to Windows structured exception handling (SEH) as `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, allowing ACE's anti-VM probe to pass.

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks. They are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect- or kernel-anti-cheat-protected title, not just Endfield — and are worth reporting upstream to CodeWeavers (WineHQ Bug 45083 is the reference).

---

## The Two Bugs at a Glance

| # | Bug | Trigger | Symptom | Fix |
|---|-----|---------|---------|-----|
| 1 | Multi-byte NOP fault | `0F 1F` NOP instructions (VMProtect "tpshell") | `EXCEPTION_ILLEGAL_INSTRUCTION` → collided unwind → stack overflow | Decode NOP length and advance `RIP` past it |
| 2 | Privileged instruction misclassification | `mov rbx, cr3` (ACE anti-VM probe) | `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → ACE "driver error 13" | Deliver `EXCEPTION_PRIV_INSTRUCTION` via `is_privileged_instr()` |

---

## Bug 1: Multi-byte NOP Faults (`0F 1F`)

### The Problem

VMProtect/TenProtect (the "tpshell" layer inside `EndfieldBase.dll`) emits multi-byte `0F 1F` NOP instructions by the hundreds of thousands — for example, `0F 1F C1` (`nop ecx`). On real x86 hardware these are valid no-op instructions with zero side effects.

Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`). Wine's signal handler then routes this into Windows SEH as `EXCEPTION_ILLEGAL_INSTRUCTION`. The protector's own SEH handler processes the fault and, during its unwind, jumps back to the same faulting address. This creates an **infinite SEH recursive fault loop** ("collided unwind") that exhausts the stack before the game even reaches its main menu.

### The Fix

When an illegal-instruction fault is received and the faulting bytes begin with `0x0F 0x1F`, the handler:

1. Decodes the instruction length (ModR/M byte, optional SIB byte, and displacement).
2. Increments `RIP` past the entire NOP instruction.
3. Resumes execution normally.

Because a `0F 1F /0` NOP has **zero side effects**, skipping it is semantically exact and safe.

### Code Context

The fix is added to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`. CrossOver already had a case for CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on; the new case extends the same pattern to `0F 1F`:

```c
/* Existing CrossOver hack for CET NOPs */
case 0x1E:  /* RDSSP */
    /* skip CET-space NOP */
    break;

/* New: Rosetta 2 also faults on plain 0F 1F NOPs */
case 0x1F:
    /* Decode multi-byte NOP length and advance RIP past it */
    rip += decode_nop_length(instruction_bytes);
    break;
```text

### Result

- `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`) count drops to zero.
- The collided-unwind loop and stack overflow disappear.
- The protector runs, and ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` register successfully).

---

## Bug 2: Privileged Instruction Misclassification (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues normally.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed its internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, the handler inspects the faulting opcode using Wine's existing `is_privileged_instr()`. If the instruction is privileged, the handler delivers `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior.

### Code Context

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case */
if (is_privileged_instr(faulting_opcode))
{
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}
else
{
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```text

### Result

- ACE's anti-VM check passes completely.
- The "driver error 13" abort no longer occurs.
- ACE's kernel-mode components initialize correctly under Wine.

---

## Technical Deep Dive

### Location

Both fixes reside in:

```text
dlls/ntdll/unix/signal_x86_64.c
```text

This file is part of Wine's x86_64 Unix signal handling layer, which translates Mach exceptions and BSD signals into Windows structured exceptions.

### Signal Handler Flow

```text
Mach exception / BSD signal
        │
        ▼
segv_handler() in signal_x86_64.c
        │
        ├─► Is it an illegal-instruction fault?
        │       │
        │       ├─► Is it 0F 1F (NOP)? ───► Decode length, skip RIP ──► Resume
        │       │
        │       └─► Is it privileged (mov cr3, etc.)? ──► EXCEPTION_PRIV_INSTRUCTION
        │                                               │
        │                                               ▼
        │                                       ACE SEH handler accepts it
        │
        └─► Default handling (EXCEPTION_ILLEGAL_INSTRUCTION, etc.)
```javascript

### Related Existing Hacks

The fixes sit alongside CrossOver's pre-existing workarounds in the same function:

| Hack | Addresses |
|------|-----------|
| `handle_cet_nop` | `0F 1E` (RDSSP) NOPs Rosetta faults on |
| `emulate_xgetbv` | AVX-512 / `XGETBV` over-advertising on macOS 15+ |
| **New: `0F 1F` NOP skip** | Multi-byte NOPs Rosetta faults on |
| **New: Privileged instruction delivery** | `mov reg, cr3` misclassified as illegal instruction |

---

## Patch Inventory

The fixes are part of the patch set applied to CrossOver 26.3's Wine 11.0 source tree:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — Endfield_FineWine** | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | `KiUser*Dispatcher` int3 spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC timing |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |

Patch directories:
- `patches/x64/stage1-macos/` — the Rosetta signal fixes (this page)
- `patches/x64/stage2-dwproton/` — the dw-proton anti-cheat port

---

## Deployment

The custom Wine is built minimal (no bundled graphics libraries), so only the patched modules are surgically swapped into a copy of `CrossOver.app`. The `ntdll.so` containing the signal fixes is one of three modules swapped:

1. `lib/wine/x86_64-unix/ntdll.so` — both Rosetta fixes + `NtDelayExecution` QPC timing
2. `lib/wine/x86_64-windows/kernel32.dll` — `KiUser*Dispatcher` int3 spoof
3. `lib/wine/x86_64-windows/ntoskrnl.exe` — 17 backported NT kernel functions

### Build and Swap (Reference)

```bash

# 1. Build the patched Wine (64-bit-only, under Rosetta host)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh

# 3. Launch the patched app

open /Applications/CrossOver_Endfield_Patch.app
```yaml

The swap script also bakes `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` so that `cxcompatdb.so` (which configures graphics backends) loads correctly — without this, D3DMetal initialization fails with error `80004005`.

---

## Verification

### Confirm the Fixes Are Active

After deploying the patched CrossOver copy, verify that `ntdll.so` contains the patched signal handler:

```bash

# Check the patched module is in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Verify the ad-hoc signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

### Expected Behavior Changes

| Before Fix | After Fix |
|------------|-----------|
| Game crashes at protector stage with stack overflow | Protector runs; ACE loads |
| `c000001d` exceptions in `EndfieldBase.dll` | No `0F 1F` faults |
| ACE "driver error 13" on `mov rbx, cr3` | `EXCEPTION_PRIV_INSTRUCTION` delivered; ACE passes |
| Game fails before login screen | Login screen renders; gameplay reachable |

---

## Related Documentation

| Document | Relevance |
|----------|-----------|
| [technical.md](../technical.md) | Full technical architecture, including Section 2 on the Rosetta 2 bug fixes |
| [12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md) | Investigation record of the `EndfieldBase.dll` protector fault and root cause |
| [13-working-solution.md](../project-information/13-working-solution.md) | The complete working solution, including the two novel Rosetta discoveries |
| [07-rosetta-and-windows-spoofing.md](../project-information/07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Windows/OS spoofing levers |
| [02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md) | The dw-proton ACE patches that complement the signal fixes |
| [05-swapping-into-crossover.md](../project-information/05-swapping-into-crossover.md) | How patched Wine modules are deployed into CrossOver |
| [patches/README.md](../patches/README.md) | Patch inventory and licensing |

---

## Troubleshooting

### The Fixes Don't Appear to Be Active

| Symptom | Likely Cause | Resolution |
|---------|--------------|------------|
| Game still crashes with `c0000005` / stack overflow at protector stage | Patched `ntdll.so` not loaded | Verify you launched `CrossOver_Endfield_Patch.app`, not the stock `CrossOver.app` |
| ACE still reports "driver error 13" | `ntoskrnl.exe` or `kernel32.dll` not swapped | Re-run `scripts/swap-into-crossover.sh` and confirm all 3 modules are in place |
| `cxcompatdb.so` fails to load; D3DMetal not initialized | Missing `LC_RPATH` on `ntdll.so` | The swap script adds `@loader_path/../../../lib64`; re-run the script |
| Bundle reported as "damaged" or binaries killed with exit 137 | Broken code-signing seal | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements
