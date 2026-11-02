# Endfield_FineWine Wiki — Milestone 1 Results

## Overview

**Status:** ✅ **DONE** (2026-07-14)

This page documents the critical failure signature captured during Milestone 1 of the Endfield_FineWine project. The observation captured here gates the entire roadmap and determines whether the project proceeds with user-space fixes or encounters an existential kernel wall.

> **Quote from roadmap:** *"Milestone 1 is the cheapest, most decisive gate. If the blocker is a categorical ACE force-quit, stop. If it's a fixable protector-compat, proceed."* ✅ **Milestone 1 confirms the blocker is user-space-fixable.**

---

## 1. The Actual Failure Signature

### Hardware & Environment

| Component | Details |
|-----------|---------|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** ✅ |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |

### Capture Method

- Used `scripts/01-capture-failure.sh` with `CX_LOG` + `--wait-children`
- **Critical note:** A plain `WINEDEBUG` redirect captures almost nothing — CrossOver's `bin/wine` is a Perl wrapper that detaches and overwrites `WINEDEBUG`. Must use `CX_LOG` or `--debugmsg` channels.

### One-Line Trace Excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

### Direct `Endfield.exe` Launch Sequence

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/SGuard/gsp_core module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:
  - `0x07` — **ProcessDebugPort** (anti-debug): **21** hits
  - `0x1a` — **ProcessWow64Information** (arch/env detection): **71** hits
  - `0x22` — **ProcessExecuteFlags** (DEP state): **137** hits
  - `0x0c` — (debug/priority-related): **350** hits
  - `0x24`/`0x25` — ProcessCookie / image info: few hits
3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.
4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

---

## 2. Interpretation & Key Findings

### The Blocker Is **Not** a Kernel Wall

> **Verdict:** The blocker is a protector (anti-tamper) exception-handling loop, **NOT** a kernel-driver wall and **NOT** a missing `ntoskrnl` function. This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence.

### Two Distinct Problem Layers

| Layer | Description | Status |
|-------|-------------|--------|
| **Layer A — Rosetta 2 detection surface** | CPUID `VirtualApple`, missing AVX-512, timing side-channels | Not why the game fails today |
| **Layer B — Wine environment fingerprints** | Tell-tale exports (`wine_get_version`, etc.), `RtlGetVersion` spoofing | Cheap levers to try (roadmap milestone 2) |

### The Actual Fault

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) not surviving Wine's exception-dispatch/unwind implementation. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers; when Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops.

> **Note:** The only documented stock-Proton abort (GE issue #433) is `unimplemented function msimg32.dll.AlphaBlend` — **not** an `ntoskrnl.exe` function. So it is *not yet proven* that the ntoskrnl backports are even the relevant fix on macOS, versus an ACE environment force-quit that no user-space patch can cure. ⚠️ This must be resolved **first** (it's free) before any build effort.

---

## 3. Milestone 1b — Launcher Path (CONFIRMED)

### Experiment Setup

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

### Confirmations

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack loads. Only the **game child** crashes.
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

### New Root-Cause Lead: Image Relocation / Load Layout

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module). `Endfield.exe` itself loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does *not* get its preferred base.

**Hypothesis:** The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation. This is a **more specific and more testable** target than "generic exception dispatch," and it may explain why we never reach the `KiUser*Dispatcher` stage dw-proton patches.

---

## 4. Practical Finding: How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing (this is why the user's first runs had empty `wine.log`).

### Working Methods

**Method 1 — Baked into `scripts/01-capture-failure.sh`:**

```bash

# full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"
```bash

**Method 2 — Lightweight (only the channels you ask for, on stderr):**

```bash
"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list; `--wait-children` keeps the wrapper attached until the game's children exit.

---

## 5. Next Steps (Updates the Roadmap)

### Milestone 1b — Launcher Path

- Run through `GRYPHLINK/Launcher.exe`, let it start the game (needs a GUI click), capture with `CX_LOG`. Compare: does the faithful path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? This decides whether the direct-launch fault is an artifact.

### Milestone 2 — Cheap Mitigations (No Rebuild)

- `ProductName` is already Windows 11; still try `HideWineExports`.
- More relevant here: test whether disabling the protector's need for the failing path helps (little user-space leverage without a rebuild — the real fix is patched Wine).

### Milestone 3 — Linux dw-Proton Bisect

- Confirm which patches are load-bearing for the *same* `EndfieldBase.dll` exception behavior on Linux; that's the minimal set to port.

### Milestone 6 — Patched Wine

- The exception-dispatch/int3 patches are the direct candidates. Because the fault is an execute-fault handled by a colliding unwind,
