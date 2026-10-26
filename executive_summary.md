# Executive Summary

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. The project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, focusing on making the game's anti-cheat and rendering systems function correctly on macOS.

> **Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
> **Releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

---

## The Problem

Arknights: Endfield was universally considered impossible to run on macOS. CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield could not work. The game was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** — anti-tamper obfuscation in `EndfieldBase.dll`
2. **ACE (Anti-Cheat Expert) Anti-Cheat** — Tencent's kernel-driver-based anti-cheat system
3. **Graphics translation pipeline** — Unity IL2CPP rendering that needed to translate through Apple's Metal API

---

## The Solution

The project combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker corrections, and surgical module replacement into CrossOver.

### Key Achievements

| Milestone | Status |
|---|---|
| VMProtect/TenProtect protector compatibility | ✅ Solved |
| ACE anti-cheat (kernel driver + user-mode) | ✅ Solved |
| Unity engine initialization | ✅ Solved |
| Graphics via Apple D3DMetal / DXMT | ✅ Solved |
| Gameplay at 120 FPS on Max settings | ✅ Verified (M4 Pro) |

### Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3:
- **120 FPS on Max settings** using DXMT + `-force-d3d11`
- ~8–12 GB RAM usage
- ⚠️ MacBook Air is OFF-LIMITS (no active cooling)

---

## How It Works — At a Glance

```text
Arknights: Endfield (x86_64 Windows binary)
    │
    ▼
CrossOver Wine (x86_64 under Rosetta 2)
    │
    ├─► ntdll.so ──────────── Rosetta signal fixes + QPC timing
    ├─► kernel32.dll ──────── KiUser*Dispatcher int3 spoof
    ├─► ntoskrnl.exe ──────── 17+ NT kernel backports for ACE
    │
    ▼
Graphics Translation
    │
    ├─► DXMT (D3D11 → Metal) ─── Recommended
    ├─► D3DMetal (DX → Metal) ─── Optional GPTK4 upgrade
    └─► MoltenVK (Vulkan → Metal) ─ Alternative
```text

### The Two Novel Rosetta 2 Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` and address bugs in how Apple's Rosetta 2 translates and raises CPU exceptions:

**Fix 1 — Multi-byte NOP (`0F 1F`) handling:**
VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault, triggering an infinite SEH recursive fault loop. The fix decodes the NOP length and advances RIP past it.

**Fix 2 — Privileged instruction classification (`mov reg, cr3`):**
ACE's kernel driver reads the `CR3` control register as an anti-VM probe. On real x86 hardware this causes a General Protection Fault (#GP) → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, it generates an invalid opcode fault instead. The fix inspects the faulting opcode and delivers the correct exception code.

---

## Quick Start

### Using the Patcher App (Recommended)

The latest release patcher is available on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Automated Setup…** does the complete fresh install:
1. Creates a patched CrossOver copy
2. Optionally installs Apple's GPTK4 / D3DMetal 4
3. Creates the game bottle (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
4. Installs the Gryphline launcher

### Manual Build

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the game bottle

./scripts/create-bottle.sh

# 4. Run the game

./scripts/launch-endfield.sh
```text

Full instructions: [docs/installation.md](installation.md)

---

## Technical Highlights

### Anti-Cheat Port (dw-proton)

The ACE anti-cheat patches from Linux's dw-proton project were ported to CrossOver's Wine 11.0:

| Component | What It Does |
|---|---|
| 17 `ntoskrnl.exe` kernel backports | Implement/stub kernel functions ACE's driver calls |
| `KiUser*Dispatcher` int3 spoof | Defeats ACE's dispatcher probe with breakpoint stubs |
| `NtDelayExecution` QPC timing | High-resolution timing loops for anti-cheat checks |
| `ace-core/` patches | Additional exports for late-2026 ACE-CORE driver |

### Graphics Translation

| Backend | Flag | Performance | Notes |
|---|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ Best (120 FPS) | Recommended; uses ~8-12 GB RAM |
| D3DMetal | `-force-d3d11` | OK | Works without GPTK4 |
| DXVK | `-force-d3d11` | Slower | Heavy shader compilation |
| DirectX 12 | N/A | ❌ Broken | `vkd3d` can't compile DXIL shaders |

---

## Project Status

**✅ Working (2026-09-23).** Verified on:
- Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0)
- M3 / macOS 26.5
- Base M4 with 16 GB (playable, memory-limited)

### Known Issues

| Issue | Status |
|---|---|
| Gryphline launcher QtWebEngine crash | ⚠️ Unresolved (workaround: use `launch-endfield.sh`) |
| ACE-CORE "Tace" bug check | ⚠️ Cosmetic — gameplay unaffected |
| DLSS on stock DXMT 0.80 | Use TAAU or FSR3 until NGX fix is included |

---

## Documentation

| Doc | What It Covers |
|---|---|
| [installation.md](installation.md) | Full requirements, build, deploy, bottle setup, launch |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4, performance tuning |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [13-working-solution.md](project-information/13-working-solution.md) | The complete engineering write-up |
| [14-ace-core-regression.md](project-information/14-ace-core-regression.md) | ACE-CORE regression analysis |
| [mod-injection/README.md](mod-injection/README.md) | XXMI/EFMI modding research |

---

## License

- **Project tooling, scripts, documentation, patcher UI:** [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`):** remain **LGPL-2.1-or-later** (Wine's license)
- **`stage2-dwproton/` patches:** originate from dw-proton (Dawn Winery), retain upstream authors' rights

This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — the foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — prior art for the Rosetta VMProtect problem

---

> **What this is:** a set of **patches** to CrossOver's Wine, plus **scripts** and **documentation** to build and deploy them. It does **NOT** bypass anticheat, but rather adjusts the crossover env to allow for Endfield's anticheat services to run uninterrupted. This is compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention.
