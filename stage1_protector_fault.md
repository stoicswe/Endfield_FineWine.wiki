# Stage 1 Protector Fault — `EndfieldBase.dll` (VMProtect/TenProtect)

> **Section:** Project History · **Status:** ✅ SOLVED · **Severity:** Critical (launch blocker) · **Fixed in:** `patches/stage1-macos/` → `dlls/ntdll/unix/signal_x86_64.c`

This page documents the **Stage 1 protector fault** — the macOS-specific failure in `EndfieldBase.dll` (Tencent's VMProtect/TenProtect "tpshell" runtime) that prevented Arknights: Endfield from launching under CrossOver on Apple Silicon. It was the first major blocker in the project and had to be cleared before the ACE anti-cheat patches (Stage 2) could even be tested.

---

## 1. Summary

| Item | Detail |
|------|--------|
| **Component** | `EndfieldBase.dll` — VMProtect/TenProtect protector ("tpshell") |
| **Failure** | Repeated `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant address `0x6CD268` → collided unwind → stack overflow |
| **Root cause** | Rosetta 2 raises an illegal-instruction fault on a valid multi-byte `0F 1F` NOP; Wine's `handle_cet_nop` had no `0F 1F` case |
| **Fix** | Decode the NOP length and advance `RIP` past it in `segv_handler` |
| **Status** | ✅ Solved (2026-07-14) — protector runs, ACE fully loads |

This was a **general CrossOver-on-Apple-Silicon bug**, not an Endfield-specific quirk. It affects any VMProtect/TenProtect-protected title running under Rosetta 2 (see [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) for prior art).

---

## 2. The Fault — What Happened

When launching `Endfield.exe` directly (or via the Gryphline launcher), the process died before ACE ever loaded:

1. `Endfield.exe` and `EndfieldBase.dll` load successfully (both `native`).
2. `EndfieldBase.dll` runs heavy anti-debug / environment probing via `NtQueryInformationProcess` (handle `-1`):
  - `ProcessDebugPort` (`0x07`) — 21 hits
  - `ProcessWow64Information` (`0x1a`) — 71 hits
  - `ProcessExecuteFlags` (`0x22`) — 137 hits
3. Execution **jumps to an unmapped address `0x6CD268`** and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute/DEP fault**, not a data read).
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**:
  - `unwind_exception_handler detected collided unwind`
  - The handler re-invokes itself → re-jumps to `0x6CD268` → re-faults
  - Each re-fault nests a fresh exception frame
5. After **~273 iterations**, `virtual_setup_exception` reports **stack overflow** → the thread dies.
6. The process **relaunches** (a fresh `Endfield.exe` PID appears) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced because it is a handled-exception loop, not an unhandled crash.

### Representative log excerpt

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

---

## 3. Root Cause

### The instruction

Instrumentation of the illegal-instruction handler captured the faulting bytes:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain, valid x86 NOP.** VMProtect emits `0F 1F` NOPs *pervasively* — 23,227 of them fire during a single Endfield launch — and Rosetta rejects each one.

### Why Wine didn't catch it

Wine's `segv_handler` (`TRAP_x86_PRIVINFLT` case in `dlls/ntdll/unix/signal_x86_64.c`) already contains a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so the NOP fell through to `EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)`.

The protector's SEH handler processed that fault, and during its unwind computed a recovery target of `0x6CD268` — which is unmapped under Wine's address-space layout — producing the collided-unwind loop described above.

> **Important:** Wine itself was not buggy here. The collided-unwind handling and stack-overflow logic are byte-identical on macOS and Linux and are Windows-faithful. The loop was a *symptom* of the NOP fault, not the disease.

---

## 4. The Fix

The fix lives in `dlls/ntdll/unix/signal_x86_64.c` inside `handle_cet_nop` (called from `segv_handler`). A `case 0x1F` branch was added that decodes the multi-byte NOP's length and advances `RIP` past it.

### Conceptual patch

```c
/* Inside handle_cet_nop / segv_handler, after the existing 0F 1E (RDSSP) case: */
case 0x1F: {
    /* 0F 1F is a multi-byte NOP. Decode its length:
    - ModRM byte, optional SIB, optional displacement.
    - A 0F 1F /0 NOP has zero side effects, so skipping it is semantically exact.
     */
    rip += decode_nop_length(faulting_rip);
    return EXCEPTION_CONTINUE_EXECUTION;
}
```text

### Why this is safe

- A `0F 1F /0` NOP has **zero side effects** — it does nothing but consume instruction bytes.
- Advancing `RIP` past it is **semantically exact** on real hardware and under Rosetta once the fault is suppressed.
- The fix is narrowly scoped to the illegal-instruction path; it does not alter any other exception handling.

### Result

| Metric | Before | After |
|--------|--------|-------|
| `c000001d` (illegal instruction) | 23,227+ | 0 |
| Fault at `0x6CD268` | Yes | 0 |
| Stack overflow | Yes | 0 |
| Protector runs | No | ✅ Yes |
| ACE loads | No | ✅ Yes (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) |

This achieved **exact parity with working Linux/dw-proton** — the game then proceeded to the Stage 2 `ntoskrnl.exe` backports.

---

## 5. Prior Art

This fault belongs to a known class of VMProtect-on-Wine-on-macOS issues:

| Source | Detail | Status |
|--------|--------|--------|
| **WineHQ Bug 45083** | VMProtect-3.x 64-bit app (MetaTrader 5) runs on Linux Wine but faults on macOS Wine with identical `c0000005` + `RtlUnwindEx` + stack overflow signature. Status: NEW, unfixed. | ✅ Direct analog |
| **Bug 34254** | Same terminal signature, different (generic C++ EH) root cause. | Related |
| **vinegar #382** | Identical `virtual_setup_exception stack overflow … 0x6ffff…` kill for Roblox/Hyperion (another protector) in the same relocated range. | Unfixed |
| **dawn issue #12** | "macOS is detected as Virtual Machine" — VMProtect detects Wine-on-macOS as a VM where Linux doesn't. | Adjacent |

No public report shows the exact `0x6CD268` signature from `EndfieldBase.dll+0x4b02d0`, but the mechanism is corroborated on all sides.

---

## 6. Superseded Hypothesis (for the record)

An earlier working theory suspected **AVX-512 / `emulate_xgetbv`** over-advertising on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. This was **disproven** — the captured faulting bytes were `0f 1f c1` (a NOP), not AVX-512. The AVX-512 section is retained only as an investigation record.

---

## 7. Related Documentation

| Doc | Relevance |
|-----|-----------|
| [13-working-solution.md](13-working-solution.md) | The complete working solution: both Rosetta fixes, full patch set, deployment, and lessons learned. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver — the observation this fix was gated on. |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs. macOS log comparison showing why dw-proton alone was insufficient on macOS. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Original investigation record (this page supersedes it as the canonical summary). |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage 2 ACE patches (ntoskrnl backports, int3 dispatcher spoof, QPC timing) applied after Stage 1. |
| [patches/stage1-macos/](https://github.com/stoicswe/Endfield_FineWine/tree/main/patches/stage1-macos/) | The actual patch files for the `0F 1F` NOP-skip and privileged-instruction fixes. |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine/OS spoofing levers. |

---

## 8. Verification & Troubleshooting

### How to verify the fix is applied

1. Confirm the patched `ntdll.so` is in place:
   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash
2. Confirm the rpath is present (required for `cxcompatdb` / D3DMetal):
   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash
   You should see `@loader_path/../../../lib64`.
3. Launch the game and check the log for the absence of `c000001d` / `collided unwind` / `stack overflow`:
   ```bash
   DEBUG=light ./scripts/launch-endfield.sh
```bash

### If the protector still faults

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| `c000001d` still appears in logs | Patched `ntdll.so` not loaded / wrong CrossOver copy | Re-run `./scripts/swap-into-crossover.sh` and verify you launch `CrossOver_Endfield_Patch.app`, not stock `CrossOver.app`. |
| `stack overflow` persists | `0F 1F` case missing from the build | Rebuild Wine with `patches/stage1-macos/` applied (`git apply` + `./scripts/build-wine.sh build`). |
| Game launches but ACE shows "driver error 13" | Stage 1 cleared, but Stage 2 (`mov cr3` privileged-instruction fix) missing | Apply the second Rosetta fix in the same `signal_x86_64.c` patch (deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3`). |
| Bundle flagged as "damaged" / exit 137 | Code-signing seal broken after module swap | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |

### Capturing logs for debugging

CrossOver's `bin/wine` is a Perl wrapper that overwrites exported `WINEDEBUG`. Use the wrapper's own channels instead:

```bash

# Full log (recommended)

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+seh,+unwind,+process,+module" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

# Lightweight: only your requested channels on stderr

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine
