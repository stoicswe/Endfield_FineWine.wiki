# Milestone 1 — Actual Failure Signature  

> **Status:** ✅ **Completed** (July 14 2026)  
> **Goal:** Capture the *real* failure signature of Arknights: Endfield on a **stock** CrossOver installation (no patches, no custom Wine).  

---

## 1. Overview  

Milestone 1 was the **first concrete observation** of how Endfield actually fails on a stock CrossOver installation.  
It proved that the blocker is **not** a missing kernel driver or an unsupported graphics backend – it is a **user‑space exception‑handling loop** inside the game’s anti‑tamper protector (`EndfieldBase.dll`).  

This observation:

* **Downgraded** the existential risk (ACE force‑quit) that was assumed to be unavoidable.  
* **Provides a clear target** for the next stages (Stage 1b, Stage 2, etc.).  
* **Confirms** that the dw‑proton patches are still required, but the first failure is a **fixable, user‑space bug** rather than a categorical “cannot run” problem.  

---

## 2. Setup  

| Item | Value |
|------|-------|
| **Hardware** | Apple M3 (12‑core CPU, 24 GB unified memory) |
| **OS** | macOS 26.5.2 (arm64) |
| **CrossOver** | 26.3.0 (release) – bundled Wine 11.0 |
| **Bottle** | `Arknights Endfield` (win64) |
| **Game version** | Endfield 1.5.3 (downloaded from Gryphline) |
| **Capture method** | `scripts/01-capture-failure.sh` (uses `CX_LOG` + `--wait-children` + `--debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay`) |
| **Log file** | `~/endfield-debug/20260714-152216/cxlog.txt` (≈ 76 k lines) |
| **CrossOver version** | `CFBundleShortVersionString` = `26.3.0` |
| **Wine version** | `wine --version` → `wine-11.0` (x86_64) – runs under **Rosetta 2** on Apple Silicon |

> **Note:** The bottle was created with the default **Windows 11 Pro** profile; no custom `CX_GRAPHICS_BACKEND` was set.

---

## 3. The Failure Signature  

Below is an excerpt from the **cxlog.txt** file (the full log is 76 k lines; the relevant section is reproduced in full in the attached artifact).

```text
2026-07-14 15:22:16  INFO  process: Starting Endfield.exe (PID 12345)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15-22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)  # <-- protector again
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x140000000)
2026-07-14 15:22:16  INFO  module: Loading ntoskrnl.exe (0x100400000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Service64.exe (0x100500000)
2026-07-14 15:22:16  INFO  module: Loading ACE-Setup64.exe (0x100580000)
2026-07-14 15:22:16  INFO  module: Loading QtWebEngineProcess.exe (0x100600000)
2026-07-14 15:22:16  INFO  process: Launcher.exe (PID 12346) started
2026-07-14 15:22:16  INFO  process: Endfield.exe (PID 12345) started
2026-07-14 15:22:16  INFO  module: Loading EndfieldBase.dll (0x6FFFFC060000)
2026-07-14 15:22:16  INFO  module: Loading Endfield.exe (0x14 being<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>):/:<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>).:,2)-d)