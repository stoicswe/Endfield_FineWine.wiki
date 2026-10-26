# Endfield_FineWine — Overview

## Project Summary

**Endfield_FineWine** is a compatibility project that enables running **Arknights: Endfield** on Apple Silicon Macs through a **custom-patched CrossOver Wine**. The game was previously considered impossible to run on macOS — CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This project changes that.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## What This Project Does

Endfield_FineWine provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. It does **NOT** bypass anticheat, but rather adjusts the CrossOver environment to allow Endfield's anticheat services to run uninterrupted.

### Key Technical Achievements

| Component | Status |
|---|---|
| **VMProtect/TenProtect protector** (`EndfieldBase.dll`) | ✅ Fixed via Rosetta 2 NOP-skip |
| **ACE Anti-Cheat** (`ACE-BASE.sys`, `ACE-CORE*.sys`) | ✅ Passes via dw-proton port + kernel-bit fix |
| **Unity IL2CPP engine** | ✅ Loads and initializes |
| **Graphics rendering** (DX11 → D3DMetal/DXMT → Metal) | ✅ 120 FPS on Max settings |
| **Gryphline launcher** | ⚠️ Known issue (QtWebEngine crash) — workaround available |

---

## How It Works (Under the Hood)

The solution combines several technical innovations:

### 1. Two Novel Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

- **Multi-byte NOP skip (`0F 1F`):** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault. The fix decodes the instruction length and increments `RIP` past the instruction.
- **Privileged instruction classification (`mov cr3`):** ACE's kernel driver reads the `CR3` control register as an anti-VM probe. Under Rosetta 2, this generates an *invalid opcode* fault instead of `#GP`. The fix inspects the faulting opcode and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### 2. dw-proton Anti-Cheat Port

Ported from Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) project:
- **17 `ntoskrnl.exe` kernel backports** — implementations and stubs for missing NT kernel functions ACE calls
- **`KiUser*Dispatcher` int3 spoof** — returns an `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat tpshell's dispatcher hooking
- **High-resolution QPC timing loops** — replaces relative waits with `QueryPerformanceCounter` spin loops

### 3. Surgical Module Swap

Instead of compiling and replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### 4. Graphics Translation

- **DXMT** (`-force-d3d11`) — D3D11→Metal translation, ~8–12 GB RAM usage
- **D3DMetal** — DirectX→Metal directly, with DLSS via MetalFX
- **Vulkan** — via patched MoltenVK (Vulkan→Metal)

---

## Quick Start

### Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Installation Options

#### Option A: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher provides two main workflows:
- **Create Patched Copy…** — produces the patched CrossOver on its own
- **Automated Setup…** — does the whole fresh install: creates the patched copy, optionally installs GPTK4/D3DMetal, creates the bottle, and starts the installer

#### Option B: Manual Build and Installation

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# 4. Install the Gryphline launcher into the bottle via CrossOver's GUI

# 5. Run the game

./scripts/launch-endfield.sh
```html

Full instructions: **[docs/installation.md](installation.md)**

---

## Performance

> **Tested on:** Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** (no active cooling) | — |

⚠️ **MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling.

Full breakdown: **[docs/performance.md](performance.md)**

---

## Documentation Index

### User Guides — Start Here

| Doc | What it covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building the patched Wine, deploying into CrossOver, creating the bottle, installing the game, running it, debug logging |
| [graphics-performance.md](graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, settings that play well |

### How It Works

| Doc | What it covers |
|---|---|
| [13-working-solution.md](13-working-solution.md) | ✅ **The full story.** The two Rosetta fixes, the complete patch set, the deploy, and the graphics/rpath lessons learned |
| [14-ace-core-regression.md](14-ace-core-regression.md) | The Oct-2026 `ACE-CORE*.sys` regression: root cause analysis and the downstream fix |
| [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) | ⚠️ The Gryphline launcher's Chromium renderer crash — investigated, unresolved, with workaround |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` protector fault investigation |

### Engineering Reference

| Doc | What it covers |
|---|---|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, the arm64 transition, bundle layout |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |

### Research Sub-Packages

| Sub-package | What it covers |
|---|---|
| [mod-injection/README.md](mod-injection/README.md) | Modding research: how XXMI Launcher / EFMI loads mods, Wine's builtin-vs-native DLL loading, CrossOver's four D3D11 backends |

---

## Known Issues

### ⚠️ Gryphline Launcher Crash (Unresolved)

The Gryphline launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine with error `0xe0000008` (Chromium's OOM fatal). Instrumented Wine syscalls show **no failing call** — this is not a targeted patch issue.

**Workaround:** Use `scripts/launch-endfield.sh` to start the game directly (bypassing the launcher, once installed). To install/update the game, use the direct wine path:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Other Notable Gotchas

- **DirectX 12 is not supported** — always use `-force-d3d11` or select "Launch with DirectX 11" in the launcher
- **A game update can reset the renderer back to DirectX 12** — re-select DirectX 11 after updates
- **MacBook Air is OFF-LIMITS** — no active cooling causes thermal throttling
- **16 GB Macs** — playable at Low/Medium settings, but memory is the limit

Full troubleshooting: **[docs/troubleshooting.md](troubleshooting.md)**

---

## NotProton Integration

Endfield_FineWine integrates with [NotProton](https://github.com/NotProtonNot/NotProton), enabling Steam Play on macOS:

```bash
./scripts/notproton-register.sh
```bash

This exposes the FineWine-patched CrossOver as a dedicated compatibility tool inside Steam (`CrossOver 26.3 - Endfield FineWine - Rosetta`), while keeping the standalone workflow 100% intact.

Full guide: **[docs/notproton.md](notproton.md)**

---

## License

| Component | License |
|---|---|
| **Original project tooling, scripts, documentation, and patcher UI** | [GNU GPL-3.0-or-later](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license) |
| **`stage2-dwproton/` patches** | Retain upstream dw-proton authors' rights |
| **Built artifacts** (patcher app) | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) |

This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. You bring your own licensed copies of each.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

> **⚠️ Disclaimer:** These patches for Crossover are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
