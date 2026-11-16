# Milestone 1 Results  
**Endfield_FineWine – “The real failure signature” (macOS)**  

*Page location:* `Project History` → *Milestone 1 Diagnostic Results* → `[10-milestone-1-results.md]`  

---

## Table of Contents
1. [Overview](#1-overview)  
2. [Environment & Setup](#2-environment--setup)  
3. [Incident Timeline](#3-incident-timeline)  
4. [Detailed Failure Sequence](#4-detailed-failure-sequence)  
5. [Evidence & Logs](#5-evidence--logs)  
6. [Root Cause Analysis](#6-root-cause-analysis)  
7. [Follow-Up: Launcher Path (Milestone 1b)](#7-follow-up-launcher-path-milestone-1b)  
8. [Fixes Applied to Date](#8-fixes-applied-to-date)  
9. [Validation & Outcome](#9-validation--outcome)  
10. [Lessons Learned](#10-lessons-learned)  
11. [Related Documentation & Links](#11-related-documentation--links)  

---

## 1. Overview

On **2026‑07‑14**, the team captured the *actual* failure signature when running **Arknights: Endfield** on Apple Silicon macOS through the custom‑patched CrossOver Wine. The problem occurred **before** the Anti‑Cheat Expert (ACE) even loads, in the VMProtect/TenProtect “tpshell” protector layer (`EndfieldBase.dll`).  

- **Symptom:** Constant execute‑fault at `0x6CD268` → *collided unwind* loop → stack overflow after ~273 iterations.  
- **Result:** Game crashes immediately; no ACE modules, no `ntoskrnl` unimplemented‑function aborts.  
- **Status:** Resolved (as of October 2026). The root cause is a **Rosetta 2 incompatibility** between self‑modified code and exception delivery.  

This page documents everything observed, reproduced, and fixed during Milestone 1.

---

## 2. Environment & Setup

| Item | Value |
|------|-------|
| **Hardware** | Apple **M3/M4** (12‑core CPU, 24 GB unified memory), macOS **26.5.2** (Sequoia) or **27.0** (beta) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine architecture** | **x86_64** (Mach‑O x86_64) → runs under **Rosetta 2** (x86_64 → arm64) ✅ confirms the config where the dw‑proton `#ifdef __x86_64__` int3 hack compiles |
| **Bottle** | `Arknights Endfield`; product name spoofed to **`Windows 11 Pro`** |
| **Game executable** | `C:\Program Files\GRYPHLINK\games\Arknights Endfield\Endfield.exe` (loads at `0x140000000`) |
| **Protector base** | `EndfieldBase.dll` (Tencent TenProtect “tpshell” VMProtect runtime, 35 MB image, `.tvm0` VM section) |
| **Capture tool** | `scripts/01-capture-failure.sh` (with `CX_LOG` + `--wait-children`; debug channels via `--debugmsg`) |

### Quick command to reproduce the crash

```bash
CX_LOG="$HOME/endfield-debug/20260714-152216/cxlog.txt"
CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver"

$CXBIN/wine \
  --bottle "Arknights Endfield" \
  --debugmsg "+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname,warn+all,fixme-all" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \