# Rosetta 2 Signal Fixes

> **Section:** How It Works · **Page:** `rosetta_signal_fixes` · **Project:** FineWine

The Rosetta 2 signal fixes are two Wine patches that correct how Apple's Rosetta 2 translation layer delivers CPU exceptions for certain x86_64 instructions. Without them, **Arknights: Endfield** cannot launch under CrossOver on Apple Silicon: the game's protector crashes before it even loads, and its anti-cheat (ACE) aborts with "driver error 13".

Both fixes live in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) and are applied via `patches/x64/stage1-macos/0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch`.

---

## Contents

- [Overview](#overview)
- [Why Rosetta 2 Breaks Endfield](#why-rosetta-2-breaks-endfield)
- [Fix 1: Multi-byte NOP (`0F 1F`) Faults](#fix-1-multi-byte-nop-0f-1f-faults)
- [Fix 2: Privileged Instruction Mis-classification](#fix-2-privileged-instruction-mis-classification)
- [Implementation Details](#implementation-details)
- [Verification & Testing](#verification--testing)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [References](#references)

---

## Overview

| Property | Value |
|---|---|
| **File** | `dlls/ntdll/unix/signal_x86_64.c` |
| **Patch** | `patches/x64/stage1-macos/0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch` |
| **Architecture** | x86_64 Wine under Rosetta 2 (Apple Silicon) |
| **Affected components** | VMProtect/TenProtect protector (`EndfieldBase.dll`), ACE anti-cheat |
| **Status** | ✅ Fixed and deployed |

These are **general CrossOver-on-Apple-Silicon bugs**, not Endfield-specific workarounds. They fix a whole class of VMProtect/TenProtect-protected games and kernel anti-cheat drivers that run under Rosetta 2.

---

## Why Rosetta 2 Breaks Endfield

On Apple Silicon, CrossOver's Wine is an **x86_64 build translated by Rosetta 2** (x86_64 → arm64). Endfield loads in two stages:

1. **Stage 1 — Protector self-check:** `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") runs anti-debug and environment probes, then drives control flow through its own structured exception handling (SEH) handlers.
2. **Stage 2 — ACE init:** The ACE kernel driver reads CPU control registers and performs timing checks.

Rosetta 2 raises CPU exceptions differently than a real x86_64 CPU or Linux's signal delivery. Wine's signal handler assumes Linux/x86 semantics, so when Rosetta 2 delivers an unexpected exception type, Wine mis-handles it:

- The protector enters a **collided unwind loop** → stack overflow → game relaunches forever.
- ACE receives the **wrong exception code** → fails its anti-VM check → "driver error 13".

> [!NOTE]
> The macOS failure is **earlier and different** from the Linux failures that dw-proton fixes. On Linux, the game reaches ACE init and then aborts on a missing `ntoskrnl` export. On macOS, it dies inside the protector **before ACE loads at all**. See [11 — Linux vs. macOS comparison](../project-information/11-linux-vs-macos-comparison.md).

---

## Fix 1: Multi-byte NOP (`0F 1F`) Faults

### The Problem

VMProtect emits multi-byte `0F 1F` NOP instructions pervasively (over 100,000 times in a single launch). Examples:

| Instruction | Meaning | x86 behavior |
|---|---|---|
| `0F 1F C1` | `nop ecx` | Valid no-op |
| `0F 1F 00` | `nop [eax]` | Valid no-op |

On real x86 hardware these are harmless no-ops. Under Rosetta 2, some forms raise an **illegal-instruction fault** (`EXCEPTION_ILLEGAL_INSTRUCTION`, `0xC000001D`).

Wine's `segv_handler` already has a `handle_cet_nop` case that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on, but it had **no case for `0F 1F`**. The NOP fell through to the illegal-instruction path.

### The Failure Chain

```text
EXCEPTION_ILLEGAL_INSTRUCTION at 0F 1F NOP
  → Protector's SEH handler catches it
  → During unwind, handler jumps to a computed address (0x6CD268)
  → That address is unmapped under Wine → another execute fault
  → Handler re-enters itself → collided unwind
  → ~273 nested exceptions → stack overflow
  → Thread dies, process relaunches → infinite loop
```text

### The Fix

Added a `case 0x1F` to `handle_cet_nop` in `signal_x86_64.c`. When an illegal-instruction fault occurs at a `0F 1F /0` NOP:

1. Decode the instruction length (prefixes, ModRM, optional SIB, displacement).
2. Advance `RIP` past the NOP.
3. Resume execution as if nothing happened.

A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe. `LOCK`-prefixed, reserved `/reg`, and incomplete encodings still fault normally.

```c
/* In handle_cet_nop, signal_x86_64.c */
case 0x1F:
    if (modrm_reg == 0)  /* NOP, not some other 0F 1F variant */
    {
        rip += instruction_length;  /* skip past the NOP */
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    break;
```text

### Result

| Metric | Before | After |
|---|---|---|
| `c000001D` faults | 100,000+ per launch | 0 |
| `0x6CD268` faults | Constant | 0 |
| Stack overflow | Every launch | 0 |
| Protector status | Crashes before ACE | Runs; ACE loads |

> [!TIP]
> This fix is worth upstreaming to CodeWeavers alongside their existing `0F 1E` case. See [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083), a near-exact analog (MetaTrader 5 under VMProtect on macOS).

---

## Fix 2: Privileged Instruction Mis-classification

### The Problem

ACE's kernel driver reads the `CR3` control register as an anti-VM probe:

```asm
mov rbx, cr3    ; privileged instruction, ring 0 only
```text

On real x86 hardware (and under Wine on Linux), this raises a **General Protection Fault** (`#GP`) in user space. Wine converts `#GP` into `EXCEPTION_PRIV_INSTRUCTION`, which ACE's SEH handler catches and continues from.

Under Rosetta 2, the same instruction raises an **invalid opcode** fault instead. Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE got the wrong exception code, failed its check, and aborted with **"driver error 13"**.

### The Fix

In the illegal-instruction fault path, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting instruction with Wine's existing `is_privileged_instr()`. If it is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` — matching Linux behavior.

```c
/* In the illegal-instruction path, signal_x86_64.c */
if (is_privileged_instr(instruction))
    return EXCEPTION_PRIV_INSTRUCTION;
return EXCEPTION_ILLEGAL_INSTRUCTION;
```text

### Result

| Metric | Before | After |
|---|---|---|
| `mov reg, cr3` exception | `ILLEGAL_INSTRUCTION` | `PRIV_INSTRUCTION` |
| ACE anti-VM check | Fails → driver error 13 | Passes |
| ACE driver load | Blocked | Loads (`\\Device\\ACE-BASE`) |

---

## Implementation Details

### Patch Location

```text
patches/x64/stage1-macos/
└── 0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch
```text

### What the Patch Touches

| File | Change |
|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | `0F 1F` NOP skip + privileged-instruction exception reclassification |
| `dlls/kernel32/module.c` | (dw-proton) `KiUser*Dispatcher` int3 stub — separate fix, applied after this one |
| `dlls/ntdll/unix/sync.c` | (dw-proton) `NtDelayExecution` QPC timing — separate fix |

### Build & Deploy

The fixes are part of the minimal 64-bit Wine build. They are swapped into CrossOver along with the other patched modules:

```bash

# 1. Build the patched Wine (64-bit only)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. The patched ntdll.so now contains both Rosetta fixes

```sql

The swap script also adds the `@loader_path/../../../lib64` rpath to `ntdll.so` so that `cxcompatdb.so` (graphics backend selection) loads correctly — see [05 — Swapping into CrossOver](../project-information/05-swapping-into-crossover.md).

---

## Verification & Testing

### Confirm the Fixes Are Present

After deploying the patched CrossOver, verify that `ntdll.so` contains the signal fixes:

```bash

# Check the patched module is in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Verify the bundle seal

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

### Expected Runtime Behavior

When Endfield launches successfully:

1. `EndfieldBase.dll` loads at a relocated base (e.g. `0x6FFFxxxx`).
2. The protector runs its `0F 1F` NOP-heavy code without `c000001D` faults.
3. `ACE-Base64.dll`, `ACE-Service64.exe`, and `ACE-BASE.sys` load.
4. The game reaches the login screen.

### Debug Logging

Capture a launch log to confirm no protector faults occur:

```bash
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+loaddll,+module,+process" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```python

Look for:
- `seh:dispatch_exception code=c000001d` — should **not** appear at `0F 1F` NOPs.
- `err:virtual:virtual_setup_exception stack overflow` — should **not** appear.
- `set_graphics_backend using d3dmetal` — confirms the rpath fix worked.

> [!IMPORTANT]
> CrossOver's `bin/wine` is a Perl wrapper that overwrites exported `WINEDEBUG`. Always pass channels with `--debugmsg`, not `WINEDEBUG=...`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Game relaunches in a loop, no window | Protector still hitting `0F 1F` NOPs | Confirm `ntdll.so` was swapped; check `codesign --verify` passed |
| "driver error 13" from ACE | Privileged instruction still mis-classified | Confirm the `is_privileged_instr()` check is in the patched `ntdll.so` |
| `cxcompatdb.so` fails to load, D3DMetal not selected | Missing `LC_RPATH` on `ntdll.so` | Re-run `swap-into-crossover.sh` (it adds the rpath automatically) |
| Patched app reported as "damaged" | Broken bundle seal | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements <app>` |
| `wineserver --version` exits 137 | `com.apple.provenance` xattr on the bundle | Remove quarantine: `xattr -drs com.apple.quarantine <app>` |

> [!WARNING]
> Do **not** strip the bundle signature entirely (CXPatcher's default behavior). On Apple Silicon, every Mach-O needs at least an ad-hoc signature to execute. Instead, re-seal the outer bundle with `--preserve-metadata=entitlements` as the swap script does.

---

## Related Documentation

| Page | What it covers |
|---|---|
| [technical.md](../technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes) | Full technical
