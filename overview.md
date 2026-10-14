# Endfield_FineWine — Overview

## Project Status ✅

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

- **Verified on:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited)
- **Previously considered impossible:** CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible
- **First known working setup:** This repository provides the first known working configuration, plus the full engineering write-up of how it was found

## What This Project Achieves

| Component | Status |
|---|---|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ Fixed — Rosetta 2 NOP-skip + privileged-instruction fixes |
| ACE Anti-Cheat fully passes | ✅ — dw-proton stage-2 patches + Rosetta fixes |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads | ✅ |
| Graphics via Apple D3DMetal | ✅ — renders to login screen |
| Gameplay past login | ✅ — playable with DX11 + DXMT + TAAU/FSR3 |

## Project Information

- **Name:** Endfield_FineWine
- **Description:** Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
- **Project Type:** Compatibility work bringing Arknights: Endfield to macOS via patched CrossOver Wine
- **License:** Scripts and documentation: [MIT](LICENSE); Patches: [LGPL-2.1-or-later](patches/README.md)
- **Not affiliated with:** Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## Key Features

### Compatibility Architecture

The project combines multiple layers of compatibility work:

1. **Two novel Rosetta 2 bug fixes** in Wine's signal handler:
  - Decode and skip multi-byte `0F 1F` NOP exception loops (VMProtect/TenProtect)
  - Fix privileged `mov cr3` opcode classification under Rosetta 2

2. **dw-proton anti-cheat port** (17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, QPC timing loops)

3. **Surgical module swap** — only 3 Wine modules replaced:
  - `ntdll.so` (Rosetta signal fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (17 backported NT kernel functions)

4. **Graphics translation** — DXMT (`-force-d3d11`) or D3DMetal backends

### Performance

- **M4 Pro (24 GB):** ~120 FPS on Max settings with DXMT + `-force-d3d11` + TAAU
- **M3/M4 (16 GB):** Playable at Low/Medium settings, memory is the limit not GPU
- **MacBook Air:** ❌ OFF-LIMITS (no active cooling, thermal throttling)

### Graphics Backends

| Backend | Flag | Performance | Notes |
|---|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ Best | Recommended. Full 3D, TAAU/FSR3 upscaling |
| **D3DMetal** | `-force-metal` | 🔶 Slower | Works but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | 🔶 OK | Functional, DXMT outperforms |
| **DXVK** | `-force-d3d11` | 🔴 Slow | Shader compilation stutter, EFMI fails |

### Upscaling

- **TAAU** — built-in, zero external dependencies ✅
- **AMD FSR3** — shader-based, works on any GPU ✅
- **NVIDIA DLSS** ❌ **Causes black screen** under DXMT — do not enable

## Hardware & Requirements

### Minimum

- **Mac:** Apple Silicon (M-series); Intel not supported
- **macOS:** 15 (Sequoia) or newer — tested on 27.0 / 26.5
- **Rosetta 2:** Required (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver:** **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Xcode CLT / Homebrew:** `xcode-select --install` · [brew.sh](https://brew.sh)
- **Disk / time:** ~5 GB for build tree; build ~10 min on 10-core M4

### Recommended

- **M4 Pro / M3 Pro (24 GB+):** 120 FPS on Max settings
- **GPTK4 (Game Porting Toolkit 4):** Highly recommended for 120 FPS, ~50% RAM reduction
- **Memory:** 16 GB minimum, 24 GB+ for optimal performance

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first.

### Manual Build and Installation

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # build the patched Wine

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # deploy patched modules into CrossOver

# 3. Create bottle and install game

./scripts/create-bottle.sh           # create "Arknights Endfield" bottle

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# Or use the launcher: select Arknights Endfield bottle → GRYPHLINK →

# dropdown next to Start → "Launch with DirectX 11"

```sql

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

## Technical Architecture (Under The Hood)

For the full architectural deep dive, read **[docs/technical.md](docs/technical.md)** which covers:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, QPC timing loops
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected
- **Graphics translation mechanics:** DXMT vs D3DMetal vs GPTK4
- Complete subsystem research and milestone reports in [docs/](docs/)

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** [LGPL-2.1-or-later](patches/README.md) (Wine's license)
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game.

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer
- **WineHQ Bug 45083** reporters — prior art framing the Rosetta VMProtect problem

## Contributing / Upstreaming

- The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers
- PRs to improve build/deploy scripts, packaging, and testing on more chips/macOS versions welcome
- See [CONTRIBRIBUTING.md](CONTRIBUTING.md) for details

## Related Documentation

| Document | Topic |
|---|---|
| [installation.md](installation.md) | Full build, deploy, bottle setup, launch options |
| [graphics-performance.md](graphics-performance.md) | Backend selection, GPTK4, upscaling |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac measurements |
| [technical.md](technical.md) | Full architectural deep dive |
| [13-working-solution.md](13-working-solution.md) | The complete working solution ✅ |

## Getting Help

- Capture failure logs with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh)
- Open an issue on [GitHub](https://github.com/stoicswe/Endfield_FineWine)
- Check [troubleshooting.md](troubleshooting.md) for common failure patterns
- For graphics-specific issues, see [graphics-performance.md](graphics-performance.md)

---

*This overview summarizes the key aspects of the Endfield_FineWine project. For detailed technical information, step-by-step guides, and troubleshooting, refer to the linked documentation pages above.*
