# Endfield_FineWine — Project History — Milestone 1 Results

> **Status:** ✅ **Completed** – the real failure signature was captured on 2026‑07‑14.  
> **Relevance:** This page documents the *actual* blocker that was observed on stock CrossOver/macOS, which drives the rest of the roadmap (milestones 2‑7).  

---

## 1. Overview

Milestone 1 was the first concrete observation of the failure that prevented **Arknights: Endfield** from launching on Apple Silicon macOS under CrossOver.  

- **What we captured:** a **protector (VMProtect/TenProtect) exception‑handling loop** inside `EndfieldBase.dll` that repeatedly triggers an execute‑fault (`c0000005`) at a constant address (`0x6CD268`), causing a *collided unwind* → *stack overflow* → process relaunch.  
- **What it is NOT:** a missing kernel‑driver (`ntoskrnl.exe`), a missing anti‑cheat (`ACE`), or a generic Wine crash.  
- **Why it matters:** The failure occurs **before ACE even loads**, so the dw‑proton patches (stage 2) cannot be applied until this stage 1 issue is resolved.  

> **Key takeaway:** The macOS‑specific failure is a user‑space, Wine‑exception‑dispatch bug that is *fixable* (see § 12‑stage1‑protector‑fault.md).  

---

## 2. Setup

| Item | Value |
|------|-------|
| **Hardware** | Apple M3 (12‑core CPU, 24 GB unified memory) |
| **macOS** | 26.5.2 (arm64) |
| **CrossOver** | 26.3.0 (release) – also tested on 27.0 Preview (`cxpreview-20260702-rc1`) |
| **Wine arch** | **x86_64** (`wineserver` is Mach‑O x86_64) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield` (win64) – `ProductName` spoofed to **Windows 11 Pro** |
| **Game executable** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Protector DLL** | `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `scripts/01-capture-failure.sh` with `CX_LOG` env‑var and `--wait-children` flag (see § 5) |

*All values were verified on the same machine; no dw‑proton patches were applied.*

---

## 2. The Verdict

> **The blocker is a protector (VMProtect/TenProtect) exception‑dispatch loop, not a kernel‑driver wall or a missing `ntoskrnl` function.**  

- The failure occurs **before ACE loads**, so dw‑proton’s stage‑2 patches are irrelevant until stage 1 is cleared.  
- The issue is **user‑space‑fixable** (exception‑handling bug in Wine/Rosetta), not a categorical ACE force‑quit.  

---

## 3. Detailed Failure Description

### 3.1 What actually happens (direct `Endfield.exe` launch)

1. `Endfield.exe` and `EndfieldBase.dll` load successfully (both native).  
2. `EndfieldBase.dll` (the **tpshell**/VMProtect anti‑tamper) runs heavy **environment probing** via `NtQueryInformationProcess` (classes 0x07, 0x1a, 0x22, 0x24, 0x25).  
3. Execution then **jumps to an unmapped address `0x6CD268`** and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute‑fault).  
4. The protector’s own SEH handler (`EndfieldBase.dll+0x4b02d0`) catches the fault, but under Wine’s exception dispatch it **re‑enters itself** repeatedly.  
5. The log shows **273 iterations** of `c0000005` → `detected collided unwind` → `virtual_setup_exception stack overflow` → thread death → process relaunch.  

#### Log excerpt (from `cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re‑entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```python

### 3.2 Interpretation

- **Not a kernel‑driver abort** – ACE (`ACE-BASE.sys`) never loads; the failure is inside `EndfieldBase.dll`.  
- **Not a missing ntoskrnl export** – the game never reaches any ntoskrnl call; the abort is purely in the protector’s SEH loop.  
- **Root cause:** Wine’s exception handling on macOS (Rosetta 2) does not correctly unwind the protector’s self‑referencing SEH handler, causing a *collided unwind* → stack overflow. This is the same class of bug documented in **WineHQ Bug 45083** (VMProtect‑style protectors under Wine on macOS).  

> **Conclusion:** The dw‑proton patches (stage 2) are *necessary* but *not sufficient*; they must be applied **after** the stage‑1 protector loop is eliminated (or bypassed).

---

## 4. Milestone 1b – Launcher Path

Running the game **through the Gryphlink launcher** (`GRYPHLINK/Launcher.exe`) reproduces the exact same failure:

- The launcher itself runs fine (Qt/CEF stack loads).  
- The **game child process** (`Endfield.exe`) crashes with the identical `0x6CD268` execute‑fault → collided unwind → stack overflow → 4 relaunches.  
- **ACE never loads** – the same `EndfieldBase.dll` loop is hit before any anti‑cheat module can initialise.  

> **Implication:** The failure is **not** an artifact of a direct `Endfield.exe` launch; it is the *real* blocker that must be solved before any launcher‑based approach can succeed.

---

## 5. Capturing Logs on CrossOver

CrossOver’s `bin/wine` is a Perl wrapper that **overwrites** `WINEDEBUG`. To get useful logs:

1. **Set the `CX_LOG` environment variable** (the script does this automatically).  
2. **Pass the desired debug channels** with `--debugmsg`. Recommended for stage 1:

```bash

# Full log (includes CrossOver’s default channels + your requested ones)

CX_LOG="$HOME/endfield-debug/20260714-152216/cxlog.txt" \
  "$CXBIN/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> /dev/null
```bash

- **`+loaddll`** – shows every module load (helps verify the int3 hack).  
- **`+seh`** – shows SEH entry/exit and collided‑unwind events.  
- **`+relay`** – captures `GetProcAddress` calls (useful for confirming whether the int3 hack is reached).  

> **Tip:** If you only need the protector’s exception details, use `+seh,+virtual` instead of the full set.

### 5.1 Practical command examples

```bash

# Light‑weight log (only the channels you ask for, written to stderr)

$CXBIN/wine --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1

# Full CrossOver log (includes timestamps, PIDs, SEH, unwind, process, module, loaddll, threadname)

CX_LOG="$HOME/debug/20260714-152216/cxlog.txt" \
  "$CXBIN/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

- **`--wait-children`** keeps the wrapper attached until the game’s child processes exit, ensuring the log captures the entire lifecycle.  
- **`CX_LOG`** forces CrossOver to enable `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` automatically; you can still add extra channels with `--debugmsg`.

---

## 6. Artifacts on Disk

The decisive run created the following directory and files:

```text
~/endfield-debug/20260714-152216/
├── cxlog.txt                # 76,837 lines – the full trace (includes the 273‑iteration loop)
├── inventory.txt            # bottle info, CrossOver version, etc.
└── macos-log.txt            # macOS system log (process tree, etc.)
```text

Earlier runs (e.g., `20260714-1511xx`) produced almost empty `wine.log` because the Perl wrapper suppressed most output; the **only reliable source** is `cxlog.txt` as shown above.

---

## 7. Next Steps (Roadmap)

| Milestone | Goal | How to start |
|-----------|------|--------------|
| **1b** | Verify the *launcher* path also hits the same fault. | Run the Gryphlink launcher, capture logs with the same `--debugmsg` flags. |
| **2** | Test free user‑space spoofs (no rebuild). | `winecfg` → set Windows 10/11; `reg add HKCU\Software\Wine /v HideWineExports /d Y`. |
| **3** | Linux baseline + patch bisect. | Install Endfield under dw‑proton on an x86_64 Linux box; bisect the 4 dw‑proton patches to find the minimal load‑bearing set. |
| **4** | Toolchain proof – build a vanilla 64‑bit CrossOver Wine, swap, sign, and launch a trivial app. | Follow § 4 of the implementation roadmap (milestone 4). |
| **6** | Port the minimal patch subset (int3 hack, ntoskrnl em‑backports, QPC patch). | Apply the patches from `patches/stage2-dwproton/`, rebuild, swap, re‑sign. |
| **7** | Graphics & timing tuning (once launch works). | Try backends in order: **DXMT → D3DMetal → DXVK → MoltenVK**; verify timing stability under Rosetta. |

**Kill criteria:** If stage 1 shows a *categorical* ACE force‑quit (no protector loop, immediate process termination), the project is considered dead‑ended and further effort is not warranted.

---

## 7. Conclusion

Milestone 1 gave us a **clear, reproducible failure signature** that is **user‑space fixable**. The protector exception loop is the only obstacle before ACE can be satisfied, and it is directly addressable by:

1. **Understanding** the exact exception sequence (already documented).  
2. **Applying** the dw‑proton int3 `KiUser*Dispatcher` spoof (stage 2) *or* fixing the Rosetta‑2 exception handling bug (stage 1).  

The roadmap now proceeds with cheap, decisive experiments (1b, 2, 3) before any heavy build work (4, 6). The community has the necessary documentation, scripts, and patch inventory to move forward confidently.

---  

*For deeper technical details, see:*  

- **[12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)** – full analysis of the protector loop and the Rosetta 2 NOP‑skip fix.  
- **[10‑milestone‑1‑results.md](10-milestone-1-results.md)** – the original log capture and comparison to Linux failures.  
- **[07‑rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** – how Wine fingerprints and OS spoofing work.  

*Keep this page as the reference point for any future debugging of the Endfield launch on macOS.*
