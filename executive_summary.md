# Executive Summary

> **Status:** ✅ **Project Successful** — Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine build.
>
> **Last Updated:** 2026-09-23 | **Verified On:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 16 GB (playable, memory-limited)

---

## Overview

**Endfield_FineWine** enables **Arknights: Endfield** (Gryphline/Hypergryph/Tencent) to run on Apple Silicon Macs through a custom-patched version of **CodeWeavers CrossOver Wine**. This project provides the compatibility patches, build scripts, and deployment tooling needed to bring the game to a near-native macOS gaming experience.

### What This Project Achieves

| Component | Status | Notes |
|-----------|--------|-------|
| **VMProtect/TenProtect Protector** (`EndfieldBase.dll`) | ✅ Passes | Two novel Rosetta 2 signal-handling fixes |
| **ACE Anti-Cheat** (user-mode + kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys`) | ✅ Passes | 17 `ntoskrnl.exe` backports + dispatcher spoof + QPC timing |
| **Graphics Rendering** (Unity IL2CPP, DirectX 11) | ✅ Works | DXMT + `-force-d3d11` → 120 FPS on M4 Pro |
| **Game Launch & Login** | ✅ Works | Reaches login screen and gameplay |

---

## The Problem

Arknights: Endfield uses **ACE (Anti-Cheat Expert)** — Tencent's kernel-level anti-cheat (a rebrand of TenProtect/"TP"). On macOS through CrossOver, the game was rated **"Installs, Will Not Run"** by CodeWeavers because:

1. **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) triggered an exception-handling loop under Rosetta 2
2. **ACE kernel driver** (`ACE-BASE.sys` / later `ACE-CORE*.sys`) requires Windows kernel APIs (`ntoskrnl.exe`) that Wine doesn't implement
3. **ACE user-mode components** probe the environment to detect Wine/emulation

The community consensus was that CrossOver + Endfield was impossible. This repository is the **first known working setup** with a full engineering write-up of how it was found.

---

## The Solution

The fix combines **two novel Rosetta 2 bug fixes** with a port of the Linux **dw-proton** anti-cheat patches, deployed via surgical module replacement into CrossOver.

### Two Novel Rosetta 2 Fixes (in `dlls/ntdll/unix/signal_x86_64.c`)

| Bug | Root Cause | Fix |
|-----|------------|-----|
| **Multi-byte NOP fault** | VMProtect emits `0F 1F` NOPs pervasively; Rosetta 2 erroneously raises `EXCEPTION_ILLEGAL_INSTRUCTION` on them | Decode instruction length (modrm + optional SIB + displacement) and advance `RIP` past the NOP |
| **Privileged instruction mis-classification** | ACE driver reads `CR3` (`mov rbx, cr3`) as anti-VM probe; Rosetta delivers invalid-opcode fault instead of `#GP` | Inspect faulting opcode with `is_privileged_instr()`; deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior |

> Both are general CrossOver-on-Apple-Silicon bugs affecting any VMProtect/TenProtect-protected title (cf. WineHQ Bug 45083).

### dw-proton Anti-Cheat Port (Stage 2)

Ported from the **Dawn Winery** project (the "gacha games" Proton fork that makes Endfield work on Linux):

1. **17 `ntoskrnl.exe` kernel backports** — guarded mutex primitives, process/thread metadata, token/security, bug check callbacks, memory/thread tracking
2. **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — returns `int3` stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat tpshell's dispatcher hooking probe
3. **`NtDelayExecution` via QPC timing** (`ntdll.so`) — high-resolution busy-wait for ACE's timing sensitivity

### Surgical Module Swap Architecture

Instead of rebuilding all of CrossOver, we build a **minimal 64-bit-only Wine** and swap only **three core modules**:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### Critical `LC_RPATH` Fix

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` (which configures graphics backends like D3DMetal). Our minimal build lacked the `@loader_path/../../../lib64` rpath, causing silent fallback to WineD3D. Fixed by baking the rpath into `ntdll.so` via `install_name_tool`.

---

## Graphics Pipeline

**Recommended Configuration (2026-10):**

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11→Metal translation layer)
       │ (Thin, direct DX11 → Metal API mapping)
       ▼
Metal Framework / Apple Silicon GPU
```json

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | TAAU / AMD FSR3 (stock DXMT); DLSS via MetalFX with NGX fix |
| **Mods (EFMI)** | ✅ Working |

> **GPTK4 is optional for DXMT** — it upgrades the separate D3DMetal backend only. DXMT has its own D3D11→Metal implementation.

### Measured Performance (M4 Pro, 24 GB, macOS 27.0)

| Metric | Value |
|--------|-------|
| **Max Settings FPS** | ~120 FPS (DXMT + `-force-d3d11` + TAAU) |
| **RAM Usage** | ~8–12 GB (vs ~16 GB on D3DMetal) |
| **GPU Utilization** | 55–65% |
| **CPU Bottleneck** | Unity main thread under Rosetta (~100% of 1 core) |

⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation causes severe thermal throttling.

---

## Quick Start

### Using the FineWine Patcher.app (Recommended)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — produces the patched CrossOver app
2. **Automated Setup…** — full fresh install: creates patched copy, optionally installs GPTK4, creates bottle, starts Gryphline installer

### Manual Build & Deploy

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # ~10 min on M4 Pro (deps → fetch → patch → configure → build)

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh     # → /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle & install game

./scripts/create-bottle.sh           # "Arknights Endfield" (Win11 64-bit, D3DMetal + DLSS + MSync)

# Then install Gryphline launcher via CrossOver GUI

# 4. Run the game

./scripts/launch-endfield.sh         # Starts Endfield.exe with -force-d3d11
```html

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the launcher from the patched app. CrossOver stamps launchers with the creating app's bundle ID.

---

## Project Structure

```yaml
Endfield_FineWine/
├── patches/                    # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/           # Two Rosetta 2 signal-handling fixes
│   └── stage2-dwproton/        # dw-proton ACE patches (ported)
├── scripts/                    # Build, deploy, bottle, launch, capture
│   ├── build-wine.sh           # Build patched Wine
│   ├── swap-into-crossover.sh  # Deploy into CrossOver copy
│   ├── create-bottle.sh        # Create & configure bottle
│   └── launch-endfield.sh      # Launch game with correct flags
├── patcher-app/                # FineWine Patcher.app (SwiftPM GUI)
├── docs/                       # Full documentation (this wiki)
│   ├── installation.md         # Complete installation guide
│   ├── graphics-performance.md # Backends, GPTK4, performance
│   ├── troubleshooting.md      # Common failures & fixes
│   ├── technical.md            # Deep technical architecture
│   └── project-information/    # Research phase archive
└── .github/workflows/          # CI: Wine builds, nightly, wiki gen
```text

---

## License & Ethics

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) & Documentation (`docs/`, README) | MIT |
| Patches (`patches/`) | LGPL-2.1-or-later (Wine's license) |
| `stage2-dwproton/` patches | Retain upstream dw-proton authors' rights |

**Scope:** Compatibility work only (same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention. Running in unsupported configuration may violate Terms of Service — risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [Installation Guide](installation.md) | Full requirements, build, deploy, bottle setup, launch |
| [Graphics & Performance](graphics-performance.md) | Backends (DXMT/D3DMetal/DXVK), GPTK4, upscaling, benchmarks |
| [Troubleshooting](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, launcher crash |
| [Technical Architecture](technical.md) | Deep dive: Rosetta fixes, anti-cheat port, module swap, graphics pipeline |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained Macs: settings, freeze diagnosis, Vulkan comparison |
| [ACE-CORE Regression](project-information/14-ace-core-regression.md) | Oct 2026 driver update analysis & downstream fix |
| [Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md) | Unresolved: Gryphline launcher Chromium renderer crash |

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). PRs welcome for:
- Build/deploy script improvements
- Packaging (CXPatcher-style overlay)
- Testing on more chips/macOS versions

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

---

## Links

- **Repository:** <https://github.com/stoicswe/Endfield_FineWine>
- **Releases (Patcher.app):** <https://github.com/stoicswe/Endfield_FineWine/releases>
- **CrossOver:** <https://www.codeweavers.com/crossover>
- **Game:** <https://endfield.gryphline.com>
- **Discord:** [Endfield FineWine Community](https://discord.gg/endfield-finewine) (if available)
