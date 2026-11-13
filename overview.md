# Endfield_FineWine — Overview

**Run _Arknights: Endfield_ on an Apple Silicon Mac through a custom-patched CrossOver Wine.**

Endfield_FineWine provides the compatibility patches, build scripts, and a ready-to-use patcher app needed to bring _Arknights: Endfield_ to a near-native macOS gaming experience. It is the first known working setup for this title on macOS — a platform where CodeWeavers had rated the game *"Installs, Will Not Run"* and the community consensus held that CrossOver + Endfield was impossible.

> [!IMPORTANT]
> **These patches are provided as-is.** While they allow the Endfield anti-cheat (ACE) to operate on macOS the way it does on Windows, it is your choice to use this tool, and you take on the associated risks. Running the game in an unsupported configuration may violate its Terms of Service. See the [LICENSE](LICENSE) and the [scope & ethics](#scope--ethics) section below.

---

## What This Project Does

_Aknights: Endfield_ was blocked on macOS by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation** (Unity IL2CPP rendering via DirectX → Metal)

Endfield_FineWine solves all three by combining:

- **Two novel Rosetta 2 CPU bug fixes** — skipping multi-byte `0F 1F` NOP exception loops and correcting privileged `mov cr3` opcode classification.
- **A port of the Linux dw-proton anti-cheat patches** — `ntoskrnl.exe` kernel backports, a `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
- **Surgical module swapping** — only three Wine modules are replaced inside CrossOver, keeping all proprietary CodeWeavers components intact.
- **Graphics translation tuning** — DXMT (`-force-d3d11`) as the recommended D3D11→Metal path, with optional GPTK4/D3DMetal.

> [!NOTE]
> This project does **NOT** bypass anti-cheat. It adjusts the CrossOver environment so that Endfield's anti-cheat services run uninterrupted — the same category of compatibility work as Valve's Proton on Linux. There is no in-game advantage, no modified game logic, and no DRM circumvention.

---

## Project Status

| | |
|---|---|
| **Status** | ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3), M3 / macOS 26.5, and base M4 (16 GB, playable but memory-limited) |
| **Reference performance** | **~120 FPS on Max settings** (M4 Pro, DXMT + `-force-d3d11`, ~8–12 GB RAM) |
| **Latest release** | See the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) for the newest patcher build |
| **Project website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |

---

## Hardware at a Glance

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | [26.3](https://www.codeweavers.com/crossover), licensed |
| **RAM** | 16 GB minimum (memory is the limiting factor, not the GPU) |
| **Cooling** | An **actively cooled Mac is required** — ⚠️ **MacBook Air is off-limits** (no fan → severe thermal throttling) |

➜ See **[Performance](performance.md)** for per-chip FPS targets, thermal behaviour, and optimisation tips.

---

## Getting Started

There are two supported paths. Choose based on your comfort level.

### Option A — Using the Patcher.app (recommended for most users)

The simplest route. Download the latest patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), then:

1. Select your licensed CrossOver 26.3 install on the main page.
2. Click **Automated Setup…** — it creates the patched copy, optionally installs Apple's GPTK4/D3DMetal 4, creates the bottle, and launches the Gryphline installer.
3. Once installed, start the game from the Gryphline launcher with **Launch with DirectX 11**.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps every launcher with the bundle identifier of the app that created it — a bottle made in stock CrossOver keeps opening stock CrossOver.

➜ Full walkthrough: **[Installation & Setup](installation.md)**

### Option B — Manual Build and Installation

For users who prefer an auditable, from-source workflow:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle

# …then install the Gryphline launcher via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT stock CrossOver
```yaml

➜ Full requirements and step-by-step: **[Installation & Setup](installation.md)**

---

## Choosing a Graphics Backend

The recommended configuration for best performance and lowest memory usage:

| Setting | Value |
|---|---|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch flag** | `-force-d3d11` (or select "Launch with DirectX 11" in the launcher) |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix |
| **GPTK4** | Optional — upgrades the separate D3DMetal backend, not DXMT |

> [!WARNING]
> **DirectX 12 does not work** under CrossOver (`vkd3d` cannot compile the game's DXIL shaders → white screen). Always launch with DirectX 11 or Vulkan. A game update can reset the renderer to DX12 — if the white screen returns, re-select DirectX 11.

➜ Backend comparison, Vulkan/MoltenVK notes, and GPTK4 install: **[Graphics & Performance](graphics-performance.md)**

---

## Documentation Map

The wiki is organised into user guides, technical deep-dives, and research archives.

### User Guides — start here to get the game running

| Page | What it covers |
|---|---|
| **[Installation & Setup](installation.md)** | Requirements, building the patched Wine, deploying into CrossOver, creating the bottle, installing and running the game, debug logging. |
| **[Graphics & Performance](graphics-performance.md)** | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), Vulkan/MoltenVK, and the optional GPTK4 upgrade. |
| **[Performance](performance.md)** | Measured FPS, thermals, memory behaviour, and per-chip tuning. |
| **[Troubleshooting](troubleshooting.md)** | Common failures and fixes (damaged bundle, white screen, error 1114, ACE errors, …). |
| **[NotProton (Steam)](notproton.md)** | Running Endfield through Steam on macOS using NotProton and the FineWine-patched CrossOver. |

### Technical Deep-Dive — how it works under the hood

| Page | What it covers |
|---|---|
| **[Technical Architecture](technical.md)** | The Rosetta 2 bug fixes, the dw-proton anti-cheat port, the surgical module swap, and the graphics translation pipeline. |
| **[Working Solution](../docs/project-information/13-working-solution.md)** | The complete story of how the fix was found, the full patch set, and post-launch lessons. |
| **[ACE-CORE Regression](../docs/project-information/14-ace-core-regression.md)** | The late-2026 `ACE-CORE*.sys` driver analysis and fix. |

### Project Information & Research Archives

The [`docs/project-information/`](../docs/project-information/README.md) folder holds the full engineering write-up: milestone reports, subsystem research (ACE internals, dw-proton patches, CrossOver architecture, Rosetta spoofing), the risk register, and the implementation roadmap. The [`mod-injection/`](../mod-injection/README.md) sub-package covers EFMI/XXMI modding research.

---

## How It Works (One-Paragraph Summary)

Endfield_FineWine builds a minimal 64-bit-only Wine from CrossOver 26.3's source, applies two novel Rosetta 2 signal-handling fixes plus a port of the Linux dw-proton anti-cheat patches, and swaps **only three modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver — leaving all proprietary CodeWeavers graphics, audio, and window-management components untouched. An `LC_RPATH` correction lets `cxcompatdb.so` load so the D3DMetal/DXMT backend initialises. The result: the VMProtect protector runs, ACE initialises and passes, and the game renders through Apple's Metal API. ➜ **[Technical Architecture](technical.md)**

---

## Scope & Ethics

- **Own the game.** This is compatibility work — the same category as Valve's Proton on Linux.
- **No in-game advantage, no modified game logic, no DRM circumvention.**
- Running the game in an unsupported configuration **may violate its Terms of Service**; that risk is yours.
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- This repository does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Licensing

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE).
- **Patches (`patches/`):** modifications to **Wine**, so they remain **LGPL-2.1-or-later** (Wine's license). The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](../patches/README.md).
- Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](../patcher-app/README.md) for the corresponding-source offer.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0).
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## Quick Links

| | |
|---|---|
| **Latest release** | [github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **Project website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **Source repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Troubleshooting** | [troubleshooting.md](troubleshooting.md) |
| **Full docs index** | [docs/project-information/README.md](../docs/project-information/README.md) |
