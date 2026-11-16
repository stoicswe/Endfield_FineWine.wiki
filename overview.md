# Endfield_FineWine — Overview

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience.

> ⚠️ **Disclaimer:** These patches for CrossOver are provided **as-is**. While they allow the Endfield anti-cheat to operate on macOS as it does on Windows, using this tool is your choice, and you take on the risks associated with it.

---

## What This Project Is

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

- **Patches by the `DW-Proton` project** are used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands to run properly on macOS.
- This project does **NOT** bypass anti-cheat. It adjusts the CrossOver environment so Endfield's anti-cheat services run uninterrupted.
- It additionally optimizes the translated calls from DX11/Vulkan to Apple's **D3DMetal**.

> **Scope & ethics:** Own the game. This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Status: First Known Working Setup

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This repository is the **first known working setup**, plus the full engineering write-up of how it was found.

| | |
|---|---|
| **Tested on** | Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 |
| **Result** | **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM |
| **Also tested** | M3 / macOS 26.5; base M4 with 16 GB (playable, memory-limited) |

---

## Requirements at a Glance

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

> [!WARNING]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

---

## Quick Start (Summary)

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

1. Download the **latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Use **Create Patched Copy…** for the patched CrossOver alone, or **Automated Setup…** for the whole fresh install (patched copy, optional GPTK4/D3DMetal 4, bottle creation, launcher install).
3. Start the game from the Gryphline launcher with **Launch with DirectX 11**.

Full step-by-step instructions, including the manual build path: **[Installation & setup](installation.md)**.

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a CrossOver copy
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app   # 4. run from the PATCHED app
```

---

## How It Works (Summary)

Endfield was blocked by three independent layers; FineWine addresses each:

1. **VMProtect/TenProtect protector layer** (`EndfieldBase.dll`) — fixed by a novel Rosetta 2 signal-handling fix that skips multi-byte `0F 1F` NOP exception loops.
2. **ACE (Anti-Cheat Expert)** — ported from Linux **dw-proton**: 17 `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
3. **Graphics translation** — DXMT (`-force-d3d11`) for D3D11→Metal, or D3DMetal/GPTK4 for the separate D3DMetal path.

Only **3 Wine modules** are swapped into CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`); everything else stays stock.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path — keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

Full architectural deep dive: **[Technical Architecture](technical.md)**.

---

## Key Compatibility Notes

- **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds).
- **A game update can reset the renderer to DirectX 12** → white screen. Re-select **Launch with DirectX 11** (or Vulkan) in the launcher.
- **Do not overwrite** CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (error 1114).

---

## Documentation Map

| Doc | What it covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, launching, debug logging |
| [technical.md](technical.md) | The two Rosetta 2 fixes, the ACE port, the module swap, the graphics pipeline |
| [graphics-performance.md](graphics-performance.md) | Backends (D3DMetal/DXMT/DXVK), the DX11 rule, the optional GPTK4 upgrade |
| [performance.md](performance.md) | Per-chip FPS targets, thermal behaviour, swap pressure, optimisation tips |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| [notproton.md](notproton.md) | Running Endfield through Steam with NotProton |
| [project-information/](project-information/README.md) | The full engineering write-up and research logs |

---

## License & Credits

- **Project tooling, scripts, documentation, patcher UI:** [GNU GPL-3.0-or-later](LICENSE).
- **Patches (`patches/`):** modifications to Wine, so they remain **LGPL-2.1-or-later**; the `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project.

Credits: [dw-proton / Dawn Winery](https://dawn.wine/) · [CodeWeavers CrossOver](https://www.codeweavers.com/crossover) & [Wine](https://www.winehq.org/) · [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/) · [Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK) · WineHQ Bug 45083 reporters.

---

## See Also

- [Installation & set-up](installation.md) — get the game running, step by step
- [Troubleshooting](troubleshooting.md) — when something goes wrong
- [Contributing / upstreaming](https://github.com/stoicswe/Endfield_FineWine) — the two Rosetta fixes are worth reporting to CodeWeavers