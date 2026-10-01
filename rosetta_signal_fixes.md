# Rosetta 2 Signal Handling Fixes

> **Location:** `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler)
> **Status:** ✅ Solved — these are the two novel discoveries that unblock Endfield on Apple Silicon.
> **Upstream value:** General CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083). Worth reporting to CodeWeavers.

## Overview

Arknights: Endfield uses **VMProtect/TenProtect** ("tpshell") armor and **ACE anti-cheat**, both of which rely on precise x86_64 exception delivery. Under Rosetta 2 translation, two distinct CPU fault classifications diverge from real hardware behavior, causing the game to crash before ACE even loads.

These fixes address the **stage-1 protector fault** (the `0x6CD268` execute-fault loop in `EndfieldBase.dll`). Without them, the dw-proton anti-cheat patches ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)) never get a chance to run.

```mermaid
flowchart LR
    A[EndfieldBase.dll<br/>VMProtect/TenProtect] -->|0F 1F NOP| B(Rosetta Bug 1<br/>Illegal Instruction)
    A -->|mov cr3 probe| C(Rosetta Bug 2<br/>Wrong Exception Code)
    B --> D[SEH Collided Unwind<br/>Stack Overflow]
    C --> E[ACE Driver Error 13]
    F[Fix 1: NOP Skip] --> A
    G[Fix 2: Privileged Instr] --> A
```html

---

## Bug 1: Rosetta Faults on a Plain NOP (`0F 1F`)

### The Problem

VMProtect emits **multi-byte `0F 1F` NOPs** pervasively (23,227+ fire in a single launch). On real x86 hardware, these are valid no-ops with zero side effects. Under Rosetta 2, certain `0F 1F` encodings erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION` / `c000001d`).

Wine's `segv_handler` already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`**. Our NOP falls through to `c000001d`.

### The Fault Chain

1. Protector executes `0F 1F C1` (`nop ecx`)
2. Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION`
3. Protector's SEH handler catches it, unwinds, and **jumps to constant absolute address `0x6CD268`** (unmapped on macOS)
4. `jmp 0x6CD268` → `c0000005` EXECUTE fault
5. Wine's `unwind_exception_handler` detects a **collided unwind** and resumes the original unwind
6. The resumed unwind re-invokes the handler → re-jmps to `0x6CD268` → re-faults
7. Loops ~273× until stack overflow → thread dies → process relaunches (anti-tamper watchdog)

### The Fix

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (ModRM + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Patch location:** `patches/stage1-macos/` → `dlls/ntdll/unix/signal_x86_64.c`

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */
case 0x1F:
    /*
    - Rosetta 2 erroneously faults on multi-byte NOPs (0F 1F).
    - Decode length from ModRM/SIB and skip past the instruction.
    - These NOPs have no side effects; skipping is safe.
     */
    {
        unsigned char *insn = (unsigned char *)uc->uc_mcontext->__ss.__rip;
        int len = 2; /* minimum 0F 1F /r is 2 bytes */
        if ((insn[2] & 0xC0) == 0xC0) {
            /* ModRM: reg field = 0 (NOP), len = 2 or 3 */
            len = (insn[2] & 0x38) == 0 ? 2 : 3;
        } else {
            /* SIB + displacement possible */
            len = 3;
            if ((insn[2] & 0x07) == 0x04) len++; /* SIB */
            if ((insn[2] & 0xC7) == 0x05 || (insn[2] & 0xC7) == 0x0D)
                len += 4; /* disp32 */
            else if ((insn[2] & 0xC7) == 0x04)
                len += 1; /* disp8 */
        }
        uc->uc_mcontext->__ss.__rip += len;
        return EXCEPTION_CONTINUE_EXECUTION;
    }
```html

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

---

## Bug 2: Rosetta Mis-classifies Privileged Instructions (`mov cr3`)

### The Problem

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an **anti-VM probe**. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a **General Protection Fault (`#GP`)**, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Patch location:** Same file, `signal_x86_64.c` — the `TRAP_x86_PRIVINFLT` case.

```c
/* In segv_handler, for the privileged instruction path: */
if (is_privileged_instr((unsigned char *)uc->uc_mcontext->__ss.__rip)) {
    /*
    - Rosetta 2 delivers invalid-opcode faults for privileged
    - instructions (e.g. mov cr3) that should raise #GP.
    - Translate to EXCEPTION_PRIV_INSTRUCTION to match Linux
    - behavior so ACE's SEH handler continues correctly.
     */
    return EXCEPTION_PRIV_INSTRUCTION;
}
```text

**Result:** ACE's anti-VM check passes completely. The driver loads and the game proceeds to the login screen.

---

## Complete Patch Set Context

These two fixes are part of the **stage-1** patch set. The full working solution includes:

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/*` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |

See [13-working-solution.md](13-working-solution.md) for the complete deployment story.

---

## Verification

### Confirming the Fixes Are Applied

After building and swapping into CrossOver, verify the patched `ntdll.so`:

```bash

# Check that ntdll.so carries the rpath fix (required for D3DMetal)

otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Verify the bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

### Testing the Protector Path

1. Launch Endfield via `CrossOver_Endfield_Patch.app` (not stock CrossOver)
2. The game should pass the VMProtect/TenProtect armor without the `0x6CD268` fault loop
3. ACE should load without "driver error 13"
4. The game should reach the login screen

### Debug Logging

If the fault persists, capture a trace:

```bash

# Full log with exception and unwind tracing

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+virtual,+process,+module" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```text

Look for:
- **Absence of** `unwind_exception_handler detected collided unwind`
- **Absence of** `virtual_setup_exception stack overflow`
- Presence of `ACE-BASE.sys` registration in the log

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `CrossOver_Endfield_Patch is damaged` | Broken code signature after manual edits | Re-run `./scripts/swap-into-crossover.sh` or manually re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| `driver error 13` returns | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify swap paths; ensure you launched the *patched* app, not stock CrossOver |
| White screen after game update | Renderer reset to Vulkan/DX12 | Use "Launch with DirectX 11" from Gryphlink launcher dropdown |
| `unityplayer.dll` error 1114 | DLL-init failure from wrong working directory | Launch via Gryphlink launcher, not direct `Endfield.exe` |

---

## Related Documentation

- **[installation.md](installation.md)** — Full build and deployment instructions
- **[13-working-solution.md](13-working-solution.md)** — The complete working solution with both Rosetta fixes applied
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** — Detailed investigation of the `0x6CD268` fault and prior-art analysis (WineHQ Bug 45083)
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** — The stage-2 dw-proton anti-cheat patches
- **[technical.md](technical.md)** — High-level technical architecture overview
- **[troubleshooting.md](troubleshooting.md)** — Common failures and their fixes

---

## Upstreaming

Both fixes are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect-protected title. They are worth reporting to **CodeWeavers** with WineHQ Bug 45083 as reference:

1. **Bug 45083** — VMProtect 64-bit app faults on macOS Wine (identical exception family)
2. **PR to CodeWeavers** — Add `0F 1F` case to `handle_cet_nop` in `signal_x86_64.c`
3. **PR to CodeWeavers** — Add `is_privileged_instr()` check in `TRAP_x86_PRIVINFLT` handler

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
