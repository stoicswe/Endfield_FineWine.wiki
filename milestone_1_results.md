# Milestone 1 Results: The Actual Failure Signature

> **Status: ✅ Milestone 1 complete.** This page records the first decisive observation the entire project was gated on — the *real* failure signature of **Arknights: Endfield** on stock CrossOver, captured on physical hardware on **2026-07-14**. It supersedes the "unknown failure signature" caveat that appears in the earlier research documents.
>
> **Section:** Project History · **Doc:** 10 · **Confidence:** high (directly observed)

This is a historical engineering record. The problem it describes was later solved; the final, working patch set is documented in [13 — The Working Solution](13-working-solution.md). Read this page for *how the investigation began*, not as a current setup guide.

---

## Why this milestone mattered

Before any code was written, the project needed to answer one question that all other planning depended on:

> **Is the blocker a fixable missing-function abort, or a categorical anti-cheat force-quit that no user-space patch can satisfy?**

The distinction is existential:

- A **missing-function abort** (`unimplemented function … aborting`) is a *fixable* class — you implement the function and continue. This is the same class the Linux **dw-proton** patches solve.
- A **categorical force-quit** (the anti-cheat fingerprints the environment and kills the process with no fixable error) would have been the **kill signal** for the whole project.

Milestone 1 was designed to be the cheapest, most decisive experiment. Its result downgraded the project's top risk.

---

## Test setup

| Component | Configuration |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2**. ✅ This confirms the configuration where the dw-proton `#ifdef __x86_64__` int3 hack compiles. |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **`Windows 11 Pro`** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` (a plain stderr redirect captures nothing — see [how to capture logs](#how-to-capture-logs-on-crossover)) |

---

## The verdict

**The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. The project's top risk — a categorical ACE force-quit — was **downgraded** by this evidence.

---

## What actually happens (direct `Endfield.exe` launch)

The failure unfolds in six steps:

1. **Modules load cleanly.** `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE / `SGuard` / `gsp_core` module ever loads** — the failure precedes ACE bootstrap entirely.

2. **Heavy anti-debug probing.** `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" anti-tamper layer) runs hundreds of `NtQueryInformationProcess` calls against handle `-1`:

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |
   | `0x24`/`0x25` | ProcessCookie / image info | few |

3. **Jump to an unmapped address.** Execution jumps to `0x6CD268` and tries to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

4. **The protector's own SEH handler re-enters itself.** The handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches the fault, but under Wine's exception dispatch it re-enters repeatedly — the log prints `unwind_exception_handler detected collided unwind` over and over.

5. **Stack overflow.** The loop runs **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` kills the thread through stack exhaustion.

6. **Process relaunch.** A fresh `Endfield.exe` pid appears in the macOS log — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it is a handled-exception loop, not an unhandled crash).

### Trace excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```python

---

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` — the "tpshell" the dw-proton patch comment names — failing to survive Wine's exception-dispatch/unwind implementation.

Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding does not match Windows semantics exactly, the handler collides and loops. That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches ([02 — dw-proton ACE patches](02-dwproton-ace-patches.md)).

**Conclusion:** the macOS failure is the **same family** as the Linux one, and **user-space-addressable**.

---

## Milestone 1b — the launcher path (confirmed)

Run `20260714-152928`, through `GRYPHLINK/Launcher.exe` → **Launch**:

**The game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the constant address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

Confirmations:

- **The launcher itself runs fine.** The full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll` / `hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load. Only the **game child** crashes. This matches CodeWeavers' "launcher frame renders, then the app is force-quit."
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** The direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

> [!NOTE]
> An earlier draft claimed "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers. See [12 — Stage 1 protector fault](12-stage1-protector-fault.md) experiment E1.

---

## New root-cause lead: image relocation / load-layout

A closer look at the load addresses refined the hypothesis beyond "generic exception dispatch":

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (e.g. `relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also prefers `0x180000000` and gets relocated too.
- The fault target `0x6CD268` is **constant across all runs even though `EndfieldBase.dll`'s runtime base changes**. So `0x6CD268` is **not** `EndfieldBase_base + offset` — it is a **fixed absolute address the protector assumes is valid**, and it is unmapped under Wine's `win32on64` address-space layout after relocation.

**Hypothesis:** the VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where the low region is available) but points to unmapped memory under CrossOver after relocation. This is a **more specific and more testable** target than "generic exception dispatch."

**This reframed the fix plan:** the decisive next experiment became the Linux baseline comparison ([11 — Linux vs macOS comparison](11-linux-vs-macos-comparison.md)) — does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? The dw-proton `KiUser*` int3 hack may only be necessary at a *later* stage that this failure never reaches.

---

## Important caveats (do not over-conclude)

1. **Neither run had any dw-proton patch applied.** Hitting the protector loop on *stock* CrossOver is expected. What was not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline and a patched-Wine test.

2. **`GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` was not observed** — the exact call dw-proton's int3 hack intercepts. Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. This is the dw-proton *problem class*, but it was **not yet confirmed** that the specific int3 hack is the exact fix on CrossOver.

3. **NtQueryInformationProcess class `0x0c`** (350 hits) was not pinned down; `0x07` / `0x1a` / `0x22` are the load-bearing, confirmed probes.

---

## How to capture logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That is why a naive `WINEDEBUG=… wine … > log 2>&1` captures almost nothing.

The working methods (the first is baked into `scripts/01-capture-failure.sh`):

```bash

# Full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends your `--debugmsg` channels to that list. `--wait-children` keeps the wrapper attached until the game's children exit.

> [!TIP]
> To reproduce the exact investigation, capture with `+loaddll,+seh,+ntoskrnl` at minimum. Add `+relay` only if you specifically need to see `GetProcAddress` calls — relay is extremely verbose (hundreds of MB in seconds).

---

## Artifacts on disk

The decisive direct-`Endfield.exe` run is preserved at:

```text
~/endfield-debug/20260714-152216/
├── cxlog.txt        (76,837 lines — the real trace)
├── inventory.txt
└── macos-log.txt
```text

Earlier runs `20260714-1511xx` / `1512xx` are pre-capture-fix (near-empty `wine.log`) and are only useful for the process-tree / no-crash-report observations.

---

## Next steps (as they stood after Milestone 1)

- **Milestone 1b — launcher path.** ✅ Done — confirmed the identical `EndfieldBase.dll` stack overflow.
- **Milestone 2 — cheap mitigations (no rebuild).** `ProductName` was already Windows 11; still worth trying `HideWineExports`. See [07 — Rosetta & Windows spoofing](07-rosetta-and-windows-spoofing.md).
- **Milestone 3 — Linux dw-proton bisect.** Confirm which patches are load-bearing for the *same* `EndfieldBase.dll` behavior on Linux — the minimal set to port.
- **Milestone 6 — patched Wine.** The exception-dispatch / int3 patches are the direct candidates; watch Wine's `KiUserExceptionDispatcher` and `RtlUnwindEx` / `call_seh_handlers` behavior, since the fix may extend beyond the two `KiUser*Dispatcher` symbols.

The two novel Rosetta 2 fixes that ultimately resolved this (the `0F 1F` NOP skip and the privileged-instruction classification) are documented in [13 — The Working Solution](13-working-solution.md).

---

## Related documentation

| Document | What it covers |
|---|---|
| [09 — Implementation roadmap](09-implementation-roadmap.md) | The ordered, de-risking milestone plan this result fed into. |
| [11 — Linux vs macOS comparison](11-linux-vs-macos-comparison.md) | The follow-up log comparison: why the dw-proton patches were necessary-but-not-sufficient. |
| [12 — Stage 1 protector fault](12-stage1-protector-fault.md) | The deep investigation of the `EndfieldBase.dll` fault and its
