# Executive Summary

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, combining novel Rosetta 2 bug fixes with ports of the dw-proton anti-cheat patches.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## The Problem

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game was universally considered impossible to run. CodeWeavers' own compatibility test showed the Gryphlink launcher rendering **a single ~1 ms frame and then the app was force-quit** by ACE. CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible.

The game was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`) — anti-tamper that runs before ACE
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

---

## Key Milestones & Timeline

### Phase 1: Research & Diagnosis (2026-07)
- **Milestone 0 — Environment inventory:** Confirmed CrossOver 26.3 bundles Wine 11.0 (x86_64 under Rosetta 2), Apple Silicon M-series, macOS 26.5+
- **Milestone 1 — Capture the real failure signature:** The decisive observation. The blocker was a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`, **not** a kernel-driver wall and **not** a missing `ntoskrnl` function. This was a user-space-fixable class of problem.

### Phase 2: The Two-Stage Solution

#### Stage 1 — The Rosetta 2 NOP Fix (SOLVED)
VMProtect emits multi-byte `0F 1F` NOPs pervasively (23,000+ per launch). Rosetta 2 erroneously raises an illegal-instruction fault on them, triggering an infinite SEH recursive fault loop and stack overflow before the game even loaded.

**The fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

#### Stage 2 — The ACE Anti-Cheat Port (SOLVED)
Ported the Linux **dw-proton** anti-cheat patches to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** Guarded mutex primitives, process/session metadata, token & security, bug check callbacks, memory & thread tracking
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** tpshell hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub
3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts

### Phase 3: Deployment & Polish

- **Surgical module swap:** Instead of compiling the entire CrossOver app, only 3 core modules are swapped: `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe`
- **`LC_RPATH` fix:** `ntdll.so` needs CrossOver's `lib64` rpath so `cxcompatdb.so` can load D3DMetal correctly
- **Graphics pipeline:** DXMT (`-force-d3d11`) is the recommended backend — it's its own D3D11→Metal path, independent of GPTK4/D3DMetal
- **Performance:** 120 FPS on Max settings on M4 Pro (24 GB) using DXMT + `-force-d3d11`

### Phase 4: The ACE-CORE Regression (Oct 2026)
A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. The fix involved:
- Calling `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes
- Shipping an `lsass.exe` stub (stock CrossOver has none)
- Implementing MDL/section-view fixes for the kernel driver

---

## Technical Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```

### The Two Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler):

| Bug | Problem | Fix |
|-----|---------|-----|
| **Multi-byte NOP fault** | VMProtect emits `0F 1F` NOPs; Rosetta 2 raises illegal-instruction fault → infinite SEH loop | Decode instruction length and increment `RIP` past it |
| **Privileged instruction mis-classification** | `mov rbx, cr3` generates invalid-opcode fault instead of `#GP` under Rosetta | Inspect faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` |

These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect-protected game.

---

## Current Status

✅ **Working (2026-09-23).** Verified on:
- Apple **M4 Pro** (24 GB, macOS 27.0, CrossOver 26.3.0) — **120 FPS on Max settings**
- Apple **M3** / macOS 26.5
- Base **M4** with 16 GB (playable, memory-limited)

### What Works
- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ ACE anti-cheat fully passes — no more driver-error-13
- ✅ Unity engine loads and initializes
- ✅ Graphics via Apple D3DMetal / DXMT
- ✅ Login screen renders and gameplay is playable
- ✅ EFMI mod loading (via `proxy_d3d11` chain configuration)

### Known Limitations
- ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling — thermal throttling)
- ⚠️ **Gryphline launcher crashes** (QtWebEngine renderer `0xe0000008` — Chromium OOM under Wine). Workaround: use `scripts/launch-endfield.sh` to start the game directly
- ⚠️ **16 GB Macs:** Memory is the limit, not the GPU. Texture Quality is the main memory lever
- ⚠️ **DLSS on DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug. Use TAAU or AMD FSR3, or apply the DXMT fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)

---

## Patch Set Summary

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback |

Plus the `ace-core/` patch set (14 patches) for the late-2026 ACE-CORE driver regression.

---

## Quick Start

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine

./scripts/swap-into-crossover.sh     # 2. deploy into CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game
```

Full instructions: **[docs/installation.md](installation.md)**.

---

## Documentation Structure

### User Guides
| Doc | What it covers |
|-----|---------------|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle setup, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | DirectX-11 rule, backend selection, optional GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured behavior on memory-constrained Macs |

### Engineering Reference
| Doc | What it covers |
|-----|---------------|
| [13-working-solution.md](13-working-solution.md) | ✅ The complete working solution: Rosetta fixes, patch set, deploy, lessons learned |
| [14-ace-core-regression.md](14-ace-core-regression.md) | The ACE-CORE regression analysis and fix |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 protector fault investigation and root cause |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux vs macOS log comparison |

### Research Archive
| Doc | What it covers |
|-----|---------------|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS architecture |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Building CrossOver's Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Swapping modules into CrossOver, code-signing |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine-hiding |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risk register and contradictions |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The de-risking milestone plan |

### Mod Injection Research
| Doc | What it covers |
|-----|---------------|
| [mod-injection/README.md](mod-injection/README.md) | XXMI Launcher / EFMI mod loading research |
| [mod-injection/07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md) | How to chain mods to CrossOver's D3D11 backend |

---

## License

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches (modifications to Wine):** [LGPL-2.1-or-later](LICENSE) (Wine's license)
- The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — prior art that framed the Rosetta VMProtect problem

---

## Contributing

PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

---

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.