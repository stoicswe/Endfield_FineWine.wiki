# Endfield_FineWine Overview

## Project Summary

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience.

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## Quick Status

✅ **Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

---

## How It Works

The project solves three independent layers that previously made Arknights: Endfield impossible on macOS:

1. **VMProtect/TenProtect Protector Layer** (`EndfieldBase.dll`)
2. **ACE Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics Translation Pipeline** (Unity IL2CPP rendering via D3DMetal/DXMT)

### Key Technical Innovations

- **Two novel Rosetta 2 CPU bug fixes** in `signal_x86_64.c`:
  - Skipping multi-byte `0F 1F` NOP exception loops
  - Fixing privileged `mov cr3` opcode classification
- **dw-proton anti-cheat port**: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high-resolution QPC timing loops
- **Surgical module swap**: Only 3 Wine modules are swapped (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- **Graphics translation**: DXMT (`-force-d3d11`) provides D3D11→Metal translation

---

## Quick Start

### Using the Patcher (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first.

### Manual Build and Installation

#### Dependencies

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |

#### Build Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app
```text

Full requirements and detailed instructions: **[docs/installation.md](docs/installation.md)**.

---

## Performance

### Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:
- **120 FPS on Max settings** using **DXMT + `-force-d3d11`**
- ~8–12 GB RAM usage
- Performance is CPU + RAM bound, not GPU

> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals.

### Recommended Graphics Settings

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **DLSS** | ❌ Do NOT enable (causes black screen under DXMT) |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Documentation

### User Guides

| Document | Description |
|---|---|
| [installation.md](docs/installation.md) | Full requirements, building, deploying, bottle setup, installation, launch options |
| [graphics-performance.md](docs/graphics-performance.md) | DirectX-11 rule, backend selection, GPTK4 upgrade guide |
| [troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Measured performance on memory-constrained Macs |

### Technical Deep Dives

| Document | Description |
|---|---|
| [13-working-solution.md](docs/13-working-solution.md) | ✅ The complete solution: Rosetta fixes, patch set, deployment, lessons learned |
| [10-milestone-1-results.md](docs/10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](docs/12-stage1-protector-fault.md) | Stage 1 protector fault investigation and solution |
| [technical.md](docs/technical.md) | Full architectural deep dive |

### Subsystem Research

| Document | Description |
|---|---|
| [01-ace-anticheat-and-endfield.md](docs/01-ace-anticheat-and-endfield.md) | ACE anti-cheat internals and Endfield specifics |
| [02-dwproton-ace-patches.md](docs/02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [04-building-crossover-wine.md](docs/04-building-crossover-wine.md) | Building CrossOver's Wine from source |
| [06-graphics-and-gptk.md](docs/06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK overview |
| [07-rosetta-and-windows-spoofing.md](docs/07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface and Wine-hiding levers |

### Modding Research

| Document | Description |
|---|---|
| [../mod-injection/README.md](../mod-injection/README.md) | XXMI Launcher / EFMI mod loading research |
| [../mod-injection/07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md) | How to layer mods with CrossOver's Metal mapping |

---

## Project Structure

```text
Endfield_FineWine/
├── docs/                    # Documentation (this wiki)
├── patches/                 # Wine patches (LGPL-2.1-or-later)
├── scripts/                 # Build/swap/bottle/launch scripts (MIT)
├── patcher-app/             # FineWine Patcher.app GUI (SwiftPM)
├── .github/workflows/       # CI builds, nightly, wiki generator
└── mod-injection/           # Modding research (documentation only)
```text

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** Modifications to **Wine** — **LGPL-2.1-or-later** (Wine's license)
- The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights.

See [patches/README.md](patches/README.md) and [patcher-app/README.md](patcher-app/README.md) for details.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — prior art for the Rosetta VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers**. PRs to improve build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

> **Scope & Ethics:** This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
