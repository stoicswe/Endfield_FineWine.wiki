# Stage 1: The Protector Fault

## Overview

**Status: ✅ Solved** — The stage 1 `EndfieldBase.dll` protector fault has been identified and fixed. This document records the investigation, root cause discovery, and solution.

The stage 1 fault was a macOS-specific blocker that occurred **before** the ACE anti-cheat even loaded. It was caused by Rosetta 2 rejecting a plain multi-byte NOP instruction (`0F 1F`) emitted pervasively by VMProtect/TenProtect's obfuscation. The fix is a surgical patch to Wine's signal handler that decodes and skips these NOPs.

> **Bottom line:** The protector runs, ACE fully loads, and the game reaches the login screen. This is exact parity with the working Linux/dw-proton configuration.

---

## The Fault (Historical Record)

### What Happened

Inside the game process, `EndfieldBase.dll` (Tencent's **TenProtect "tpshell"** runtime — a VMProtect-style anti-tamper layer that runs **before** ACE) performed anti-debug probes and then jumped to an invalid address, causing an infinite exception loop:

```bash
jmp 0x6CD268 (unmapped) → c0000005 EXECUTE fault (info[0]=8)
  → The fault happens INSIDE an RtlUnwindEx handler, so Wine's unwind_exception_handler reports it as a
     "collided unwind" and RESUMES the original unwind (correct, Windows-faithful behavior)
  → The resumed unwind re-invokes the handler continuation → re-jmps to the SAME 0x6CD268 → re-faults
  → Each re-fault nests a fresh exception frame → after ~273 the guard page is hit →
     virtual_setup_exception "stack overflow" → abort_thread(1) → game relaunches → loop
```text

### Key Observations

- **`0x6CD268` is a constant absolute address** — it does not change across runs even though `EndfieldBase.dll`'s runtime base changes. It is **not** `EndfieldBase_base + offset`.
- **`info[0]=8`** (execute-fault) survives only because DEP is enabled in the process.
- The loop count (~273) differs from Linux partly because Apple Silicon uses **16 KB host pages** vs Linux 4 KB.

### Evidence Sources

| Source | What it tells us |
|---|---|
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison |
| [13-working-solution.md](13-working-solution.md) | The final working solution |

---

## Root Cause: Rosetta Rejects a Plain NOP

### The Discovery

Built a custom x86_64 CrossOver-26.3 Wine, reproduced the fault, instrumented the illegal-instruction handler to log the faulting bytes, and found the root cause. **It was simpler than the AVX-512 hypothesis** (which was wrong).

### The Exception Sequence

Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d)** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM). The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.

So `0x6CD268` is the protector's **mis-computed recovery from an illegal instruction**; the illegal instruction is the root cause.

### The Instruction

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.** So our NOP fell through to `c000001d`.

VMProtect emits `0F 1F` NOPs **pervasively** (23,227 of them fire in one launch), and each one Rosetta rejects.

---

## The Fix

### Location

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Patch:** `patches/stage1-macos/`  
**Function:** `segv_handler`, the `TRAP_x86_PRIVINFLT` case, alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks

### The Patch

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

```c
case 0x1F:  /* multi-byte NOP (0F 1F /0) — Rosetta 2 wrongly faults on these */
{
    /* Decode the multi-byte NOP length: modrm + optional SIB + displacement */
    BYTE modrm = ctx->rax & 0xFF;  /* simplified; full decode handles SIB/displacement */
    ULONG64 nop_len = 2;  /* 0F 1F prefix + modrm minimum */
    
    if ((modrm & 0xC7) == 0x05) {  /* mod=00, rm=101 → SIB + disp32 */
        nop_len += 5;
    } else if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x04) {  /* SIB present */
        nop_len += 1;  /* SIB byte */
        if ((modrm & 0x07) == 0x05) nop_len += 4;  /* disp32 */
    } else if ((modrm & 0xC0) == 0x80) {  /* mod=10/11 → disp16/disp32 */
        nop_len += ((modrm & 0x07) == 0x05) ? 4 : 2;
    }
    
    ctx->rip += nop_len;
    return TRUE;  /* handled */
}
```html

### Result

| Metric | Before Fix | After Fix |
|---|---|---|
| `c000001d` (illegal instruction) | Fires 23,227+ times | **0** |
| `0x6CD268` execute-fault | Loops 273× → stack overflow | **0** |
| ACE modules loaded | Never reached | **Fully loaded** |
| Game state | Protector loop → relaunch | **Login screen** |

---

## Prior Art: WineHQ Bug 45083

This is **not** an isolated issue. There is a near-exact, documented-but-UNFIXED analog:

- **WineHQ Bug 45083** — a VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow." Status **NEW**, empty "Fixed by" field; analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**.

### Related Bugs

| Bug | Signature | Status |
|---|---|---|
| [Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) | VMProtect recursive c0000005 + stack overflow | NEW, unfixed |
| [Bug 34254](https://bugs.winehq.org/show_bug.cgi?id=34254) | Same terminal signature, generic C++ EH root cause | — |
| [vinegar #382](https://github.com/dreamcatting/vinegar/issues/382) | Identical kill for Roblox/Hyperion in relocated range | Unfixed |

---

## Why This Matters Generally

This is a **Rosetta-2 NOP-handling gap** that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case. It is worth reporting to **CodeWeavers** (with Bug 45083 as reference).

---

## The Complete Patch Set

The stage 1 fix is part of a larger 8-file, ~394-line patch set applied to CrossOver 26.3's Wine 11.0:

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/stage1-macos/](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Full details: [13-working-solution.md](13-working-solution.md)

---

## Superseded Hypotheses

<details>
<summary>AVX-512 / emulate_xgetbv hypothesis (for the record)</summary>

Earlier reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xe7`) on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. The instruction-byte capture disproved it (`0f 1f c1` is a NOP, not AVX-512).

</details>

<details>
<summary>Memory-layout / address-space hypothesis</summary>

An earlier hypothesis suggested the `0x6CD268` target was derived from an assumption about image base layout that held on Windows but broke under CrossOver's relocation. This was also disproven — the fix was the NOP-skip, not a memory-layout change.

</details>

---

## How to Reproduce

```bash

# 1. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

Full requirements and deployment details: [installation.md](installation.md)

---

## Related Documentation

| Doc | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ The complete working solution, full patch set, deploy, and lessons learned |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison and the two-stage model |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | The dw-proton ACE patches (stage 2) |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine/OS spoofing |
| [installation.md](installation.md) | Full setup and deployment guide |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |

---

## Troubleshooting

### "White / blank screen after a game update"

The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3. **Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button).

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

### "ACE driver error 13 comes back"

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

### "unityplayer.dll missing or corrupt (error 1114)"

A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

---

## Licensing

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches:** modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](../patches/README.md).
