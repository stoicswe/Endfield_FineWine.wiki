# Endfield_FineWine — Arknights: Endfield on Apple Silicon

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)
![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)
![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)

## What This Project Is

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It enables Arknights: Endfield to run on Apple Silicon Macs by:

- Patching Wine to handle VMProtect/TenProtect anti-tamper protection
- Implementing necessary `ntoskrnl.exe` functions for ACE (Anti-Cheat Expert) compatibility
- Fixing Rosetta 2-specific issues that prevent the game from launching
- Optimizing DirectX-to-Metal translation for better graphics performance

> **Important:** This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

## Scope & Ethics

- ✅ **Compatibility work** (same category as Valve's Proton on Linux)
- ✅ **No in-game advantage**, no modified game logic, no DRM circumvention
- ✅ **Own the game** - this requires a licensed copy of Arknights: Endfield
- ⚠️ **Running in an unsupported configuration may violate its Terms of Service** - that risk is yours
- ❌ **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## Quick Start

### Using the Patcher.app (Recommended)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open the `FineWine Patcher.app`
3. Follow the on-screen instructions to patch your CrossOver installation
4. Launch the game through `CrossOver_Endfield_Patch.app` (not the stock CrossOver app)

### Manual Build and Installation

For those who prefer to build from source or need to audit the process:

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the game bottle

./scripts/create-bottle.sh

# 5. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# In the Gryphline launcher: dropdown next to Start -> "Launch with DirectX 11"

```html

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Development Tools** | Xcode Command Line Tools (`xcode-select --install`) & [Homebrew](https://brew.sh) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10-20 minutes on M-series chips (longer on older hardware) |

## What Works

- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ **ACE anti-cheat fully passes** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
- ✅ Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** (using the mature DX11→Metal path)
- ✅ **Login screen renders** - the game is playable to the point of account login

## Important Notes

- **DirectX 11 is required**: The game must be launched with `-force-d3d11` (via the launcher's "Launch with DirectX 11" option) as Vulkan and DirectX 12 renderers fail under CrossOver 26.3
- **Game updates may reset renderer**: After updates, you may need to re-select DirectX 11 in the launcher settings
- **This is not a native port**: Performance is limited by Rosetta 2 translation overhead, particularly on the CPU-bound Unity main thread
- **Memory constrained Macs**: On 16GB systems, memory (not GPU) is often the limiting factor - see [performance guide](14-performance-on-16gb-macs.md)

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license) - MIT cannot relicense them
- **Built artifacts:** Bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0)

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** - The Linux ACE/Endfield patches that form the basis of stage 2
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project - The foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** - D3DMetal technology
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** - Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083 reporters** - Prior art that framed the Rosetta VMProtect problem

## Contributing

We welcome contributions! Please see:
- [CONTRIBUTING.md](CONTRIBUTING.md) - Guidelines for contributing code and documentation
- [troubleshooting.md](troubleshooting.md) - Common issues and how to resolve them
- [installation.md](installation.md) - Detailed installation instructions

## Related Documentation

- [Installation Guide](installation.md) - Complete step-by-step instructions
- [Graphics & Performance](graphics-performance.md) - Optimizing visual quality and performance
- [Troubleshooting](troubleshooting.md) - Solving common problems
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained system guidance
- [Working Solution Details](13-working-solution.md) - Technical deep dive into how it works

---

*Last updated: September 2026*  
*For the most current information, always check the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)*

# Endfield_FineWine — Arknights: Endfield on Apple Silicon

Run **Arknights: Endfield** on an Apple Silicon Mac through a **custom-patched CrossOver Wine**. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)
![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)
![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)

## What This Project Is

Endfield_FineWine is a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It enables Arknights: Endfield to run on Apple Silicon Macs by:

- Patching Wine to handle VMProtect/TenProtect anti-tamper protection
- Implementing necessary `ntoskrnl.exe` functions for ACE (Anti-Cheat Expert) compatibility
- Fixing Rosetta 2-specific issues that prevent the game from launching
- Optimizing DirectX-to-Metal translation for better graphics performance

> **Important:** This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

## Scope & Ethics

- ✅ **Compatibility work** (same category as Valve's Proton on Linux)
- ✅ **No in-game advantage**, no modified game logic, no DRM circumvention
- ✅ **Own the game** - this requires a licensed copy of Arknights: Endfield
- ⚠️ **Running in an unsupported configuration may violate its Terms of Service** - that risk is yours
- ❌ **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## Quick Start

### Using the Patcher.app (Recommended)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open the `FineWine Patcher.app`
3. Follow the on-screen instructions to patch your CrossOver installation
4. Launch the game through `CrossOver_Endfield_Patch.app` (not the stock CrossOver app)

### Manual Build and Installation

For those who prefer to build from source or need to audit the process:

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine

./scripts/build-wine.sh all

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the game bottle

./scripts/create-bottle.sh

# 5. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# In the Gryphline launcher: dropdown next to Start -> "Launch with DirectX 11"

```html

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Development Tools** | Xcode Command Line Tools (`xcode-select --install`) & [Homebrew](https://brew.sh) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10-20 minutes on M-series chips (longer on older hardware) |

## What Works

- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ **ACE anti-cheat fully passes** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
- ✅ Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** (using the mature DX11→Metal path)
- ✅ **Login screen renders** - the game is playable to the point of account login**

## Important Notes

- **DirectX 11 is required**: The game must be launched with `-force-d3d11` (via the launcher's "Launch with DirectX 11" option) as Vulkan and DirectX 12 renderers fail under CrossOver 26.3
- **Game updates may reset renderer**: After updates, you may need to re-select DirectX 11 in the launcher settings
- **This is not a native port**: Performance is limited by Rosetta 2 translation overhead, particularly on the CPU-bound Unity main thread
- **Memory constrained Macs**: On 16GB systems, memory (not GPU) is often the limiting factor - see [performance guide](14-performance-on-16gb-macs.md)

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license) - MIT cannot relicense them
- **Built artifacts:** Bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0)

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** - The Linux ACE/Endfield patches that form the basis of stage 2
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project - The foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** - D3DMetal technology
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** - Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083 reporters** - Prior art that framed the Rosetta VMProtect problem

## Contributing

We welcome contributions! Please see:
- [CONTRIBUTING.md](CONTRIBUTING.md) - Guidelines for contributing code and documentation
- [troubleshooting.md](troubleshooting.md) - Common issues and how to resolve them
- [installation.md](installation.md) - Detailed installation instructions

## Related Documentation

- [Installation Guide](installation.md) - Complete step-by-step instructions
- [Graphics & Performance](graphics-performance.md) - Optimizing visual quality and performance
- [Troubleshooting](troubleshooting.md) - Solving common problems
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained system guidance
- [Working Solution Details](13-working-solution.md) - Technical deep dive into how it works

---

*Last updated: September 2026*  
*For the most current information, always check the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)*
