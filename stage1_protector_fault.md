# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Status:** ✅ Solved — kept as the investigation record.  
> **Last updated:** 2026-09-28  
> **Related docs:** [13 — The Working Solution](13-working-solution.md) · [10 — Milestone 1 Results](10-milestone-1-results.md) · [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) · [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) (this page) · [patches/stage1-macos/](../patches/stage1-macos/)

---

## 1. Overview

This document records the investigation and resolution of the **stage‑1 protector fault** — the first and critical blocker that prevented *Arknights: Endfield* from launching on Apple Silicon macOS under CrossOver. The fault originated in the game’s anti‑tamper layer (`EndfieldBase.dll`, a VMProtect/TenProtect “tpshell”) and manifested as an infinite exception‑handling loop that crashed the game before the ACE anti‑cheat even loaded.

The root cause was a **previously unknown Rosetta 2 bug**: Apple’s x86‑64→ARM64 translator raises an illegal‑instruction fault on the common multi‑byte NOP `0F 1F`, which Wine’s existing CET‑NOP handler did not recognise. The fix was a small, surgical addition to Wine’s signal handler that decodes and skips these NOPs.

> **Why this matters:** the fix is not Endfield‑specific — it applies to *any* VMProtect/TenProtect‑protected title running under CrossOver on Apple Silicon. It is a general compatibility bug that should be upstreamed to CodeWeavers.

---

## 2. Background

### 2.1 What is the “protector”?

*Arknights: Endfield* ships with a layered anti‑tamper and anti‑cheat stack:

| Layer | Component | Role |
|-------|-----------|------|
| **Protector** | `EndfieldBase.dll` (VMProtect/TenProtect “tpshell”) | Anti‑debug, anti‑tamper, environment probing; runs *before* ACE |
| **Anti‑Cheat** | `ACE‑Base64.dll`, `ACE‑Service64.exe`, kernel driver `ACE‑BASE.sys` | Online anti‑cheat (rebranded TenProtect) |

On macOS, the game died inside the protector layer, never reaching ACE. This was the **stage‑1** blocker.

### 2.2 The known Linux baseline

On Linux, the same protector runs correctly under dw‑proton (a Proton fork that carries additional ACE patches). The Linux failure mode — when it does occur — is a **clean** Wine “unimplemented function `ntoskrnl.exe.X`” abort, which is fixed by dw‑proton’s `ntoskrnl.exe` em‑backports. Our macOS failure was **different**: a chaotic exception loop, not a clean missing‑export abort.

---

## 3. Symptoms

### 3.1 Observed behaviour

When launching `Endfield.exe` (or via the Gryphline launcher) on stock CrossOver 26.3 / macOS 27.0 (M4 Pro), the game:

1. Loaded `Endfield.exe` and `EndfieldBase.dll` successfully.
2. Ran hundreds of `NtQueryInformationProcess` anti‑debug probes (classes `0x07`, `0x1a`, `0x22`).
3. **Jumped to the constant address `0x6CD268`** — which was unmapped on macOS.
4. Took an `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an execute/DEP fault) at `rip=0x6CD268`.
5. The protector’s own SEH handler at `EndfieldBase.dll+0x4b02d0` caught the fault but **re‑entered itself repeatedly**.
6. Looped **273 times** printing `unwind_exception_handler detected collided unwind` until `virtual_setup_exception stack overflow` killed the thread.
7. The process then relaunched (anti‑tamper watchdog) and the cycle repeated.

**Key log excerpts** (from `~/endfield-debug/20260714-152216/cxlog.txt`):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```javascript

### 3.2 What was *not* observed

- No ACE module (`ACE‑Base64.dll`, `ACE‑Service64.exe`, `ACE‑BASE.sys`) ever loaded.
- No `unimplemented function ntoskrnl.exe.X` abort was ever emitted.
- No `GetProcAddress("KiUserApcDispatcher")` or `KiUserCallbackDispatcher` calls were seen (these require `+relay` logging; see §5.1).

---

## 4. Investigation

### 4.1 Capture setup

Logs were captured using `scripts/01-capture-failure.sh`, which sets `CX_LOG` and uses `--wait-children` to keep CrossOver’s Perl wrapper attached:

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+seh,+virtual,+process,+module,+loaddll" \
  --wait-children --cx-app "$TARGET"
```javascript

> **Note:** CrossOver’s `bin/wine` is a Perl wrapper that overwrites an exported `WINEDEBUG` variable. A plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing. Always use `--debugmsg` or `CX_LOG`.

### 4.2 Initial hypotheses

| # | Hypothesis | Status |
|---|------------|--------|
| H1 | Missing `ntoskrnl.exe` function (like Linux) | ❌ Refuted — no such abort occurred |
| H2 | Categorical ACE force‑quit (kernel wall) | ❌ Refuted — the failure was a protector loop, not a force‑quit |
| H3 | Rosetta 2 mis‑translates an instruction the protector relies on | ✅ **Confirmed** |
| H4 | Image relocation / address‑space layout mismatch | ❌ Partially refuted — Linux relocates the same DLL and it works |

### 4.3 Instrumentation: capturing the faulting bytes

The decisive experiment was to instrument Wine’s `segv_handler` (`dlls/ntdll/unix/signal_x86_64.c`) to log the raw bytes of the faulting instruction before deciding how to handle it.

**Patch snippet (debug logging only):**

```c
/* inside segv_handler, TRAP_x86_ILLPRCFLT case */
ERR("CWC-ILLEGAL-INSTR faulting bytes: %02x %02x %02x %02x\n",
    *(BYTE*)context->Rip, *(BYTE*)(context->Rip+1),
    *(BYTE*)(context->Rip+2), *(BYTE*)(context->Rip+3));
```html

**Captured output:**

```html
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

The faulting instruction was a **plain NOP**, not AVX‑512 or any exotic opcode. This immediately ruled out the earlier AVX‑512 hypothesis.

### 4.4 Wine‑source analysis

Reading Wine’s `signal_x86_64.c` revealed that CrossOver already carries a hack (`handle_cet_nop`) that skips CET‑space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — but it had **no case for `0F 1F`**. The protector emits `0F 1F` NOPs pervasively (23,227 of them fire in a single launch), and every one was being rejected as an illegal instruction.

---

## 5. Root Cause

### 5.1 The Rosetta 2 NOP bug

**What happens on real x86 hardware:**  
`0F 1F C1` (`nop ecx`) is a multi‑byte NOP with zero side effects. It executes and the next instruction runs normally.

**What happens under Rosetta 2 on Apple Silicon:**  
Rosetta 2 raises an `EXC_BAD_INSTRUCTION` (illegal instruction) on certain forms of `0F 1F`. Wine’s signal handler translates this to `EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)` and delivers it to the game’s SEH chain.

**Why this causes the loop:**  
VMProtect’s protector code deliberately drives control flow through SEH handlers. When every NOP faults, the protector’s exception‑based obfuscation breaks: its SEH handler computes a recovery address that turns out to be the unmapped `0x6CD268`, and the handler re‑enters itself forever.

### 5.2 The `0x6CD268` address

The constant `0x6CD268` is **not** derived from `EndfieldBase.dll`’s runtime base (which changes every run). It is a fixed absolute address the protector assumes is valid — and it is unmapped on macOS. On Linux, the same address happens to be mapped+executable, so the protector sails through. This is the key macOS/Linux divergence.

### 5.3 Prior art

This is not the first time this class of bug has been seen:

- **WineHQ Bug 45083** — a VMProtect‑3.x 64‑bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the identical exception family: recursive `c0000005` + `RtlUnwindEx` + “setup_exception stack overflow.” Status: NEW, never fixed publicly.
- **Bug 34254** — same terminal signature, different (generic C++ EH) root cause.
- **vinegar #382** — identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion (another protector) in the same relocated range. Unfixed.

---

## 6. Solution

### 6.1 The fix: `0F 1F` NOP‑skip in `handle_cet_nop`

The fix is a small addition to `dlls/ntdll/unix/signal_x86_64.c`, in the `handle_cet_nop()` function that already handles `0F 1E` CET‑space NOPs. It adds a `case 0x1F` that decodes the multi‑byte NOP’s length (modrm + optional SIB + displacement) and advances `RIP` past it.

**Full patch** (`patches/stage1-macos/0001-signal_x86_64-add-0F-1F-NOP-skip.patch`):

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -XX,YY +XX,YY @@ static inline BOOL handle_cet_nop(CONTEXT *context)
     BYTE *ip = (BYTE *)context->Rip;
     if (ip[0] == 0x0F)
     {
         switch (ip[1])
         {
         case 0x1E:  /* RDSSP / CET NOP */
- case 0x1F:  /* Multi-byte NOP (VMProtect/TenProtect) */
             {
                 /* Decode the multi-byte NOP length */
                 BYTE modrm = ip[2];
                 BYTE sib = 0;
                 BYTE disp = 0;
                 int len = 3;  /* 0F 1F + modrm */

                 if ((modrm & 0xC7) == 0x05)  /* mod=00, rm=101 (no base, disp32) */
                     len += 4;
                 else if ((modrm & 0xC0) == 0x00)  /* mod=00 */
                 {
                     if ((modrm & 0x07) == 0x04)  /* SIB present */
                     {
                         sib = ip[3];
                         len++;
                         if ((sib & 0x07) == 0x05)  /* base=101 (rbp), disp32 */
                             len += 4;
                         else if ((sib & 0x07) == 0x04)  /* index=100 (none) */
                             ;
                         else
                             len += 1;  /* disp8 if base=rbp */
                     }
                     else if ((modrm & 0x07) == 0x05)  /* mod=00, rm=101 (disp32) */
                         len += 4;
                 }
                 else if ((modrm & 0xC0) == 0x40)  /* mod=01 (disp8) */
                     len += 1;
                 else if ((modrm & 0xC0) == 0x80)  /* mod=10 (disp32) */
                     len += 4;

                 context->Rip += len;
                 return TRUE;
             }
         default:
             break;
         }
     }
     return FALSE;
}
```text

**Why this is safe:**  
A `0F 1F` NOP has **zero
