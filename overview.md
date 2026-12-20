# FineWine Wiki — Overview

## Project Information

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **What it is** | Menu bar app with its own Wine runtime | Patches CrossOver 26.3 for ACE anti-cheat |
| **Games** | Many; tested include Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft and Roblox | Arknights: Endfield only |
| **Needs CrossOver** | No | Yes, 26.3 (or ARM preview), licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes, for x64 variant |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | The established way to play Endfield |
| **Details** | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

## Project Website

- **[endfield-finewine.web.app](https://endfield-finewine.web.app)**

## Quick Start

### FineWine (standalone)

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Unzip and move `FineWine.app` to `/Applications`
3. Open it — FineWine lives in the menu bar; its main window opens from there
4. Click **Add New** (**+**) → **New Prefix** and give it a name
5. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer
6. Start a program from the list or use **Make Shortcut App** to put it in `~/Applications/FineWine`

### FineWine Patcher

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it
3. Choose **Automated Setup…** — it creates the patched copy, optionally installs GPTK4/D3DMetal 4, and starts the installer
4. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**

## Performance Summary

### Patched CrossOver

- **M4 Pro (24 GB):** ~120 FPS on Max settings with DXMT + `-force-d3d11`
- **Base M1–M4 (16 GB):** ~45–60 FPS on Medium/Low
- **Memory:** DXMT uses ~8–12 GB RAM; D3DMetal uses ~16 GB

### FineWine Standalone

- x64 code under FEX runs at near-native speed
- Direct3D 11 frame of 10,000 draws: 6.0 ms as ARM64, 8.3 ms as x64
- MSync, MetalFX upscaling and Game Mode on by default

## Documentation Structure

| For | Read |
|---|---|
| Patched CrossOver: setup and problems | [installation.md](docs/installation.md), [troubleshooting.md](docs/troubleshooting.md), [graphics-performance.md](docs/graphics-performance.md) |
| Patched CrossOver: how it works | [technical.md](docs/technical.md) |
| Steam with NotProton | [notproton.md](docs/notproton.md) |
| FineWine standalone | [finewine-app/README.md](finewine-app/README.md) |
| Using another Wine build in FineWine | [finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Patches and scripts | [patches/README.md](patches/README.md), [scripts/README.md](scripts/README.md) |
| Engineering write-ups | [project-information/](project-information/README.md) |

## Key Topics Covered

### FineWine (standalone)

- Menu bar app managing Wine prefixes and programs
- Built-in Wine runtime with FEX for x64 translation
- Supports many Windows games beyond just Endfield
- No CrossOver or Rosetta 2 required

### FineWine Patcher

- Patches CrossOver 26.3 for Arknights: Endfield only
- Supports ACE anti-cheat through module swaps
- Requires licensed CrossOver and Rosetta 2
- Two paths: automated GUI setup or manual shell scripts

### Performance & Tuning

- Frame rates by Mac tier (M4 Pro: ~120 FPS; base M3: ~45–60 FPS)
- Memory considerations (unified memory pressure on 16 GB Macs)
- Recommended backends: DXMT + `-force-d3d11` for best performance
- GPTK4 optional upgrade for D3DMetal backend

### Technical Architecture

- Two Rosetta 2 signal-handling fixes (NOP skip and privileged instruction handling)
- Anti-cheat port from dw-proton (NT kernel backports, ACE-CORE support)
- Module swap into CrossOver (only changed modules)
- Graphics translation: DXMT, D3DMetal, DXVK, MoltenVK paths

### Contributing

- PRs welcome for build/deploy scripts, apps, and testing
- Two Rosetta signal fixes are general CrossOver-on-Apple-Silicon bugs
- Report to CodeWeavers (WineHQ bug 45083 is the reference)

## Additional Resources

- **Engineering notes:** [project-information/](project-information/README.md) (numbered 00–61)
- **Performance measurements:** [performance.md](performance.md), [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)
- **Graphics backends:** [graphics-performance.md](docs/graphics-performance.md)
- **Troubleshooting:** [troubleshooting.md](docs/troubleshooting.md)
- **NotProton integration:** [notproton.md](docs/notproton.md)

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

*Generated from the FineWine repository documentation. Last updated: 2026-12-10*
