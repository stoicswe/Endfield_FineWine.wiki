# Endfield_FineWine — Arknights: Endfield on Apple Silicon

## Project Overview

Endfield_FineWine is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine. This project addresses the fundamental challenge that CodeWeavers previously marked as *"Installs, Will Not Run"* for this title.

### What This Project Does

This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. It combines:

- **Anti-cheat compatibility** (ACE/Endfield anti-cheat services)
- **Graphics translation** (DX11/Vulkan to Apple's D3DMetal)
- **Rosetta 2 bug fixes** (specific to Apple Silicon's x86_64 emulation)

### Key Features

- ✅ **Anti-cheat support**: ACE anti-cheat runs uninterrupted on macOS
- ✅ **Graphics optimization**: Near-native performance on Apple Silicon
- ✅ **No game modifications**: Pure compatibility work (like Valve's Proton on Linux)
- ✅ **Open source**: Scripts and documentation are MIT licensed

---

## ⚠️ Important Notice

These patches for Crossover are provided as-is. While the patches allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

[![Watch on YouTube](./docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project aims to provide the necessary compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience.

---

## Hardware Specs & Real-World Performance

### Tested Configuration

- **Apple M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E)
- **24 GB Unified Memory**
- **macOS 27.0**
- **CrossOver 26.2.0 / 26.3.0**

### Performance Results

- **120 FPS on Max settings** using **DXMT + `-force-d3d11`**
- **~8–12 GB RAM usage**
- **CPU + RAM bound**, not GPU limited
- **~90 °C thermals** (normal for this workload)

> **⚠️ MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

### Performance by Mac Tier

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

### ⚠️ Critical Graphics Setting

**Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** first (or AMD FSR3 if you prefer its image) for upscaling.

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Releases (and nightlies) also ship **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias — which you can drop next to the patched app.

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

It also drops a **double-clickable `Arknights Endfield.app`** next to the patched CrossOver that **opens the Gryphline launcher** through the *direct* wine path — that path stays up where the CrossOver GUI's *Start* button crashes the launcher's Chromium renderer ([docs/15](project-information/15-launcher-qtwebengine-crash.md)). Use it to install/update/play. To start the game **directly** (once installed), use `scripts/launch-endfield.sh`.

### Manual Build and Installation

#### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

# …and create a double-clickable "Arknights Endfield.app" launcher

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Do NOT use NVIDIA DLSS — use TAAU or FSR3.

```html

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:
- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, **calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes**, and ships an `lsass.exe` stub (see [docs/14](project-information/14-ace-core-regression.md)).
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.
- Complete subsystem research and milestone reports in [docs/](docs/).

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing / upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Key Links

- **[Installation Guide](docs/installation.md)** — Step-by-step setup instructions
- **[Graphics Performance](docs/graphics-performance.md)** — Backend selection and optimization
- **[Troubleshooting](docs/troubleshooting.md)** — Common issues and solutions
- **[Technical Architecture](docs/technical.md)** — Deep dive into how it works
- **[Performance on 16GB Macs](docs/14-performance-on-16gb-macs.md)** — Optimization for memory-constrained systems
- **[Mod Injection](mod-injection/README.md)** — Information about modding support
- **[Project Information](project-information/README.md)** — Technical details and research notes

---

*This documentation is continuously updated. For the latest information, check the releases page and documentation.*
