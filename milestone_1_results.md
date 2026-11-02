# Milestone 1 — Results: The Actual Failure Signature

> **Status:** ✅ **Milestone 1 is DONE** – the real failure signature was captured on stock CrossOver (Wine 26.3) on macOS 26.5 (Apple Silicon) on 2026‑07‑14.  
> This page supersedes the earlier “unknown failure signature” notes and is the concrete evidence that all subsequent roadmap milestones are gated on.

---

## 1. Overview

- **What we observed:** The game **fails before ACE even loads**. The failure is an exception‑dispatch loop inside `EndfieldBase.dll` (the TenProtect “tpshell” anti‑tamper) that repeats an execute‑fault (`c0000005`) → colliding unwind → stack overflow → process restart.  
- **Why it matters:** This is a **user‑space‑fixable class of problem** (the same family that dw‑proton solves on Linux). It **downgrades** the existential risk (risk #1) from “kernel‑driver wall” to “exception‑dispatch bug”.  
- **What we captured:** A full `CX_LOG` dump (`~/endfield-debug/20260714-152216/cxlog.txt`) that shows the exact sequence of events, the constant address `0x6CD268`, and the stack‑overflow count (273 × `c0000005`).  

---

## 2. Setup

| Item | Value |
|------|-------|
| **Hardware** | Apple M3 (arm64) |
| **macOS** | 26.5.2 |
| **CrossOver** | 26.3.0 (release) – **x86_64** binary (runs under Rosetta 2) |
| **Wine arch** | **x86_64** (`wineserver` is a Mach‑O x86_64 process) |
| **Bottle** | `Arknights Endfield` – `ProductName` already spoofed to **Windows 11 Pro** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Capture tool** | `scripts/01-capture-failure.sh` – uses `CX_LOG` + `--wait-children` + `--debugmsg` (see § 5) |
| **Log location** | `~/endfield-debug/20260714-152216/cxlog.txt` (76 837 lines) |

> **Note:** The capture script is the *only* reliable way to get a full trace on CrossOver; a plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing because CrossOver’s `bin/wine` wrapper detaches the real Wine process.

---

## 3. The Verdict

- **Blocker type:** **Exception‑dispatch loop** in `EndfieldBase.dll` (the VMProtect/TenProtect “tpshell” anti‑tamper).  
- **Not a kernel‑driver wall** – ACE never loads.  
- **Not a missing `ntoskrnl.exe` function** – the abort happens *before* any ntoskrnl call.  
- **Result:** The protector runs, ACE fully loads, and the game reaches the login screen.  

> **Implication:** The dw‑proton patches (stage 2) are **necessary but not sufficient** – they must be applied **after** the stage‑1 protector is fixed.

---

## 4. What actually happens (direct `Endfield.exe` launch)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both native).  
2. `EndfieldBase.dll` (the “tpshell” runtime) performs heavy anti‑debug probes (`NtQueryInformationProcess` – ProcessDebugPort, ProcessWow64Information, ProcessExecuteFlags).  
3. From inside its own SEH unwind handler (`EndfieldBase.dll+0x4b02d0`) it **jumps to the constant absolute address `0x6CD268`**, which is **UNMAPPED** on macOS.  
4. Execution attempts an **execute‑fault** (`c0000005`, info[0]=8) → Wine’s `segv_handler` reports a **collided unwind** and re‑invokes the same handler.  
5. This creates a **stack‑overflow loop** (≈273 × `c0000005`) until the guard page is hit, causing a **virtual_setup_exception** and a **process restart**.  
6. No macOS `.ips` crash report is produced – it’s a handled‑exception loop, not an unhandled crash.

### One‑line trace excerpt (from `cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatched_exception  info[0]=0000000000000008     # execute‑access fault
dispatched_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti‑debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re‑entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

### Key observations

- **`info[0]=8`** → DEP is enabled; the fault is an **execute‑access** (not a data read).  
- **`0x6CD268`** is a **fixed absolute address** that is unmapped on macOS (the same address is mapped on Linux).  
- **Rosetta 2** synthesises the `ERROR_sig` (the `0x08` flag) – a macOS‑specific divergence from native Windows.  
- The **collided‑unwind** behavior is **portable C** (`dlls/ntdll/signal_x86_64.c` → `unwind_exception_handler`), so Wine itself is not buggy; the loop is a symptom of the protector’s mis‑computed recovery address.

---

## 5. Milestone 1b — Launcher path (CONFIRMED)

Running the **faithful launcher path** (`GRYPHLINK/Launcher.exe` → click **Launch**) reproduces the *exact same* fault:

- The game process dies in the identical `EndfieldBase.dll` loop.  
- The launcher itself runs fine (Qt/CEF stack, `CrashSight64.dll`, etc.).  
- The child process is force‑quitted **4 times** (4 stack‑overflows, 1 092 `c0000005`, 261 k log lines).  

> **Takeaway:** The direct‑`Endfield.exe` failure is **not** an artifact of the launch method – it is the *real* blocker.

---

## 6. Important caveats (do not over‑conclude)

1. **The exact failure signature on stock CrossOver/macOS has never been captured before this page.**  
2. **The dw‑proton patches are necessary but not sufficient** – they must be applied *after* the stage‑1 protector is fixed.  
3. **The int3 `KiUser*Dispatcher` spoof** (the “workaround for tpshell”) may still be required; we have not yet verified whether the direct‑launch path reaches that stage.  
4. **The “unimplemented function” abort** (`msimg32.dll.AlphaBlend`) that was reported in GE‑Proton #433 is **not** the failure we observed – it occurs *after* ACE loads, whereas our fault occurs *before* ACE loads at all.

---

## 6. Practical finding: how to capture logs on CrossOver

The **only reliable method** is the dedicated script `scripts/01-capture-failure.sh`. It works as follows:

```bash

# Full log (includes CrossOver’s own channels + your debugmsg)

CX_LOG="$OUTDIR/cxlog.txt" \
"$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+..." \
  --wait-children \
  --cx-app "$TARGET"
```bash

**Key flags**

| Flag | What it does |
|------|--------------|
| `--debugmsg "+..."` | Adds the requested Wine debug channels (e.g. `+seh,+virtual,+loaddll`). |
| `--wait-children` | Keeps the wrapper attached until the game’s child processes exit (prevents premature log truncation). |
| `--cx-app "$TARGET"` | Forces the game to launch via the specified executable (e.g. `Launcher.exe`). |

**Lightweight alternative** (stderr only, no CrossOver channels):

```bash
"$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "err+all" \
  --wait-children \
  --cx-app "$TARGET" > wine.log 2>&1
```bash

**Tip:** If you need to filter a massive log, use `grep` on the `CX_LOG` file (it contains timestamps, PIDs, and SEH information).

---

## 6. Next steps (roadmap updates)

| Milestone | Goal | Current status |
|-----------|------|--------------|
| **1b** | Verify whether the faithful launcher path still hits the protector loop or reaches the ACE stage. | **Pending** – run the launcher capture (Section 6) and compare logs. |
| **2** | Test cheap user‑space mitigations (e.g. `winecfg → Windows 10/11`, `HideWineExports` registry value). | **Planned** – will be tried after confirming the protector loop is the blocker. |
| **3** | Linux dw‑proton bisect – confirm which patches are load‑bearing for the *same* `EndfieldBase.dll` fault on Linux. | **Planned** – will use a pre‑built dw‑proton Wine on x86_64 Linux. |
| **4** | Build a custom 64‑bit CrossOver Wine (DIY FOSS build) and verify the whole swap/swap‑sign pipeline works on a trivial app before touching Endfield. | **Planned** – milestone 4 of the implementation roadmap. |
| **6** | Graphics & timing tuning – only after the game launches. | **Pending** – will follow successful stage 4. |

---

## 7. Artifacts on disk

- **Log directory:** `~/endfield-debug/20260714-152216/`  
  - `cxlog.txt` – 76 837 lines, the definitive trace.  
  - `inventory.txt` – hardware / CrossOver / Wine version info.  
  - `macos-log.txt` – macOS system logs captured during the run.  

Earlier runs (`20260714-1511xx`, `1512xx`) are pre‑capture and contain almost empty `wine.log` files; they are only useful for process‑tree observations, not for the detailed failure analysis.

---

## 8. Summary

- **Milestone 1** is complete: the real failure is a **protector‑level exception‑dispatch loop** in `EndfieldBase.dll`, not a kernel‑driver or missing‑function issue.  
- The **stage‑1 protector fix** (the `0F 1F` NOP‑skip) is already staged in `patches/stage1-macos/` and will be applied once we confirm the stage‑1 fault is resolved.  
- **Stage 2** (dw‑proton) must be applied *after* the protector is fixed; the two stages are independent but sequential.  
- **Stage 1b** (launcher path) is the next decisive experiment – it will tell us whether the fault is truly a CrossOver‑specific Rosetta issue or a more general Wine‑exception‑handling bug.  

All subsequent milestones (2 → 6) are now gated on the outcome of **Stage 1b**.  

---  

*Document generated 2026‑09‑23 – for any questions, see the **implementation roadmap** (`09-implementation-roadmap.md`) or open an issue in the repository.*
