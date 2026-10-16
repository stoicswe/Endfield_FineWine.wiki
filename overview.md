# Endfield_FineWine — Arknights: Endfield on Apple Silicon

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS systems through a custom-patched CrossOver Wine environment. This project solves a previously considered impossible compatibility challenge that even CodeWeavers themselves marked as "Installs, Will Not Run."

### What It Solves

- **ACE Anti-Cheat**: Endfield's anti-cheat (ACE) now runs uninterrupted on macOS
- **VMProtect/TenProtect**: The game's protection layer (`EndfieldBase.dll`) works correctly
- **Graphics**: Near-native macOS gaming experience through D3DMetal translation
- **Rosetta 2 Compatibility**: Novel fixes for Rosetta 2's exception handling quirks

### Core Technology

The solution combines:
- **Two novel Rosetta 2 signal handling fixes** for multi-byte NOP exceptions and privileged instruction classification
- **Port of dw-proton anti-cheat patches** from Linux to macOS
- **Surgical module replacement** into CrossOver's Wine
- **Optimized graphics translation** from DX11/Vulkan to Apple's D3DMetal

---

## Key Features

### ✅ What Works

- **Game Launch**: Endfield reaches the login screen and is fully playable
- **ACE Anti-Cheat**: All ACE components (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) function correctly
- **Graphics**: D3DMetal rendering with near-native performance
- **Mod Support**: Compatible with XXMI/EFMI modding frameworks
- **Performance**: Up to **120 FPS** on Max settings (M4 Pro, 24GB RAM)

### 🛠️ Technical Innovations

- **Rosetta 2 Bug Fixes**: Two novel signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`
- **ACE Kernel Backports**: 17 `ntoskrnl.exe` functions implemented/stubbed
- **Dynamic Module Swap**: Only 3 core Wine modules replaced (ntdll.so, kernel32.dll, ntoskrnl.exe)
- **RPATH Injection**: Proper dependency resolution for `cxcompatdb.so`

---

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|----------|-------------|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M4 Max |
| **macOS** | 15 (Sequoia) | 27.0 |
| **CrossOver** | 26.3 | 26.3 |
| **Game** | Licensed Arknights: Endfield | Licensed Arknights: Endfield |
| **Memory** | 16 GB | 24 GB |
| **Disk Space** | 5 GB build | 5 GB build |

> **⚠️ Important**: MacBook Air is **OFF-LIMITS** due to thermal constraints. Actively cooled MacBook Pro, Mac Studio, or Mac mini required.

---

## Quick Start

### Using the Patcher (Recommended)

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Run the patcher and follow the guided setup
3. Mount Apple's GPTK4 DMG (optional but recommended for best performance)
4. Launch the generated `Arknights Endfield.app` to start the game

### Manual Build & Installation

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine

./scripts/build-wine.sh all          # ~20-60 minutes

# Deploy into CrossOver

./scripts/swap-into-crossover.sh     # Creates CrossOver_Endfield_Patch.app

# Create the bottle

./scripts/create-bottle.sh           # "Arknights Endfield" bottle

# Launch the game

open /Applications/CrossOver_Endfield_Patch.app
```text

---

## Technical Architecture

### How It Works

```text
Arknights: Endfield.exe
       │
       ├─ VMProtect/TenProtect Armor (EndfieldBase.dll)
       │   └─ Rosetta Fix 1: Decode & skip NOP faults (0F 1F multi-byte)
       │
       ├─ ACE Anti-Cheat (ACE-BASE.sys)
       │   ├─ Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION (mov cr3)
       │   ├─ 17 ntoskrnl.exe kernel backports
       │   └─ QPC timing via NtDelayExecution
       │
       ├─ Graphics Translation
       │   └─ DirectX 11 (-force-d3d11) → DXMT → Metal
       │
       └─ Mod Loading (XXMI/EFMI)
           └─ Chain to CrossOver's D3D11 backend
```text

### Key Components

1. **Patched Wine Modules**
  - `ntdll.so`: Rosetta fixes + QPC timing
  - `kernel32.dll`: KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe`: 17 ACE kernel backports

2. **Graphics Stack**
  - **DXMT**: D3D11 → Metal translation (recommended)
  - **D3DMetal**: DirectX 11 → Metal (alternative)
  - **GPTK4**: Optional D3DMetal 4 upgrade for best performance

3. **Anti-Cheat Pipeline**
  - dw-proton ACE patches ported to macOS
  - Kernel driver emulation for ACE-CORE
  - User-mode ACE components fully functional

---

## Performance Characteristics

### Frame Rate Targets

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

### Bottleneck Analysis

- **CPU**: Completely maxed out (Rosetta 2 JIT + Unity IL2CPP)
- **Memory**: Unified memory pressure (5-6 GB GPU allocations compete with system RAM)
- **GPU**: 55-65% utilization (not the limiting factor)

### Optimization Tips

1. **Close background apps** before launching (browsers, Discord, Creative Cloud)
2. **Use DXMT + `-force-d3d11`** for best performance
3. **Enable MSync** in bottle settings
4. **Set in-game resolution** to 1080p or use 70-80% render scale if VRAM pressure occurs
5. **Keep High Resolution Mode OFF** (causes white screen)

---

## Graphics Backend Selection

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **Vulkan** | `-force-vulkan` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI injection fails |

---

## Installation & Setup

### Prerequisites

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2
```bash

### Step-by-Step Installation

1. **Clone and Build**
   ```bash
   git clone <your-fork-url> Endfield_FineWine
   cd Endfield_FineWine
   ./scripts/build-wine.sh all
```bash

2. **Deploy to CrossOver**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

3. **Create Bottle**
   ```bash
   ./scripts/create-bottle.sh
```javascript

4. **Install Game**
  - Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Log in and let the launcher download the game

5. **Run the Game**
   ```bash

# Double-click the generated launcher

   open /Applications/CrossOver_Endfield_Patch.app
   
# Or launch directly

   ./scripts/launch-endfield.sh
```text

---

## Documentation Structure

This project includes comprehensive documentation organized by topic:

### Core Documentation

- **[installation.md](installation.md)**: Complete setup guide
- **[graphics-performance.md](graphics-performance.md)**: Graphics backends and optimization
- **[troubleshooting.md](troubleshooting.md)**: Common issues and solutions
- **[technical.md](technical.md)**: Deep technical architecture

### Technical Deep Dives

- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**: Performance on memory-constrained systems
- **[13-working-solution.md](13-working-solution.md)**: How the solution works under the hood
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)**: The VMProtect/TenProtect fault investigation
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)**: The dw-proton ACE patches inventory

### Modding Support

- **[mod-injection/](mod-injection/README.md)**: XXMI Launcher / EFMI modding integration
- **[08-patcher-integration-plan.md](08-patcher-integration-plan.md)**: Mod chain support for patching tools

### Project Information

- **[00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md)**: Project overview and goals
- **[09-implementation-roadmap.md](09-implementation-roadmap.md)**: Development roadmap
- **[08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)**: Risk assessment and open questions

---

## Community & Support

### Key Resources

- **GitHub Repository**: [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases**: [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)

### Contributing

- **Pull Requests**: Welcome for improvements to scripts, documentation, and testing
- **Bug Reports**: Use GitHub Issues for reporting problems
- **Testing**: Help test on different Mac models and macOS versions

---

## License & Ethics

### Project License

- **Scripts & Documentation**: MIT License
- **Patches**: LGPL-2.1-or-later (Wine's license)
- **CrossOver**: Proprietary (licensed from CodeWeavers)

### Usage Guidelines

- This is **compatibility work** (same category as Valve's Proton on Linux)
- **No in-game advantage**, **no modified game logic**, **no DRM circumvention**
- Running in an unsupported configuration may violate the game's Terms of Service
- Risk is yours (see [LICENSE](LICENSE))

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer

---

## Getting Help

### Common Issues & Solutions

1. **"CrossOver.app is version X, expected 26.3"**
  - Install CrossOver 26.3 specifically
  - The swapped modules must match the build's Wine 11.0 ABI

2. **"CrossOver_Endfield_Patch is damaged and can't be opened"**
  - Click **Cancel** (not *Move to Trash*)
  - Re-run `./scripts/swap-into-crossover.sh` to re-seal

3. **ACE "driver error 13"**
  - Verify swap paths and that you launched the *patched* app
  - Ensure the patched `ntdll.so`/`ntoskrnl.exe` are loaded

4. **Launcher crashes on Start button**
  - Use the double-clickable `Arknights Endfield.app` launcher instead
  - The launcher crashes when started from CrossOver's bottle Start button

5. **White/blank screen**
  - Ensure game runs in DirectX 11 mode (`-force-d3d11`)
  - Check renderer settings in the launcher or game

### Debug Logging

To capture debug logs:
```bash

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine call with channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all,+module,+seh"
```bash

---

## Future Development

### Known Areas for Improvement

1. **Native ARM64 Support**: Port to native arm64 CrossOver when available
2. **GPTK4 Integration**: Better integration with Apple's Game Porting Toolkit 4
3. **Vulkan Optimization**: Improve Vulkan renderer performance
4. **Documentation**: Expand user-facing documentation

### Research Areas

1. **Mod Loading**: Full integration with XXMI/EFMI modding ecosystem
2. **Performance Optimization**: Further improvements to CPU/memory usage
3. **Compatibility**: Test on more Mac models and macOS versions

---

This overview provides a comprehensive introduction to the Endfield_FineWine project. For detailed implementation guides, technical specifications, or troubleshooting information, refer to the linked documentation pages. The project continues to evolve based on user feedback and testing results across different Apple Silicon configurations.
