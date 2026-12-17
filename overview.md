# FineWine Wiki — Overview

## Project Information

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| What it is | Its own app and Wine runtime | Patches for a CrossOver you own |
| Games | Many; tested include Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft and Roblox | Arknights: Endfield only |
| Needs CrossOver | No | Yes, 26.3 (or the ARM preview), licensed |
| Needs Rosetta 2 | No (x64 code runs through FEX) | Yes, for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | The established way to play Endfield |
| Details | **[finewine-app/README.md](finewine-app/README.md)** | **[patcher-app/README.md](patcher-app/README.md)** |

## Project Overview

FineWine is an open-source project that enables running Windows games on Apple Silicon Macs. The repository holds two complementary projects that share the goal of gaming compatibility on macOS:

### FineWine (standalone)

A menu bar app with its own Wine runtime that needs no CrossOver and no Rosetta 2. It runs many Windows games beyond just Arknights: Endfield.

**Key Features:**
- Standalone menu bar application
- Built-in Wine runtime (ARM64EC with FEX)
- Supports many Windows games
- No CrossOver or Rosetta 2 required
- macOS 26 or newer

### FineWine Patcher

An app that patches a copy of your licensed CrossOver so Arknights: Endfield's protection and ACE anti-cheat run on macOS as they do on Windows.

**Key Features:**
- Patches CrossOver 26.3 for Endfield only
- Supports ACE anti-cheat
- Requires licensed CrossOver
- macOS 15 or newer

## Project Website

- **[endfield-finewine.web.app](https://endfield-finewine.web.app)**

## Documentation Structure

The documentation is organized into several key sections:

| Section | Purpose |
|---|---|
| **[finewine-app/README.md](finewine-app/README.md)** | The app: prefixes, settings, graphics backends, shortcuts, updates, building it, and the licences of everything inside it. |
| **[patcher-app/README.md](patcher-app/README.md)** | The FineWine Patcher app: what each menu does, how it patches, how to build it. |
| **[installation.md](installation.md)** | Requirements, building the patched Wine, deploying it into CrossOver (scripted and manual), the bottle, running the game, debug logging. |
| **[graphics-performance.md](graphics-performance.md)** | The DirectX 11 rule, choosing D3DMetal, DXMT or DXVK, and the optional GPTK4 upgrade. |
| **[performance.md](performance.md)** | FPS targets per chip, thermals, swap pressure and tuning. |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured behaviour on a 16 GB Mac and settings that play well. |
| **[troubleshooting.md](troubleshooting.md)** | Common failures and their fixes. |
| **[technical.md](technical.md)** | The patched CrossOver in one page: the two Rosetta 2 fixes, the anti-cheat port, the module swap, the graphics paths, DLSS. |
| **[notproton.md](notproton.md)** | Running Arknights: Endfield through Steam with NotProton. |

## Quick Start

### FineWine (standalone)

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it and move `FineWine.app` to `/Applications`.
2. Open it. FineWine lives in the menu bar; its main window opens from there.
3. Click **Add New** (**+**) in the window's toolbar and choose **New Prefix**. Give it a name, and keep **FineWine Defaults** or pick one of your own profiles.
4. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer. The programs it installs appear in the prefix's list.
5. Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock.

### FineWine Patcher

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It:
  - creates the patched copy, `/Applications/CrossOver_Endfield_Patch.app`;
  - optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself;
  - asks for the Gryphline installer, creates the bottle in the patched app and starts the installer.

## Performance

### Patched CrossOver

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3: **120 FPS on Max settings** with **DXMT + `-force-d3d11`**, about 8–12 GB of RAM. A base M1–M4 with 16 GB reaches about 45–60 FPS on Medium/Low.

### FineWine standalone

Measured layer by layer, not yet as game frame rates: on an Apple M3, x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64. MSync, automatic MetalFX upscaling and Game Mode are on by default.

## Key Features

### Graphics Backends

- **DXMT**: Direct3D 10/11 → Metal translation layer (recommended for DirectX 11)
- **D3DMetal**: Direct3D → Metal directly (GPTK-based)
- **DXVK**: Direct3D → Vulkan → MoltenVK
- **MoltenVK**: Vulkan → Metal

### Anti-Cheat Support

- Two Rosetta 2 signal-handling fixes (NOP skip and privileged instruction handling)
- ACE anti-cheat patches from dw-proton
- Module swapping into CrossOver

### Performance Tuning

- MSync (Mach semaphore sync) default for new prefixes
- Game Mode for full-screen games
- MetalFX upscaling (TAAU, FSR3, DLSS via MetalFX)
- Frame rate caps and render scale adjustments

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

## License

FineWine is provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

**Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

## Contents

- [FineWine (standalone)](#finewine-standalone)
- [FineWine Patcher](#finewine-patcher)
- [Performance](#performance)
- [Documentation](#documentation)
- [Contributing](#contributing)

## Related Documentation

- **[README.md](../README.md)** — Main README with quick starts
- **[project-information/README.md](project-information/README.md)** — Engineering write-ups in the order the work was done
- **[references.md](references.md)** — Consolidated sources for the research phase
- **[patches/README.md](../patches/README.md)** — Every patch and what it does
- **[scripts/README.md](../scripts/README.md)** — Every build, deploy, bottle, launch and test script

---

*Generated from the FineWine wiki documentation structure. For the most up-to-date information, please refer to the project's GitHub repository and releases page.*
