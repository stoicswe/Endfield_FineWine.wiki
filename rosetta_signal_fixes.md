# Rosetta Signal Fixes — How It Works

> **Status:** ✅ Solved (2026-07-14). These two novel Rosetta 2 CPU fault fixes are the critical path that lets Arknights: Endfield pass the VMProtect/TenProtect ("tpshell") protector and ACE anti-cheat on Apple Silicon macOS under CrossOver Wine.

---

## Overview

Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The two Rosetta 2 signal handling fixes resolve problems that exist **only on Apple Silicon** — Rosetta 2 translates x86_64 → ARM64 at runtime and mis-classifies certain CPU faults that standard x86 hardware handles correctly. Without these fixes, the protector's exception-handling loop recurses into a stack overflow before ACE even loads.

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler), in the `segv_handler` function (`TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop` / `emulate_xgetbv` hacks.

---

## The Two Novel Discoveries

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

#### The Problem

VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

#### The Exception Sequence

Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM). The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow. So `0x6CD268` is the protector's mis-computed recovery from an illegal instruction; the illegal instruction is the root cause.

The instruction captured via instrumentation:
```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

#### The Fix

When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

This extends CrossOver's existing `handle_cet_nop` hack, which already skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — but had no case for `0F 1F`.

#### Result

- `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0
- VMProtect executes smoothly without crashing
- The protector runs, and ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)

> **General applicability:** this is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

#### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

#### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

#### Result

- ACE's anti-VM check passes completely
- No more "driver error 13"

---

## Technical Deep Dive

### Why Rosetta 2 Is Different

Apple's Rosetta 2 translates x86_64 → ARM64 at runtime. This translation layer has specific bugs in how it handles CPU exceptions for x86 instructions:

| Instruction | Real x86 behavior | Rosetta 2 behavior | Wine reports |
|---|---|---|---|
| `0F 1F C1` (NOP ecx) | Valid no-op, no fault | Illegal-instruction fault | `c000001d` |
| `mov rbx, cr3` | `#GP` → `EXCEPTION_PRIV_INSTRUCTION` | Invalid-opcode fault | `c000001d` |

Both faults are delivered by Rosetta 2 rather than the native x86 fault mechanism, causing Wine's signal handler to receive incorrect exception codes.

### Where the Code Lives

```text
dlls/ntdll/unix/signal_x86_64.c
├── segv_handler()          ← TRAP_x86_PRIVINFLT case
│   ├── handle_cet_nop()     ← existing CET NOP skip (0F 1E)
│   └── NEW: 0F 1F case     ← added by FineWine patch
│   └── NEW: is_privileged_instr() check ← added by FineWine patch
└── emulate_xgetbv()         ← existing AVX-512 hack
```text

### The Patch Set

The complete patch set applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

Patches: [patches/stage1-macos/](../patches/stage1-macos/) (our Rosetta fixes) + [patches/stage2-dwproton/](../patches/stage2-dwproton/) (dw-proton set).

---

## Prior Art & Context

### WineHQ Bug 45083

A near-exact, documented-but-UNFIXED analog:
- **MetaTrader 5** (VMProtect-3.x 64-bit app) runs fine on Linux Wine but faults on macOS Wine with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow."
- STATUS: **NEW**, empty "Fixed by" field
- Analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**.

### Related Wine Bug 34254

Same terminal signature, different (generic C++ EH) root cause.

### Vinegar #382

Identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion (another protector) in the same relocated range. Unfixed.

---

## How the Fix Was Found

### Investigation Process

1. **Built a custom x86_64 CrossOver-26.3 Wine** and reproduced the fault
2. **Instrumented the illegal-instruction handler** to log the faulting bytes
3. Found the root cause: Rosetta 2 raises an illegal-instruction fault on a plain NOP
4. Confirmed the instruction was `0F 1F C1` (NOP ecx), not AVX-512

### Key Finding: Image Relocation

`EndfieldBase.dll` has preferred base `0x180000000` and Wine relocates it every run. The fault target `0x6CD268` is **constant across all runs even though EndfieldBase.dll's runtime base changes** — so `0x6CD268` is a fixed absolute address the protector assumes is valid, and it's unmapped on Wine.

### Why This Matters Generally

The root cause is that `0x6CD268` is mapped+executable on Linux but unmapped on macOS. On Linux the `jmp` succeeds and control proceeds to ACE init; on macOS it re-faults forever. A Wine-side recursion cap would only turn the loop into one clean crash — **it would not make the game run.**

---

## Architecture Diagram

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## Verification & Testing

### Hardware Test Results

Tested on Apple M3 (8-core CPU, 24 GB unified memory, macOS 27.0, CrossOver 26.3):

- **No `c000001d`** (illegal instruction) exceptions
- **No `c0000005`** (execute violation) from the protector
- **No "collided unwind"** loops
- **Stack overflow = 0**
- Protector runs cleanly; ACE fully loads

### Reproducing the Failure (for debugging)

To reproduce the original failure on stock CrossOver:

```bash

# Capture the failure log

CX_LOG="$OUTDIR/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" --debugmsg "+loaddll,+seh,+virtual" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# Check for the key signatures

grep -c "collided unwind" cxlog.txt        # Should be 0 after fix
grep -c "stack overflow" cxlog.txt          # Should be 0 after fix
grep -c "EXCEPTION_ILLEGAL_INSTRUCTION" cxlog.txt  # Should be 0 after fix
grep -c "EXCEPTION_PRIV_INSTRUCTION" cxlog.txt      # Should be 0 after fix (no driver error 13)
```text

### Debugging Tips

1. **Use `+relay,+seh,+virtual`** to trace the exact exception sequence — relay is huge but filter via `RelayInclude` or accept a large log and grep
2. **Check `+loaddll`** to confirm no module-name collisions with the protector
3. **Verify the bundle seal** — a broken seal causes every binary to be killed with exit 137
4. **Confirm you launched the patched app**, not the stock CrossOver

---

## Connection to Other Components

### Relationship to the dw-proton Anti-Cheat Port

The Rosetta fixes are **stage 1** — they clear the protector barrier so the game reaches ACE initialization. Stage 2 (the dw-proton patches) then handles the ACE kernel-API surface.

| Stage | What it fixes | Status |
|---|---|---|
| **Stage 1** | Rosetta NOP faults + privileged instruction misclassification | ✅ Solved |
| **Stage 2** | `ntoskrnl.exe` backports, int3 dispatcher spoof, QPC timing | ✅ Solved (Oct 2026) |

### Relationship to Graphics

The Rosetta fixes are independent of graphics. They must be present for the game to even reach the login screen, before any D3DMetal/DXMT rendering occurs.

### Relationship to Mod Injection

The Rosetta fixes ensure the game process starts cleanly enough for mod injection (XXMI/EF
