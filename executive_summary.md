# Executive Summary

## Project Overview

**Endfield_FineWine** is a landmark compatibility project that successfully runs **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. This project represents the first known working setup for this game on macOS, overcoming significant technical barriers that were widely considered insurmountable.

> **Status:** ✅ **Working** (verified on M4 Pro, M3, and base M4)
> **Date:** Research phase began 2026-07-14 · Solution achieved 2026-07-14 · Verified through 2026-09-23

---

## The Problem

### Background

*Arknights: Endfield* (published by Gryphline/Tencent) is a visually demanding game that uses **ACE (Anti-Cheat Expert)** — a rebrand of Tencent's TenProtect anti-cheat system. The game also incorporates **VMProtect/TenProtect** anti-tamper protection in its `EndfieldBase.dll` component.

**The core challenge:** CodeWeavers officially rated Endfield *"Installs, Will Not Run"* on macOS, and the community consensus was that CrossOver + Endfield was impossible. The game simply would not launch — the launcher would render a single frame and then the application would be force-quit by the anti-cheat system.

### Technical Barriers

Three independent layers blocked the game from running:

| Layer | Component | Problem |
|-------|-----------|---------|
| **1. Protector** | `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") | Exception-based obfuscation and anti-tamper code that failed under Rosetta 2 translation |
| **2. Anti-Cheat** | ACE (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | Kernel driver compatibility, environment detection, timing checks |
| **3. Graphics** | Unity IL2CPP renderer | DirectX 11/Vulkan to Metal translation pipeline |

---

## The Solution

### Key Discovery: Two Novel Rosetta 2 Bug Fixes

The breakthrough came from identifying and fixing two previously unknown bugs in how Apple's **Rosetta 2** translates x86_64 instructions to ARM64:

#### Bug 1: Rosetta Faults on Multi-Byte NOPs (`0F 1F`)

VMProtect emits multi-byte `0F 1F` NOP instructions pervasively (23,227+ per launch). Under Rosetta 2, these valid x86 NOPs erroneously raised illegal-instruction faults, triggering an infinite SEH recursive fault loop and stack overflow.

**The fix:** Added a `case 0x1F` to Wine's `handle_cet_nop` handler in `signal_x86_64.c` that decodes the multi-byte NOP length and advances `RIP` past it.

```c
// In dlls/ntdll/unix/signal_x86_64.c, segv_handler
case 0x1F:  // 0F 1F multi-byte NOP
    // Decode modrm + optional SIB + displacement
    // Advance RIP past the NOP (zero side effects)
    break;
```text

#### Bug 2: Rosetta Mis-Classifies Privileged Instructions

The ACE kernel driver reads `mov rbx, cr3` (CR3 is a ring-0-only control register) as an anti-VM probe. On Linux, this causes a General Protection Fault (`#GP`) → Wine reports `EXCEPTION_PRIV_INSTRUCTION`, which ACE expects. Under Rosetta 2, it arrived as an invalid-opcode fault → Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with "driver error 13."

**The fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

### dw-proton Anti-Cheat Port

The Linux **dw-proton (Dawn Winery)** project had already solved ACE execution on Linux. This project ported those patches to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** Implemented/stubbed kernel functions ACE's driver calls — `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, and others.

2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** Intercepted `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`, returning a naked `int3` stub instead of Wine's real dispatcher addresses. This defeats the tpshell/ACE dispatcher-hook probe.

3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** Reimplemented relative waits using `QueryPerformanceCounter` + busy-select to satisfy ACE's timing-sensitive checks.

### Surgical Module Swap

Rather than rebuilding the entire CrossOver application, the solution surgically swaps only **three core modules** into a copy of CrossOver:

| Module | Contains |
|--------|----------|
| `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Critical `LC_RPATH` Fix

A subtle but crucial fix: the swapped `ntdll.so` needed CrossOver's `@loader_path/../../../lib64` rpath so that `cxcompatdb.so` (which applies the D3DMetal graphics backend) could load its `libgnutls.30.dylib` dependency. Without this, every process silently failed to apply the graphics backend.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so
```bash

---

## Project History Timeline

### Research Phase (2026-07-14)

The project began as an investigation to determine whether running Endfield on macOS was even theoretically possible. Key activities:

- **Milestone 0 — Environment inventory:** Confirmed CrossOver 26.3 bundles x86_64 Wine under Rosetta 2, satisfying the `#ifdef __x86_64__` guard required for the dw-proton int3 hack.
- **Milestone 1 — Failure signature capture:** Captured the actual failure on stock CrossOver using `CX_LOG` + `--wait-children`. Discovered the protector exception loop (`0x6CD268` execute-fault → collided unwind → stack overflow) as the blocker.
- **Milestone 1b — Launcher path confirmation:** Verified the same failure occurs through the official Gryphline launcher, not just direct `Endfield.exe` launches.
- **Milestone 3 — Linux baseline:** Confirmed dw-proton makes Endfield launch on Linux, establishing the known-good patch set to port.
- **Milestone 4 — Toolchain proof:** Built a 64-bit-only CrossOver Wine with the standard toolchain, proving the build/swap/sign pipeline works.

### Implementation Phase (2026-07-14 to 2026-07-16)

- **Stage 1 — Protector fault solved:** Identified the `0F 1F` NOP root cause and implemented the fix. The protector now runs, and ACE fully loads.
- **Stage 2 — dw-proton port:** Applied the int3 spoof, ntoskrnl backports, and QPC timing patches.
- **Module swap + re-seal:** Automated the deployment of patched modules into a copy of CrossOver with ad-hoc code signing.
- **Graphics regression (2026-07-16):** Discovered that a clean rebuild broke D3DMetal due to the missing `LC_RPATH` on `ntdll.so`. Fixed and verified.

### Verification Phase (2026-07-14 to 2026-09-23)

- **2026-07-14:** Endfield reaches the login screen on macOS — the first known working setup.
- **2026-07-15:** Game update resets renderer to Vulkan; confirmed DirectX 11 mode is required.
- **2026-09-23:** Verified on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 (macOS 26.5), and base M4 (16 GB, playable but memory-limited).

---

## Technical Architecture

```text
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ▼
Protector Armor (VMProtect / TenProtect)
    │  └─► Rosetta Fix 1: 0F 1F NOP-skip (signal_x86_64.c)
    │
    ▼
ACE Anti-Cheat (ACE-BASE.sys)
    │  ├─► Rosetta Fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION
    │  ├─► kernel32.dll: KiUser*Dispatcher int3 spoof
    │  ├─► ntoskrnl.exe: 17 backported kernel functions
    │  └─► ntdll.so: NtDelayExecution QPC timing
    │
    ▼
Unity Engine Renderer (DirectX 11)
    │
    ▼
Apple D3DMetal (DirectX → Metal)
    │
    ▼
Apple Silicon GPU (Metal 3 / Metal 4)
```text

---

## Performance

Tested on an **Apple M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3:

| Setting | Performance |
|---------|-------------|
| **Graphics** | Medium, 100% render scale |
| **Frame Rate** | ~60 FPS |
| **Thermals** | ~90 °C (normal for this workload) |
| **Bottleneck** | CPU + RAM bound, not GPU |

**Key performance notes:**
- MacBook Air is **OFF-LIMITS** (no active cooling)
- 16 GB Macs: playable at Low/Very Low settings, but memory is the limit
- Rosetta 2 JIT overhead + Unity IL2CPP single-threaded dispatch pegs CPU at ~100%
- Use `-force-d3d11` or the launcher's "Launch with DirectX 11"

---

## What Works

| Component | Status |
|-----------|--------|
| VMProtect/TenProtect protector (`EndfieldBase.dll`) | ✅ Passes |
| ACE anti-cheat (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | ✅ Fully passes |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads and initializes |
| Graphics via Apple D3DMetal | ✅ Renders correctly |
| Login screen | ✅ Renders |
| Gameplay (M4 Pro, 24 GB) | ✅ ~60 FPS on Medium |
| Gameplay (16 GB Macs) | ⚠️ Playable at Low settings |

**One non-fatal residual:** An ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (noted by dw-proton's maintainer as unrelated to the blocker). The game reaches login regardless.

---

## Key Files & Documentation

### User Guides

| Document | Purpose |
|----------|---------|
| [installation.md](installation.md) | Full requirements, build, deploy, bottle setup, launch |
| [graphics-performance.md](graphics-performance.md) | DirectX 11 rule, backend selection, GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac measurements |

### Solution & Research

| Document | Purpose |
|----------|---------|
| [13-working-solution.md](13-working-solution.md) | ✅ The complete working solution |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage 1 protector fault investigation |

### Engineering Reference

| Document | Purpose |
|----------|---------|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | ACE internals & Endfield specifics |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of dw-proton fix |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Building CrossOver Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Swapping modules & code-signing |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | Graphics backends & GPTK overview |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface & Wine spoofing |
| [technical.md](technical.md) | Complete technical architecture |

---

## License

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) and documentation (`docs/`) | [MIT](LICENSE) |
| Patches (`patches/`) | [LGPL-2.1-or-later](LICENSE) (Wine's license) |
| dw-proton stage 2 patches | Retain upstream authors' rights |
| Built artifacts (FineWine Patcher.app) | LGPL-2.1-or-later + Apache-2.0 (MoltenVK) |

**Scope & ethics:** This is compatibility work (the same category as Valve's Proton on Linux). It does **not** bypass anticheat, but rather adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted. No in-game advantage, no modified game logic, no DRM circumvention.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — prior art framing the Rosetta VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

> **Next:** Return to the [documentation index](README.md) or dive into the [working solution](13-working-solution.md) to understand exactly how the game was made to run.
