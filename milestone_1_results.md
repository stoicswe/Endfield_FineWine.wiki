# Milestone 1 Results — Endfield_FineWine Wiki

**Status**: ✅ **DONE** — Captured 2026-07-14 on Apple M3, macOS 26.5.2, CrossOver 26.2.0+

This page documents the actual failure signature observed on stock CrossOver/macOS, the interpretation of the root cause, and the follow-up actions that de-risked the project. It serves as the foundational observation that gates all subsequent milestones.

---

## 📋 Overview

| Aspect | Detail |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64 host, x86_64 Wine under Rosetta 2) |
| **CrossOver** | **26.2.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

> **Verdict**: The blocker is a **protector (VMProtect/TenProtect) exception-dispatch loop** in `EndfieldBase.dll`, *not* a kernel-driver wall and *not* a missing `ntoskrnl` function. This is a **user-space-fixable class of problem** and is squarely on the dw-proton path.

---

## 🔍 The Actual Failure Signature

### Direct `Endfield.exe` Launch

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.
4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### One-Line Trace Excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

### Milestone 1b — Launcher Path (CONFIRMED)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack loads. Only the **game child** crashes.
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

> ⚠️ **Correction**: An earlier draft said "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see [docs/12](12-stage1-protector-fault.md) E1 (a `+relay` run to check).

---

## 🧠 Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) not surviving Wine's exception-dispatch/unwind implementation. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers; when Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops. That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches ([docs/02](02-dwproton-ace-patches.md)).

So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

### Key Log-Analysis Takeaways

| Observation | Implication |
|---|---|
| Fault at **constant** `0x6CD268` across runs, even though `EndfieldBase.dll` relocates | The protector assumes a **fixed absolute address** that is unmapped on Wine's address-space layout after relocation |
| `EndfieldBase.dll` preferred base `0x180000000`; Wine relocates it every run | The constant `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed address the protector assumes is valid** |
| Linux relocates `EndfieldBase.dll` too and the protector still runs | **"It got relocated" is not the differentiator** — Linux relocates it too and the protector still runs |
| No `KiUser*Dispatcher` GetProcAddress observed (needs `+relay`) | The exact call dw-proton's int3 hack intercepts may happen by a different route under CrossOver |

---

## 📅 Milestone 1b — Launcher Path

**Run through `GRYPHLINK/Launcher.exe`, let it start the game (needs a GUI click), capture with `CX_LOG`.** Compare: does the faithful path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? This decides whether the direct-launch fault is an artifact.

- **If it still stack-overflows** → the fault is not a launch-method artifact; it is the real blocker.
- **If it reaches ACE** → the direct-launch fault may be an artifact of launching `Endfield.exe` without the launcher's initialization.

---

## 🛠️ Practical Finding: How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing (this is why the user's first runs had empty `wine.log`).

### Working Methods (from `scripts/01-capture-failure.sh`)

**Full log** (wrapper's own log + CrossOver's default channels + your channels):

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"
```

**Lightweight** (only the channels you ask for, on stderr):

```bash
"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list; `--wait-children` keeps the wrapper attached until the game's children exit.

### Artifacts on Disk

`~/endfield-debug/20260714-152216/` (the decisive direct-`Endfield.exe` run):

- `cxlog.txt` (76,837 lines — the real trace)
- `inventory.txt`
- `macos-log.txt`

Earlier runs `20260714-1511xx`/`1512xx` are pre-capture-fix (near-empty `wine.log`) and only useful for the process-tree/no-crash-report observations.

---

## 🚀 Next Steps (Updates the Roadmap)

| Milestone | Description | Status |
|---|---|---|
| **Milestone 1b** | Run through `GRYPHLINK/Launcher.exe`, capture with `CX_LOG` | ⬜ Pending |
| **Milestone 2** | Free user-space spoofs (no rebuild) — try `HideWineExports` | ⬜ Pending |
| **Milestone 3** | Linux baseline + patch bisect — confirm minimal patch set | ⬜ Pending |
| **Milestone 4** | Toolchain + swap + sign pipeline proof (first build, no patch risk) | ⬜ Pending |
| **Milestone 6** | Port the minimal patch subset ⭐ (first real integration) | ⬜ Pending |
| **Milestone 7** | Graphics + timing tuning (only after it launches) | ⬜ Pending |

> **Honest expectation**: Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are (a) get a custom Wine building and swapping cleanly