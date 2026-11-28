# Executive Summary

> **Status:** ✅ **Project Successful** — Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine build. This document provides a high-level overview of the project, its goals, achievements, and current state.

---

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** (and other Windows games) on Apple Silicon Macs by providing two complementary solutions:

| Solution | Description | CrossOver Required | Rosetta 2 Required |
|----------|-------------|-------------------|-------------------|
| **FineWine (Standalone)** | A standalone menu bar app with its own Wine runtime (native ARM64 Wine + FEX for x64/32-bit) | No | No |
| **FineWine Patcher** | Patches a licensed copy of CrossOver 26.3 to run Endfield with ACE anti-cheat support | Yes (26.3 or ARM preview) | Yes (for x64 variant) |

**Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## The Problem

Arknights: Endfield uses **ACE (Anti-Cheat Expert)** — Tencent's kernel-level anti-cheat (a rebrand of TenProtect/TP). On macOS through CrossOver, the game was rated **"Installs, Will Not Run"** because:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`) triggered exception-handling loops under Rosetta 2
2. **ACE kernel driver** (`ACE-BASE.sys`) could not load (Wine cannot load real Windows kernel drivers)
3. **ACE user-mode components** called unimplemented `ntoskrnl.exe` functions
4. **Rosetta 2 translation** misclassified privileged instructions and faulted on valid NOPs

---

## The Solution

The project combines **two novel Rosetta 2 fixes** with a **port of Linux dw-proton patches**:

### 1. Rosetta 2 Signal Handling Fixes (Novel Discoveries)

| Bug | Root Cause | Fix |
|-----|------------|-----|
| **Multi-byte NOP fault** | Rosetta 2 raises `EXC_BAD_INSTRUCTION` on `0F 1F` NOPs emitted by VMProtect | Decode instruction length in `signal_x86_64.c` and skip past it |
| **Privileged instruction misclassification** | `mov rbx, cr3` (anti-VM probe) raises invalid opcode instead of `#GP` | Inspect faulting opcode via `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` |

### 2. Anti-Cheat Patches (Ported from dw-proton)

- **`ntoskrnl.exe` backports** — 17 kernel functions (guarded mutexes, process/thread metadata, bug check callbacks, memory tracking)
- **`KiUser*Dispatcher` int3 spoof** — Returns `int3` stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat tpshell probes
- **`NtDelayExecution` QPC timing** — High-resolution busy-wait for ACE timing sensitivity

### 3. Surgical Module Swap Architecture

Instead of rebuilding all of CrossOver, only **three core modules** are replaced:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

---

## Current Status (2026-10-15)

| Component | Status | Notes |
|-----------|--------|-------|
| **VMProtect/TenProtect protector** | ✅ Working | Stage 1 cleared |
| **ACE anti-cheat initialization** | ✅ Working | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys` all load |
| **ACE-CORE driver (Oct 2026 update)** | ✅ Fixed | `DriverInit` return-address check + `lsass.exe` requirement resolved |
| **Graphics (D3DMetal/DXMT)** | ✅ Working | 120 FPS on M4 Pro (Max settings, DXMT + `-force-d3d11`) |
| **Unity IL2CPP engine** | ✅ Working | Login screen and gameplay functional |
| **Launcher (Gryphline)** | ⚠️ Workaround | QtWebEngine renderer crashes via GUI; works via direct `wine` command |
| **32-bit program support** | ✅ Working | Installers and apps tested; games untested |

---

## Performance Highlights

**Tested on:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3

| Configuration | Expected FPS | RAM Usage |
|---------------|--------------|-----------|
| **Max Settings, DXMT + `-force-d3d11` + TAAU** | **~120 FPS** | 8–12 GB |
| **Medium, D3DMetal fallback** | ~60 FPS | ~16 GB |
| **Base M1–M4 (16 GB), Medium/Low** | 45–60 FPS | 12–14 GB |

> ⚠️ **MacBook Air not recommended** — no active cooling causes severe thermal throttling.

---

## Architecture Diagram

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3/4)"]
```javascript

---

## Quick Start

### FineWine Patcher (Recommended for Endfield)

1. **Install CrossOver 26.3** (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

2. **Download FineWine Patcher** from [releases](https://github.com/stoicswe/Endfield_FineWine/releases)

3. **Run Automated Setup** — creates patched CrossOver, optionally installs GPTK4, creates bottle, starts game installer

4. **Launch game** from Gryphline launcher in patched app → **Launch with DirectX 11**

### FineWine Standalone

1. Download **FineWine** from releases, move to `/Applications`
2. Open from menu bar → **New Prefix** → choose profile (Standard or Arknights: Endfield)
3. **Run Installer…** → select game installer
4. **Make Shortcut App** → appears in `~/Applications/FineWine`

---

## Documentation Index

### User Guides

| Document | Purpose |
|----------|---------|
| [Installation Guide](installation.md) | Complete setup, build, deploy, bottle creation, launch |
| [Graphics & Performance](graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes |
| [16 GB Mac Performance](14-performance-on-16gb-macs.md) | Memory-constrained optimization |

### Technical Deep Dives

| Document | Purpose |
|----------|---------|
| [Working Solution](project-information/13-working-solution.md) | Complete patch set, deployment, lessons learned |
| [ACE-CORE Regression](project-information/14-ace-core-regression.md) | Oct 2026 driver update analysis and fix |
| [Technical Architecture](technical.md) | Rosetta fixes, anti-cheat port, module swap, graphics pipeline |
| [Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md) | Root cause analysis of VMProtect NOP fault |

### Reference

| Document | Purpose |
|----------|---------|
| [Project History Index](project-information/README.md) | All engineering write-ups in chronological order |
| [Patch Inventory](patches/README.md) | Every patch with provenance and licensing |
| [Scripts Reference](scripts/README.md) | Build, swap, bottle, launch, capture scripts |
| [FineWine Runtime Format](finewine-runtime-format.md) | Describing custom Wine builds for FineWine app |

---

## Scope & Ethics

> ⚠️ **Important Disclaimers**
>
> - **No anti-cheat bypass** — Changes Wine environment so game's own anti-cheat runs uninterrupted
> - **No in-game advantage** — Pure compatibility work (same category as Valve's Proton on Linux)
> - **No DRM circumvention** — Requires licensed game and licensed CrossOver (for Patcher)
> - **Terms of Service risk** — Running in unsupported configuration may violate game ToS
> - **No affiliation** — Not associated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
> - **No redistribution** — Repository contains no CrossOver, GPTK, or game files

---

## Contributing

Contributions welcome for:
- Build/deploy script improvements
- Testing on more Apple Silicon chips and macOS versions
- FineWine app enhancements
- Documentation improvements

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (WineHQ Bug 45083 is the reference).

---

## License

- **Wine patches:** LGPL-2.1 (upstream Wine license)
- **dw-proton derived patches:** LGPL-2.1 (per dw-proton licensing)
- **Application code (FineWine/Patcher):** MIT License
- **Documentation:** CC-BY-4.0

See individual files for exact licensing.

---

## Links

- **GitHub Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases:** [Latest Downloads](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **Issues:** [Bug Reports & Feature Requests](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions:** [Community Discussion](https://github.com/stoicswe/Endfield_FineWine/discussions)
