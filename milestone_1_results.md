# Milestone 1 Results: The Actual Failure Signature

> **Status: ✅ Complete.** Milestone 1 was the single observation the entire project roadmap was gated on — *what actually happens* when Arknights: Endfield launches on stock CrossOver on Apple Silicon. It was captured on **2026-07-14** on real hardware. The result downgraded the project's existential risk and set the direction for everything that followed.
>
> This page is part of the **Project History** archive. It records the diagnostic milestone, not the final solution. For the fix that followed, see [The Working Solution](13-working-solution.md) and [Stage 1 Protector Fault](12-stage1-protector-fault.md).

---

## Why Milestone 1 Existed

Before any code was written, the project faced a critical unknown. CodeWeavers rated Endfield *"Installs, Will Not Run"*, and community consensus held that CrossOver + Endfield could not work. The research phase ([Executive Summary](00-EXECUTIVE-SUMMARY.md), [Risk Register](08-risks-unknowns-open-questions.md)) identified two possible failure classes:

1. **A categorical ACE force-quit** — the anti-cheat fingerprints the environment and kills the process with no user-space fix possible. This would be a **kill signal** for the whole project.
2. **A fixable abort** — a missing `ntoskrnl.exe` function or an environment probe that a Wine patch could satisfy (the dw-proton path on Linux).

Milestone 1 was designed to be the **cheapest, most decisive** experiment: capture the real failure signature and let it decide which world we were in. It had to run **before** any build effort, because it was free and would tell us whether building anything was worthwhile.

---

## Test Environment

| Component | Configuration |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine architecture** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

> [!IMPORTANT]
> **The Wine architecture is load-bearing.** Confirming that CrossOver's Wine is **x86_64** (running under Rosetta 2) is what makes the dw-proton `#ifdef __x86_64__` int3 hack relevant at all — that fix only compiles into an x86_64 build. A native arm64 CrossOver would compile it out entirely. See [CrossOver Wine Architecture](03-crossover-wine-architecture.md).

---

## The Verdict

> **The blocker is a protector (anti-tamper) exception-handling loop — NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This is a **user-space-fixable class of problem**, squarely on the dw-proton path. The evidence **downgraded Risk #1** (categorical ACE force-quit) — the existential threat to the project — from "unresolved" to "unlikely." The failure occurred *before* ACE even loaded, inside the game's own anti-tamper layer.

---

## What Actually Happens (Direct `Endfield.exe` Launch)

The failure unfolds in six stages:

```mermaid
flowchart TD
    A["Endfield.exe + EndfieldBase.dll load (native)"] --> B["EndfieldBase.dll (VMProtect/TenProtect) runs anti-debug probes"]
    B --> C["Jump to unmapped address 0x6CD268 → execute fault c0000005"]
    C --> D["Protector SEH handler at EndfieldBase.dll+0x4b02d0 catches it"]
    D --> E["Collided unwind: handler re-enters itself repeatedly"]
    E -->|"loops 273×"| F["virtual_setup_exception stack overflow → thread dies"]
    F --> G["Process relaunches (fresh Endfield.exe pid)"]
```python

1. **Modules load cleanly.** `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE / `SGuard` / `gsp_core` module ever loads** — the failure precedes ACE bootstrap entirely.

2. **Heavy anti-debug probing.** `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" layer) runs hundreds of `NtQueryInformationProcess` calls against handle `-1` (its own process):

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | (debug/priority-related; exact meaning not pinned down) | 350 |
   | `0x24` / `0x25` | ProcessCookie / image info | few |

3. **Execute fault at a fixed address.** Execution jumps to `0x6CD268` and tries to *execute* it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute / DEP fault**, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

4. **The protector's own SEH handler catches it** at `EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`) — but under Wine's exception dispatch it **re-enters itself repeatedly**. The log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

5. **Stack exhaustion.** This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

6. **Process relaunch.** A fresh `Endfield.exe` pid appears (anti-tamper watchdog / re-exec behavior). **No macOS `.ips` crash report is produced** — it is a handled-exception loop, not an unhandled crash.

### Trace excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x
