# Rosetta Signal Fixes

The two Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c` — the **`0F 1F` NOP-skip** and the **privileged-instruction (`mov cr3`) mis-classification**. These are the macOS-specific discoveries that unblock Arknights: Endfield's VMProtect/TenProtect protector and ACE anti-cheat on Apple Silicon. Both are general CrossOver-on-Apple-Silicon bugs affecting any protected title, not just Endfield.

> **Status:** ✅ Implemented and verified. The game reaches the login screen with both fixes in place.
>
> **Location:** `patches/stage1-macos/`, applied to `dlls/ntdll/unix/signal_x86_64.c`.
>
> **Upstreaming:** These are worth reporting to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference) — see [Upstreaming](#upstreaming-to codeweavers) at the end of this page.

---

## The Problem: Rosetta 2's CPU-Fault Delivery

CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64. Rosetta 2 translates x86_64 → arm64, but it does not deliver CPU faults the way real x86 hardware does. When an x86 instruction would raise a CPU exception (illegal instruction, privileged instruction, page fault), Rosetta synthesizes the fault and presents it to Wine's signal handler. Two of those synthesis paths were wrong, and both broke protected game code.

Wine's `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` already had a CrossOver-specific hack for one class of Rosetta faults: `handle_cet_nop`, which skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. **It was missing two more cases**, and those two missing cases were exactly what Endfield's protector and anti-cheat needed.

---

## Fix 1: The `0F 1F` NOP-Skip

### What went wrong

VMProtect (the anti-tamper layer inside `EndfieldBase.dll`, Tencent's TenProtect "tpshell") emits multi-byte `0F 1F` NOPs pervasively — **23,227 of them fire in a single launch**. A `0F 1F /0` NOP (`nop ecx`, bytes `0F 1F C1`) has zero side effects and is semantically a no-op.

**Rosetta 2 raises an illegal-instruction fault (`EXCEPTION_ILLEGAL_INSTRUCTION`, `c000001d`) on a plain NOP.** This is a Rosetta 2 translation gap: `0F 1F` is a valid, harmless x86 instruction, but Rosetta's decoder rejects it.

Wine's `segv_handler` already had `handle_cet_nop` for the related `0F 1E` case, but it had **no case for `0F 1F`**. So every VMProtect NOP fell through to `c000001d`, and the protector's SEH handler — which processes illegal instructions as part of its obfuscated control flow — computed a bad recovery target and jumped to unmapped memory (`0x6CD268`), triggering the collided-unwind → stack-overflow loop that was the stage-1 blocker.

### The fix

Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

```c
/* Inside handle_cet_nop() in dlls/ntdll/unix/signal_x86_64.c */
case 0x1F:  /* multi-byte NOP (group 0F 1F /0) — Rosetta 2 wrongly faults on these */
{
    /* Decode the full NOP length: modrm (+ optional SIB + disp) */
    BYTE modrm = ctx->context.rip[1];  /* byte after 0F 1F */
    unsigned len = 2;                   /* 0F 1F + modrm */
    if ((modrm & 0xC7) == 0x05) {       /* mod=00, rm=101 → SIB + disp32, no base */
        len += 4;                       /* disp32 */
        if (ctx->context.rip[2] == 0x24) /* SIB with scale/index, no base */
            len += 1;                   /* SIB byte already counted? adjust per real encoding */
    } else if ((modrm & 0xC0) == 0x00) { /* mod=00 */
        if ((modrm & 0x07) == 0x04)      /* rm=100 → SIB follows */
            len += 1;                   /* SIB */
        if ((modrm & 0x07) == 0x05)      /* rm=101 → disp32 */
            len += 4;
    } else if ((modrm & 0xC0) == 0x40) { /* mod=01 → disp8 */
        len += 1;
    } else if ((modrm & 0xC0) == 0x80) { /* mod=10 → disp32 */
        len += 4;
    }
    ctx->context.rip += len;
    return TRUE;  /* handled — skip the NOP */
}
```html

> **Note:** The actual patch in `patches/stage1-macos/` is more carefully written against the real `handle_cet_nop` signature and the Wine context struct. The snippet above illustrates the decoding logic; read the applied patch for the exact production code.

### Result

- `c000001d` (illegal instruction) → **0**
- `0x6CD268` execute-fault → **0**
- Collided-unwind loop → **0**
- Stack overflow → **0**

**The protector runs, and ACE fully loads** — `ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`). This is exact parity with working Linux/dw-proton.

### How it was found

Built a custom x86_64 CrossOver-26.2 Wine, reproduced the fault, and instrumented the illegal-instruction handler to log the faulting bytes. The captured instruction was:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

The earlier AVX-512 hypothesis was wrong — the actual instruction was a NOP, not AVX-512.

---

## Fix 2: The Privileged-Instruction (`mov cr3`) Mis-Classification

### What went wrong

ACE's kernel driver reads `mov rbx, cr3` (CR3, control register 3, ring-0 only) as an **anti-VM probe**. On Linux x86_64, this instruction raises a `#GP` (general protection fault), which Wine reports as `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler expects exactly that exception and proceeds.

**Under Rosetta 2, the same instruction arrives as an *invalid-opcode* fault**, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` instead. ACE's SEH did not expect that exception class, and failed with **driver-error-13** — the failure CodeWeavers observed on stock CrossOver.

### The fix

On the Rosetta path, call Wine's existing `is_privileged_instr()` helper and deliver `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior exactly. The fix lives in the `TRAP_x86_PRIVINFLT` case of `segv_handler`:

```c
/* Inside segv_handler() in dlls/ntdll/unix/signal_x86_64.c */
case TRAP_x86_PRIVINFLT:
    /*
    - Rosetta 2 mis-classifies privileged instructions (e.g. mov cr3) as
    - invalid-opcode faults rather than #GP. ACE's driver probes for CR3
    - access and expects EXCEPTION_PRIV_INSTRUCTION; deliver that class on
    - the Rosetta path to match Linux x86_64 behavior.
     */
    if (is_privileged_instr(ctx->context.rip)) {
        exception_code = EXCEPTION_PRIV_INSTRUCTION;
        /* fall through to the normal privilege-instruction dispatch */
    }
    /* ... existing handling ... */
```html

> `is_privileged_instr()` is Wine's existing helper that checks whether the faulting bytes correspond to a known privileged instruction (control register moves, `wrmsr`, `invlpg`, etc.). It already existed for the Linux path; this fix reuses it on the Rosetta path.

### Result

ACE's driver check passes. The `\Device\ACE-BASE` device registers, and ACE initialization completes — matching the working Linux/dw-proton path.

---

## The Complete Patch

Both fixes live in a single patch applied to `dlls/ntdll/unix/signal_x86_64.c`. The patch also contains an optional debug `ERR` line (`CWC-ILLEGAL-INSTR`) that fires 0× in production — harmless, but remove it for a production build.

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([`patches/stage1-macos/`](../patches/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |

The patched module is deployed as `lib/wine/x86_64-unix/ntdll.so` inside the swapped CrossOver bundle — see [13-working-solution.md](13-working-solution.md) for the full deploy.

---

## Why These Fixes Matter Generally

Both are **general CrossOver-on-Apple-Silicon bugs**, not Endfield-specific quirks:

- **The `0F 1F` NOP-skip** affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. VMProtect emits `0F 1F` NOPs pervasively in its obfuscated `.tvm0` VM sections, and Rosetta 2 rejects them all. This is the same bug class as [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) (a VMProtect-3.x 64-bit app that runs fine on Linux Wine but faults on macOS Wine with the identical recursive-`c0000005` + `RtlUnwindEx` + "setup_exception stack overflow" signature — **still NEW, still unfixed**).
- **The privileged-instruction fix** affects any anti-cheat or anti-VM driver that probes control registers (CR3, CR0, CR4) and expects `EXCEPTION_PRIV_INSTRUCTION`. ACE/TenProtect is the most common example, but the pattern is widespread.

These fixes belong upstream in CrossOver's `handle_cet_nop` alongside the existing `0F 1E` case — they fix a whole class of protected games on Apple Silicon, not just Endfield.

---

## Relationship to the dw-proton Patches

These two Rosetta fixes are **stage 1** of a two-stage model. They sit alongside, but are distinct from, the dw-proton patches ([`patches/stage2-dwproton/`](../patches/stage2-dwproton/)):

| Stage | Patches | What they fix | Source |
|---|---|---|---|
| **Stage 1** — Rosetta signal fixes | `0F 1F` NOP-skip, `mov cr3` → `PRIV_INSTRUCTION` | Rosetta 2's CPU-fault delivery gaps; the VMProtect protector + ACE driver probe | **Our fixes** (`stage1-macos/`) |
| **Stage 2** — dw-proton ACE patches | int3 `KiUser*Dispatcher` spoof, 17 `ntoskrnl.exe` em-backports, `NtDelayExecution` QPC | ACE's kernel-API surface and timing | dw-proton / Dawn Winery (`stage2-dwproton/`) |

On Linux, dw-proton alone is sufficient (no Rosetta layer exists). On macOS, **stage 1 must clear first** — the game never reaches the ACE stage that stage 2 patches until the protector's NOPs are skipped and the CR3 probe delivers the right exception class.

The one residual after both stages: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton's maintainer noted this "isn't really related" to the blocker; it's not in the em-backports). The game reaches login regardless. A trivial stub for `PsGetProcessExitStatus` is a clean follow-up.

---

## Testing and Validation

Both fixes were verified end-to-end on the reference hardware:

| Platform | Result |
|---|---|
| Apple **M4 Pro** (24 GB), macOS **27.0**, CrossOver 26.2.0 | ✅ Login screen + gameplay |
| Apple **M3**, macOS **26.5**, CrossOver 26.2.0 | ✅ Login screen |
| Apple **M4** (16 GB), macOS **27.0**, CrossOver 26.2.0 | ✅ Playable (memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)) |

The verification path:
1. Built a custom x86_64 CrossOver-26.2 Wine (`scripts/build-wine.sh`).
2. Applied the stage-1 patch to `signal_x86_64.c`, rebuilt `ntdll.so`.
3. Swapped `ntdll.so` into a copy of CrossOver (`scripts/swap-into-crossover.sh`).
4. Launched Endfield via the Gryphline launcher with **Launch with DirectX 11**.
5. Confirmed: `c000001d` = 0, `0x6CD268` = 0, `\Device\ACE-BASE` registered, login screen renders.

---

## Upstreaming to CodeWeavers

These two fixes are general CrossOver-on-Apple-Silicon bugs and are worth upstreaming. When reporting to CodeWeavers:

- **Reference:** [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) (the prior art — a VMProtect-3.x 64-bit app with the identical recursive-`c0000005` + `RtlUnwindEx` + "setup_exception stack overflow" signature on macOS, still NEW and unfixed).
- **Location in Wine:** `dlls/ntdll/unix/signal_x86_64.c`, `segv_handler`, the `TRAP_x86_PRIVINFLT` case and `handle_cet_nop`.
- **The existing `0F 1E` case** in `handle_cet_nop` is CrossOver's own prior fix for the same class of Rosetta NOP fault — our `0F 1F` case belongs alongside it.
- **The `is_privileged_instr()` reuse** is a clean, minimal change to the existing privileged-instruction dispatch.

See [Contributing / upstreaming](../CONTRIBUTING.md) for the project's upstreaming process.

---

## Related Documentation

| Doc | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) |
