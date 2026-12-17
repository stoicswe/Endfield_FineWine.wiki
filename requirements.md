# FineWine — Requirements

## Overview

FineWine consists of two projects that enable running Windows games on Apple Silicon Macs:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime. Requires macOS 26 or newer, no CrossOver or Rosetta 2.
- **FineWine Patcher** — patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run. Requires macOS 15 or newer, CrossOver 26.3, and Rosetta 2.

This page consolidates all system, software, and game requirements for both paths.

---

## 1. System Requirements

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **Mac** | Apple Silicon (M-series). Intel-based Macs are not supported. | Apple Silicon (M-series). Intel-based Macs are not supported. |
| **macOS** | 26 or newer | 15 (Sequoia) or newer |
| **Rosetta 2** | Not required (x64 code runs through FEX) | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk space** | ~5 GB for the build tree | About 5 GB for the build tree |
| **Time** | Build takes ~10 minutes on M4 with 10 cores | Build takes ~10 minutes on M4 with 10 cores |

> [!TIP]
> The [FineWine Patcher.app](../patcher-app/README.md) provides a GUI for the entire fresh install, covering steps 1–4 without needing the command line.

---

## 2. Software Requirements

### FineWine (standalone)

| Component | Requirement | Notes |
|---|---|---|
| **FineWine app** | Download the newest zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip, and move `FineWine.app` to `/Applications`. | The app lives in the menu bar; its main window opens from there. |
| **Wine runtime** | Built from this repository; included with the app. | No CrossOver or Rosetta 2 needed. |
| **Games tested** | Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox | See [finewine-app/README.md](../finewine-app/README.md) for full list and compatibility. |

### FineWine Patcher

| Component | Requirement | Notes |
|---|---|---|
| **CrossOver** | **26.3** specifically: the swapped modules must match its Wine ABI. A licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). | The patched app is `/Applications/CrossOver_Endfield_Patch.app`. The original `CrossOver.app` is never modified. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` | The patched Wine is x86_64; Rosetta 2 translates it to Apple Silicon. |
| **Xcode Command Line Tools** | `xcode-select --install` | Needed for build dependencies. |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | Required for build dependencies (`bison`, `mingw-w64`, `pkgconf`, `ccache`). |
| **The game** | A licensed copy of Arknights: Endfield, installed through the Gryphline launcher into a CrossOver bottle. | See [installation.md](../installation.md) for full setup steps. |
| **GPTK4 (optional)** | Apple's Game Porting Toolkit 4 upgrades the D3DMetal backend only (DXMT doesn't use it). See [graphics-performance.md](../graphics-performance.md#installing-gptk4-optional). | Not bundled; you must download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). |

> [!TIP]
> Don't want developer tools? The [FineWine Patcher.app](../patcher-app/README.md) does steps 1–4 from a GUI with pre-built modules. Its **Automated Setup…** button covers the whole fresh install.

---

## 3. Game Requirements

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **Licensed game** | A licensed copy of Arknights: Endfield (or other supported games). | A licensed copy of Arknights: Endfield is required. |
| **Gryphline launcher** | Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com). | Included in the Patcher's **Automated Setup…** step. |
| **Installation path** | Install into a FineWine prefix via **Add New → New Prefix** or **Import CrossOver Bottle…**. | Install into the patched CrossOver bottle via **Automated Setup…** or manual steps. |
| **Launcher path** | Choose **Launch with DirectX 11** from the dropdown next to Start in the Gryphline launcher. | Choose **Launch with DirectX 11** from the Gryphline launcher in the patched app. |

> [!WARNING]
> Both are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

---

## 4. Dependencies

### FineWine (standalone)

- No system-level dependencies beyond macOS 26+ and Apple Silicon.
- The app bundles its own Wine runtime and all required libraries.

### FineWine Patcher

| Dependency | How to install | Notes |
|---|---|---|
| **Homebrew packages** | `brew install bison mingw-w64 pkgconf ccache` | Required for building CrossOver Wine from source. |
| **Xcode CLT** | `xcode-select --install` | Required for compiler and build tools. |
| **CrossOver 26.3** | Purchase and install from [codeweavers.com](https://www.codeweavers.com/crossover). | Must be licensed; the patched copy is created from it. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | One-time installation. |
| **GPTK4 (optional)** | Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). Sign in with Apple ID. | Optional; upgrades D3DMetal backend only. |

---

## 5. Path-Specific Requirements

### FineWine (standalone)

- **No CrossOver needed.** The app provides its own Wine runtime.
- **No Rosetta 2 needed.** x64 code runs through FEX (Fast Emulator for x86).
- **macOS 26+ required.** Older versions are not supported.
- **Many games supported.** Tested titles include Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, and Roblox.

### FineWine Patcher

- **CrossOver 26.3 specifically.** The patch set and module swaps are designed for this version.
- **Rosetta 2 required.** The patched Wine is x86_64 and runs under Rosetta 2.
- **ACE anti-cheat support.** The patcher includes ports of dw-proton patches for ACE.
- **GPTK4 optional.** Can upgrade D3DMetal to version 4 for potentially better performance, but not required for DXMT path.
- **Fresh install order matters.** Patch CrossOver first, then create the bottle and install the Gryphline launcher from the patched app.

---

## 6. Troubleshooting & Notes

| Issue | Resolution |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 specifically. The swap script requires matching Wine ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. An old copy macOS won't let delete is moved to Trash. |
| **ACE "driver error 13"** | Check swap paths and that you launched the *patched* app. The patched `ntdll.so` / `ntoskrnl.exe` must be loading. |
| **Bottle created in stock CrossOver keeps opening stock app** | Delete stock app's launchers from `~/Applications/CrossOver/` and recreate the bottle from `CrossOver_Endfield_Patch.app`. |
| **Game closes immediately on launch** | Check launch options in Steam contain **only** `-force-d3d11`. Remove any `%command%`, `CX_GRAPHICS_BACKEND=...`, etc. |
| **Black screen or crash on start** | Ensure launch options contain `-force-d3d11` (DirectX 12 is not supported). Check `finewine-run.log` for errors. |

> [!IMPORTANT]
> For problems that also happen outside Steam, see [troubleshooting.md](../troubleshooting.md).

---

## 7. Quick Start Checklists

### FineWine (standalone)

- [ ] Download FineWine zip from releases
- [ ] Move `FineWine.app` to `/Applications`
- [ ] Open from menu bar → **Add New** → **New Prefix**
- [ ] Choose a name and keep **FineWine Defaults** or pick a profile
- [ ] Right-click prefix → **Run Installer…** → select game installer
- [ ] Start program from list or **Make Shortcut App**

### FineWine Patcher

- [ ] Install CrossOver 26.3 (licensed)
- [ ] Install Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`
- [ ] Download FineWine Patcher from releases
- [ ] Open Patcher → **Automated Setup…**
- [ ] Choose **Gryphline installer** when prompted
- [ ] Launch game from Gryphline launcher with **Launch with DirectX 11**

---

## 8. Related Documentation

| Page | What it covers |
|---|---|
| [installation.md](../installation.md) | Full build, deploy, and launch steps for the patched CrossOver path |
| [troubleshooting.md](../troubleshooting.md) | Common failures and their fixes |
| [graphics-performance.md](../graphics-performance.md) | Choosing a renderer/back end, GPTK4 upgrade |
| [performance.md](../performance.md) | Expected FPS by Mac tier |
| [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) | Measured behaviour on 16 GB Macs |
| [notproton.md](../notproton.md) | Running through Steam with NotProton |
| [finewine-app/README.md](../finewine-app/README.md) | The standalone app: prefixes, settings, graphics back ends |
| [patcher-app/README.md](../patcher-app/README.md) | The FineWine Patcher app: menus, patching, building |

---

*Document last updated: 2026-12-10*