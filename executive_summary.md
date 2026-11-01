# Executive Summary — Project History

> **Endfield_FineWine** — The engineering story of bringing **Arknights: Endfield** to Apple Silicon macOS through a custom-patched CrossOver Wine.

---

## Project Overview

| | |
|---|---|
| **Project** | Endfield_FineWine |
| **Goal** | Run Arknights: Endfield (Unity IL2CPP, ACE anti-cheat) on Apple Silicon Macs via CrossOver |
| **Status** | ✅ **Working** — Past ACE, rendering through D3DMetal/DXMT, playable to login and gameplay |
| **Platform** | Apple Silicon (M-series), macOS 15+, CrossOver 26.3 |
| **License** | Tooling: GPL-3.0-or-later · Wine patches: LGPL-2.1-or-later (upstream Wine license) |

> ⚠️ **Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.** This is compatibility work (same category as Valve's Proton) — no in-game advantage, no modified game logic, no DRM circumvention. Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours.

---

## The Problem

**Arknights: Endfield** was rated **"Installs, Will Not Run"** by CodeWeavers. The community consensus was that CrossOver + Endfield was impossible due to:

1. **VMProtect / TenProtect ("tpshell")** protector layer (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** anti-cheat — kernel driver `ACE-BASE.sys` + user-mode components
3. **Graphics translation** — Unity IL2CPP rendering via DirectX/Vulkan on macOS Metal

On Linux, the **dw-proton** (Dawn Winery) project solved this with four Wine patches. On macOS, the same patches **did not apply cleanly** to CrossOver's `win32on64` fork, and **two novel Rosetta 2 bugs** blocked the protector before ACE even loaded.

---

## The Solution — Two Novel Discoveries

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

### 1. Rosetta faults on multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits `0F 1F` NOPs pervasively (100k+/launch). Rosetta 2 erroneously raises `EXC_BAD_INSTRUCTION` on some forms, triggering an infinite SEH recursive fault loop ("collided unwind") → stack overflow.
- **Fix:** Decode the `0F 1F` instruction length (mod/rm, SIB, displacement) and advance `RIP` past it. Zero side effects, semantically exact.

### 2. Rosetta mis-classifies privileged `mov cr3`

- **Problem:** ACE's kernel driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86/Linux this raises `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it raises *invalid opcode* → Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE failed with **"driver error 13"**.
- **Fix:** In `segv_handler`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

> **Both are general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083). Worth upstreaming to CodeWeavers.

---

## The Complete Patch Set (8 files, ~394 lines)

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **This project** | Two Rosetta fixes above |
| `dlls/kernel32/module.c` | dw-proton | `KiUser*Dispatcher` int3 spoof (defeats tpshell dispatcher probe) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC spin-loop (timing sensitivity) |
| `dlls/ntoskrnl.exe/*` (4 files) | dw-proton | 17 backported NT kernel functions ACE's driver calls |

Plus a minimal build fix (`dlls/win32u/vulkan.c`) for the 64-bit-only toolchain.

---

## Deployment Architecture — Surgical Module Swap

Instead of rebuilding all of CrossOver (proprietary components, custom Clang, graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules** into a copy of `CrossOver.app`:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

### Critical: `LC_RPATH` Fix

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` (applies `CX_GRAPHICS_BACKEND`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal build lacked the rpath → `cxcompatdb.so` silently failed → D3DMetal never initialized → `80004005` device creation failure.

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` + ad-hoc re-sign. Now every process logs `set_graphics_backend using d3dmetal as the graphics backend`.

---

## Graphics Pipeline — What Actually Works

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, 50% less RAM |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter, EFMI won't load |
| **DirectX 12** | — | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` |

**Recommended (Oct 2026):** `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` + **TAAU** or **AMD FSR3** upscaling.  
**DLSS via MetalFX** works on DXMT *only* with the NGX resource-parameter fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)); CrossOver 26.3's stock DXMT 0.80 lacks it.

> **GPTK4 is optional for DXMT.** GPTK4 upgrades the separate D3DMetal backend only; it is not loaded by DXMT.

---

## Measured Performance (M4 Pro, 24 GB, macOS 27.0)

| Metric | Value |
|---|---|
| **Max Settings FPS (DXMT)** | **~120 FPS** |
| **RAM Usage (DXMT)** | ~8–12 GB (vs ~16 GB on D3DMetal) |
| **Thermals** | ~90 °C sustained (active cooling required) |
| **Bottleneck** | CPU (Rosetta JIT + Unity main thread) + RAM, **not GPU** |

⚠️ **MacBook Air is OFF-LIMITS** — no active cooling → severe thermal throttling.

---

## The ACE-CORE Regression (Oct 2026) — Fixed

A late-2026 game update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that:
- Bug-checked at `DriverEntry` with `KeBugCheckEx 0x65636157` ("Wace")
- Required 7 new `ntoskrnl.exe` imports
- **Validated the `DriverInit` return address** — aborted if not a kernel address (bits 48–63 set)
- **Scanned for `lsass.exe`** — failed init if absent

**Fix (ported from `mary-ext/crossover-wine-endfield`):**
1. `dwproton/0004` — OR `0xFFFF800000000000` into `DriverInit` return address so ACE's kernel-address check passes
2. `macos/0007` — Add `lsass.exe` stub started from `wineboot`
3. MDL/section-view implementations (`upstream/0037,0039,0040,0042` + `dwproton/0007`) — fixed `MmMapLockedPagesSpecifyCache` returning `NULL`

Result: **Game launches and is playable.** A residual `KeBugCheckEx 0x65636154` ("Tace") fires ~1 s later from a watchdog thread waiting on unsignaled kernel events — **cosmetic only**; user-mode ACE path keeps the game running. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) for the full investigation.

---

## Milestone Timeline

| Date | Milestone |
|---|---|
| **2026-07-14** | Milestone 1: Captured real failure signature — `EndfieldBase.dll` protector loop at `0x6CD268` (not ACE) |
| **2026-07-14** | Root cause found: Rosetta rejects `0F 1F` NOP → `handle_cet_nop` extended |
| **2026-07-15** | Game reaches login screen ✅ |
| **2026-07-16** | `ntdll.so` rpath fix → D3DMetal initializes correctly |
| **2026-09** | FineWine Patcher.app (GUI) released; DXMT backend validated; 16 GB Mac testing |
| **2026-10-15** | ACE-CORE regression fixed; `lsass.exe` + `DriverInit` return-address fix deployed |

---

## Quick Start (Fresh Install)

> **Order matters:** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps launchers with the creating app's bundle ID.

### Using the Patcher.app (Recommended)

Download the latest release from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** → produces `CrossOver_Endfield_Patch.app`
2. **Automated Setup…** → full fresh install: patched copy + optional GPTK4 + bottle + Gryphline launcher
3. Run game: `scripts/launch-endfield.sh` (adds `-force-d3d11`)

### Manual Build

```bash
git clone <your-fork> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # Build patched Wine (~20-60 min)
./scripts/swap-into-crossover.sh     # Deploy to /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle (Win11, DXMT, MSync)

# Install Gryphline launcher into the bottle via the patched CrossOver GUI

./scripts/launch-endfield.sh         # Play
```text

Full requirements & steps: **[docs/installation.md](docs/installation.md)**

---

## Key Documentation

| Document | Purpose |
|---|---|
| **[docs/installation.md](docs/installation.md)** | Complete build, deploy, bottle, install, and launch guide |
| **[docs/graphics-performance.md](docs/graphics-performance.md)** | Backend selection, GPTK4, upscaling, per-chip FPS targets |
| **[docs/troubleshooting.md](docs/troubleshooting.md)** | Common failures: damaged bundle, white screen, error 1114, launcher crash |
| **[docs/technical.md](docs/technical.md)** | Full architectural deep-dive: Rosetta fixes, ACE port, module swap, graphics pipeline |
| **[docs/13-working-solution.md](docs/project-information/13-working-solution.md)** | The working solution write-up (post-success) |
| **[docs/14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md)** | Oct 2026 ACE-CORE regression analysis and fix |
| **[docs/14-performance-on-16gb-macs.md](docs/project-information/14-performance-on-16gb-macs.md)** | Memory-constrained Mac measurements and settings |

---

## Credits & Upstreaming

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta/VMProtect problem

**Upstreaming targets:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs. Report to CodeWeavers with Bug 45083 as reference.

---

## License Summary

| Component | License |
|---|---|
| Project tooling, scripts, docs, Patcher UI | **GPL-3.0-or-later** |
| Wine patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license — cannot be relicensed) |
| `stage2-dwproton/` patches | Retain upstream dw-proton authors' rights |
| Built artifacts (Patcher.app) | Bundle patched Wine modules (LGPL-2.1) + MoltenVK (Apache-2.0) — source offer in `patcher-app/README.md` |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Priority areas:
- Build/deploy script improvements
- Packaging (CXPatcher-style overlay)
- Testing on more Apple Silicon chips / macOS versions
- Upstreaming Rosetta fixes to CodeWeavers

---

## Project Links

- **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **GitHub Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases (Patcher.app):** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **YouTube Demo:** [Watch](https://www.youtube.com/watch?v=baokvOArBKc)

---

*Last updated: 2026-10-15 — Endfield_F
