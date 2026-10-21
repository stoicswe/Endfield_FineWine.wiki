# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works  
> **Project:** Endfield_FineWine  
> **Status:** ✅ Implemented and verified  
> **Location in source:** `dlls/ntdll/unix/signal_x86_64.c`  
> **Patches:** `patches/stage1-macos/`

---

## Overview

Arknights: Endfield could not launch on Apple Silicon macOS under CrossOver because **Rosetta 2** — Apple's x86_64 → ARM64 translation layer — mishandles two classes of CPU exceptions that Wine's signal handler relies on. These bugs appear before the game's anti-cheat (ACE) even loads, inside the VMProtect/TenProtect protector layer (`EndfieldBase.dll`).

This project introduces **two novel Rosetta 2 signal-handling fixes** in Wine's x86_64 Unix signal handler (`segv_handler`). Together they allow the protector to execute and ACE to initialize, clearing the path to the login screen.

> **Why this matters:** These are general CrossOver-on-Apple-Silicon bugs, not Endfield-specific hacks. Any VMProtect/TenProtect-protected title, or any software that probes privileged instructions under Rosetta 2, can hit the same failures. See [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) for prior art.

---

## The Two Fixes at a Glance

| # | Fix | File | Function | Symptom before fix |
|---|-----|------|----------|-------------------|
| 1 | Multi-byte `0F 1F` NOP skip | `signal_x86_64.c` | `handle_cet_nop` / `segv_handler` | Infinite SEH fault loop → stack overflow |
| 2 | Privileged instruction (`mov cr3`) classification | `signal_x86_64.c` | `segv_handler` (`TRAP_x86_PRIVINFLT`) | `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → ACE "driver error 13" |

Both fixes live in **`dlls/ntdll/unix/signal_x86_64.c`** and are applied to CrossOver 26.3's Wine 11.0 tree.

---

## Fix 1: Multi-byte NOP (`0F 1F`) Fault

### The Problem

VMProtect/TenProtect emits **multi-byte `0F 1F` NOP instructions** pervasively — over 23,000 times in a single Endfield launch. Examples:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F 00` | `nop eax` | 3-byte NOP |
| `0F 1F C1` | `nop ecx` | 3-byte NOP |
| `0F 1F 84 00 00 00 00 00` | `nop dword ptr [rax+rax*1+0x00000000]` | 8-byte NOP |

On real x86 hardware these are valid no-ops with zero side effects. Under **Rosetta 2**, however, some forms of `0F 1F` erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION`).

Wine's signal handler already contains a CrossOver hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — but it had **no case for `0F 1F`**. The NOP fell through to `EXCEPTION_ILLEGAL_INSTRUCTION`, triggering Wine's SEH exception handling. The protector's SEH handler then re-entered itself during unwind, producing a **collided unwind loop** and stack overflow before the game loaded.

### The Fix

When an illegal-instruction fault is received on `0x0F 0x1F`:

1. Decode the instruction length (ModR/M byte, optional SIB byte, and displacement).
2. Increment `RIP` past the instruction.
3. Resume execution — the NOP has no side effects, so skipping it is semantically exact and safe.

This was added as a `case 0x1F` alongside the existing `0F 1E` handling in `handle_cet_nop`.

### Code Context

```c
/* In dlls/ntdll/unix/signal_x86_64.c — segv_handler / handle_cet_nop */

/* Existing: skip CET NOPs Rosetta faults on */
if (opcode == 0x0F && modrm == 0x1E) { /* 0F 1E = RDSSP / CET NOP */
    /* skip instruction */
    return TRUE;
}

/* NEW: skip multi-byte 0F 1F NOPs Rosetta faults on */
if (opcode == 0x0F && modrm == 0x1F) {
    SIZE_T len = decode_nop_length(instruction_bytes);
    context->Rip += len;
    return TRUE;
}
```html

### Result

- `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`) count drops to **0**.
- The `0x6CD268` unmapped-address execute fault (the protector's mis-computed recovery) disappears.
- Stack overflow from collided unwinds is eliminated.
- **The protector runs, and ACE fully loads.**

---

## Fix 2: Privileged Instruction (`mov cr3`) Misclassification

### The Problem

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an **anti-virtual-machine probe**:

```asm
mov rbx, cr3    ; ring-0 only instruction
```text

On real x86 hardware (or Linux KVM/Wine), executing this in user space causes a **General Protection Fault** (`#GP`). Wine converts `#GP` to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues normally.

Under **Rosetta 2**, however, executing `mov rbx, cr3` generates an **invalid opcode** fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` — matching Linux behavior.

### Code Context

```c
/* In dlls/ntdll/unix/signal_x86_64.c — segv_handler */

/* Existing fallback for unknown faults */
default:
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
    break;

/* NEW: before the fallback, check for privileged instructions */
if (is_privileged_instr(faulting_opcode)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
} else {
    exception_code = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```text

### Result

- ACE's anti-VM check passes completely.
- No more "driver error 13" on Apple Silicon.
- ACE's kernel driver initialization proceeds normally.

---

## Implementation Details

### File Location

```javascript
dlls/ntdll/unix/signal_x86_64.c
```javascript

### Function: `segv_handler`

This is Wine's x86_64 Unix segment-violation / general-protection signal handler. It translates Mach/BSD signals delivered by Rosetta 2 into Windows structured exception handling (SEH) codes. Both fixes hook into this function's exception classification logic.

### Patch Set

The fixes are distributed as part of `patches/stage1-macos/`:

| Patch | Contents |
|-------|----------|
| `0001-rosetta-0f1f-nop-skip.patch` | Multi-byte `0F 1F` NOP decode-and-skip |
| `0002-rosetta-privileged-instr.patch` | `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` |

These are applied during the build via `./scripts/build-wine.sh apply`.

### Build Requirements

- **CrossOver 26.3** source (Wine 11.0 ABI)
- **Apple Silicon Mac** (M-series) — Intel is not supported
- **Rosetta 2** installed: `softwareupdate --install-rosetta --agree-to-license`
- Build performed under `arch -x86_64` (Rosetta host)

See [docs/04-building-crossover-wine.md](04-building-crossover-wine.md) for full build instructions.

---

## Deployment

After building the patched Wine, the three patched modules are surgically swapped into a copy of CrossOver:

| Module | CrossOver Path | Contains |
|--------|---------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | **Both Rosetta signal fixes** + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (dw-proton) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (dw-proton) |

The swap script also adds the required `LC_RPATH` (`@loader_path/../../../lib64`) to `ntdll.so` so `cxcompatdb.so` can load and D3DMetal initializes correctly.

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment — see docs/05-swapping-into-crossover.md

```text

See [docs/installation.md](installation.md#2-deploy-into-crossover) for the complete deployment procedure.

---

## Verification

### Confirm the fixes are active

After deploying the patched CrossOver, launch Endfield and check the debug log:

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

Look for:
- No `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`) faults from `0F 1F` NOPs
- No `stack overflow` / `collided unwind` messages from `EndfieldBase.dll`
- ACE loads without "driver error 13"
- Game reaches the login screen

### Capture a failure log (if something goes wrong)

```bash
./scripts/01-capture-failure.sh
```bash

Use `WINEDEBUG=+ntoskrnl,+module,+loaddll` for ACE-related captures.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Game crashes immediately with stack overflow | Rosetta `0F 1F` NOP fix not applied | Verify `ntdll.so` was swapped and re-signed |
| ACE "driver error 13" | Privileged instruction fix missing | Verify `segv_handler` delivers `EXCEPTION_PRIV_INSTRUCTION` |
| `cxcompatdb.so` fails to load → error `80004005` | Missing `LC_RPATH` on `ntdll.so` | Run `install_name_tool -add_rpath "@loader_path/../../../lib64"` |
| Patched app flagged as "damaged" | Broken code-signature seal | Re-seal with `codesign --force --sign - --preserve-metadata=entitlements` |
| Old launcher opens stock CrossOver | Bundle ID baked into launcher stubs | Delete old stubs from `~/Applications/CrossOver/` and recreate from patched app |

See [docs/troubleshooting.md](troubleshooting.md) for the full troubleshooting guide.

---

## Related Documentation

| Document | Relevance |
|----------|-----------|
| [technical.md](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes) | Full architectural deep dive including both Rosetta fixes |
| [13-working-solution.md](13-working-solution.md#the-two-novel-discoveries) | Working solution summary and patch set inventory |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Detailed investigation of the stage 1 protector fault and root cause |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Windows/OS spoofing |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Building CrossOver's Wine from source on Apple Silicon |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Deploying custom Wine into CrossOver (code-signing, SIP, quarantine) |
| [installation.md](installation.md) | End-to-end installation and deployment guide |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |

---

## References

- **WineHQ Bug 45083** — VMProtect-3.x 64-bit app faults on macOS Wine with identical exception family (recursive `c0000005` + collided unwind + stack overflow). <https://bugs.winehq.org/show_bug.cgi?id=45083>
- **Wine source** — `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, `handle_cet_nop`, `is_privileged_instr`)
- **CrossOver collided-unwind fixes** — `47f94fcf5f8e`, `a9843953156b` (Tim Clem / CodeWeavers, 2024)
- **dw-proton int3 spoof** — `dlls/kernel32/module.c` (companion patch for tpshell dispatcher hooking)

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with [Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

> **⚠️ Disclaimer:** These patches are provided as-is. Using this tool to run Arknights:
