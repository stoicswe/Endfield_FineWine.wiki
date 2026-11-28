# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works · **Page:** `rosetta_signal_fixes` · **Project:** Endfield_FineWine
>
> **Status:** ✅ Implemented and verified · **Affected component:** `dlls/ntdll/unix/signal_x86_64.c` in the patched Wine build · **Relevant bugs:** WineHQ Bug 45083

---

## Overview

Arknights: Endfield could not launch on Apple Silicon macOS under CrossOver because Apple's **Rosetta 2** translation layer mishandles two classes of CPU exceptions that Windows software routinely generates. The fixes in this page correct Rosetta 2's signal delivery so that Wine's structured exception handling (SEH) behaves the same way it does on native x86_64 hardware and on Linux.

Both fixes live in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`, inside `segv_handler` and the `TRAP_x86_PRIVINFLT` case). They are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect-protected title and any kernel-mode anti-cheat that probes privileged registers — and are worth reporting to CodeWeavers (see [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)).

| Fix | What it corrects | What it unblocks |
|-----|------------------|------------------|
| **Fix 1 — Multi-byte NOP skip** | Rosetta 2 raises `EXCEPTION_ILLEGAL_INSTRUCTION` on valid `0F 1F` NOPs | VMProtect/TenProtect protector (`EndfieldBase.dll`) runs; ACE loads |
| **Fix 2 — Privileged instruction classification** | Rosetta 2 reports `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3` | ACE's anti-VM `CR3` probe passes; no more "driver error 13" |

---

## Why These Fixes Are Needed

### The protection chain

Endfield launches through three independent layers, each of which can abort the process:

1. **VMProtect / TenProtect ("tpshell")** — `EndfieldBase.dll` runs heavy anti-debug and environment probing before anything else.
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` initialize after the protector.
3. **Graphics** — Unity IL2CPP rendering through D3DMetal / DXMT (handled separately; see [graphics-performance.md](graphics-performance.md)).

On Linux with dw-proton, the protector and ACE are handled by the [dw-proton ACE patches](02-dwproton-ace-patches.md). On macOS under CrossOver, the game died **before ACE even loaded** — inside `EndfieldBase.dll` — because Rosetta 2 translated CPU exceptions differently than native x86_64 hardware or Linux.

### The captured failure

The milestone-1 capture ([10-milestone-1-results.md](10-milestone-1-results.md)) showed:

- `EndfieldBase.dll` jumps to an unmapped address `0x6CD268` → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault).
- The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**.
- The log prints `unwind_exception_handler detected collided unwind` ×273, then `virtual_setup_exception stack overflow`, and the thread dies.
- The process relaunches (anti-tamper watchdog), creating an infinite loop.

Root cause: **Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP** (`0F 1F C1` = `nop ecx`), which VMProtect emits pervasively (23,227 times in one launch). Wine's handler already skipped CET-space `0F 1E` NOPs via `handle_cet_nop`, but had no case for `0F 1F`.

---

## Fix 1 — Multi-byte NOP (`0F 1F`) Handling

### The bug

VMProtect emits multi-byte `0F 1F` NOP instructions by the hundreds of thousands. Examples:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F 00` | `nop eax` | 3-byte NOP |
| `0F 1F C1` | `nop ecx` | 3-byte NOP |
| `0F 1F 44 00 00` | `nop [rax+rax*1+0x0]` | 5-byte NOP |

On real x86_64 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, which Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION`. The protector's SEH treats this as a deliberate probe, enters its unwind handler, and the collided-unwind loop begins.

### The fix

Added a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`. When an illegal-instruction fault is received on `0x0F 0x1F`:

1. Decode the instruction length (ModR/M byte, optional SIB byte, optional displacement).
2. Increment `RIP` past the instruction.
3. Resume execution as if the NOP had executed normally.

Because a `0F 1F /0` NOP has **zero side effects**, skipping it is semantically exact and safe.

```c
/* In segv_handler / TRAP_x86_PRIVINFLT, inside handle_cet_nop: */
case 0x1F:
    /* Multi-byte NOP (0F 1F). Rosetta 2 faults on these; skip them. */
    rip += decode_nop_length(context);   /* modrm + optional SIB + disp */
    break;
```text

### Result

- `c000001d` (illegal instruction) count → 0
- `0x6CD268` faults → 0
- Stack overflow → 0
- The protector runs, and **ACE fully loads** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` registering `\\Device\\ACE-BASE`).

---

## Fix 2 — Privileged Instruction Classification (`mov reg, cr3`)

### The bug

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3      ; read CR3 (ring-0 only)
```text

On real x86 hardware or Linux KVM/Wine, executing this in user space causes a **General Protection Fault (`#GP`)**, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues normally.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */
if (is_privileged_instr(opcode))
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
else
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
```text

### Result

- ACE's anti-VM check passes completely.
- No more `KeBugCheckEx` / "driver error 13" at ACE initialization.
- The `mov cr3` probe behaves exactly as it does on Windows and Linux.

---

## Implementation Details

### File location

```javascript
dlls/ntdll/unix/signal_x86_64.c
```javascript

### Functions involved

| Function | Role |
|----------|------|
| `segv_handler` | Top-level signal handler for segmentation violations and illegal instructions |
| `handle_cet_nop` | Existing helper that skips CET-space `0F 1E` NOPs; extended with `0F 1F` case |
| `is_privileged_instr()` | Wine helper that classifies privileged opcodes (e.g. `mov reg, cr3`) |

### Patch set

The fixes are part of the stage-1 patch set in `patches/x64/stage1-macos/`:

| Patch | Contents |
|-------|----------|
| `signal_x86_64.c` | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |

The complete working solution uses 8 files (~394 lines) total; see [13-working-solution.md](13-working-solution.md) for the full inventory.

---

## Deployment

The custom Wine containing these fixes is built minimal (no graphics libraries) and the patched modules are **surgically swapped** into a copy of `CrossOver.app`. CrossOver provides D3DMetal/Metal, fonts, and TLS; only three core modules are replaced:

| Module | Location in CrossOver | Contains |
|--------|----------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (dw-proton) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (dw-proton) |

### Build and swap

```bash

# 1. Build the patched Wine (64-bit-only, under Rosetta 2)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh
```python

The swap script:
1. Copies `/Applications/CrossOver.app` to a staging folder.
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set).
3. Adds `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` so `cxcompatdb.so` loads (required for D3DMetal initialization).
4. Re-seals the bundle with an ad-hoc signature and verifies it.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

> **Important:** The `LC_RPATH` fix is required because `ntdll.so` dlopens `cxcompatdb.so` at process startup, and `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Without the rpath, D3DMetal fails to initialize with error `80004005`.

See [installation.md](installation.md) and [05-swapping-into-crossover.md](05-swapping-into-crossover.md) for full deployment details.

---

## Verification & Testing

### Confirming Fix 1 (NOP skip)

Run the game with debug logging and confirm no `c000001d` faults appear:

```bash
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+unwind,+virtual" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```text

Expected: no `EXCEPTION_ILLEGAL_INSTRUCTION` on `0
