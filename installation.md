# Endfield_FineWine Installation Guide

> **Run Arknights: Endfield on Apple Silicon Macs** — This guide covers both the **FineWine standalone app** (no CrossOver required) and the **FineWine Patcher** (patches your licensed CrossOver 26.3).

---

## 📋 System Requirements

| Requirement | FineWine (Standalone) | FineWine Patcher |
|-------------|----------------------|------------------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Apple Silicon (M1/M2/M3/M4) |
| **macOS** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **Rosetta 2** | ❌ Not required | ✅ Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | ❌ Not required | ✅ **CrossOver 26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Game** | Licensed Arknights: Endfield | Licensed Arknights: Endfield |
| **Disk Space** | ~2 GB | ~5 GB (build) + CrossOver install |

> ⚠️ **MacBook Air is not recommended** — no active cooling leads to severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

---

## 🚀 Installation Methods

### Method 1: FineWine Standalone (Recommended for Most Users)

**No CrossOver license needed. Runs entirely on its own Wine runtime with FEX emulation.**

#### Quick Start (Pre-built Release)

```bash

# 1. Download the latest FineWine release

# Visit: https://github.com/stoicswe/Endfield_FineWine/releases

# Download: FineWine-<version>.zip

# 2. Unzip and install

unzip FineWine-*.zip
mv FineWine.app /Applications/

# 3. Launch from Applications or Spotlight

open /Applications/FineWine.app
```text

#### First Run Setup

1. **FineWine appears in the menu bar** — click it to open the Manager window
2. **Create a Prefix**: Click **New Prefix** → Choose profile:
  - **Standard** — general Windows apps
  - **Arknights: Endfield** — optimized for Endfield
3. **Name your prefix** (e.g., "Endfield")
4. **Install the game**:
  - Right-click the prefix → **Run Installer…**
  - Select the Gryphline launcher Windows installer (`GRYPHLINK_*.exe`)
  - The launcher installs into the prefix
5. **Launch the game**:
  - Start the Gryphline launcher from the prefix's program list
  - In the launcher, choose **Launch with DirectX 11** (dropdown next to Start)
6. **Optional — Create Mac App Shortcut**:
  - Right-click the game in the prefix → **Make Shortcut App**
  - Appears in `~/Applications/FineWine` for Finder, Launchpad, Dock

#### Import Existing CrossOver Bottle

```bash

# In FineWine Manager:

# File → Import CrossOver Bottle…

# Select a COPY of your CrossOver bottle (original unchanged)

```python

---

### Method 2: FineWine Patcher (For CrossOver 26.3 License Holders)

**Patches your licensed CrossOver 26.3 to run Endfield with ACE anti-cheat support.**

#### Quick Start (GUI App)

```bash

# 1. Install prerequisites

softwareupdate --install-rosetta --agree-to-license

# Install CrossOver 26.3 from https://www.codeweavers.com/crossover

# 2. Download FineWine Patcher

# Visit: https://github.com/stoicswe/Endfield_FineWine/releases

# Download: FineWine_Patcher-<version>.zip

# 3. Run the patcher

unzip FineWine_Patcher-*.zip
open FineWine\ Patcher.app
```text

#### Automated Setup (Recommended)

1. Open **FineWine Patcher.app**
2. Click **Automated Setup…**
3. The wizard will:
  - Create patched CrossOver at `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally install **GPTK4 / D3DMetal 4** (mount Apple's DMG when prompted)
  - Create the "Arknights Endfield" bottle in the patched app
  - Launch the Gryphline installer
4. **Start the game** from the patched CrossOver's bottle page → **Launch with DirectX 11**

#### Manual Setup (Step by Step)

```bash

# 1. Build the patched Wine

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all          # Takes 20-60 minutes

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the bottle and install the game

./scripts/create-bottle.sh           # Creates "Arknights Endfield" bottle

# 4. Install Gryphline launcher into the bottle

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe

# 5. Launch the game

open /Applications/CrossOver_Endfield_Patch.app

# In CrossOver: select bottle → Start → "Launch with DirectX 11"

```bash

---

### Method 3: Command Line Only (Advanced Users)

For CI/CD, headless servers, or scripted deployments.

```bash

# Prerequisites

xcode-select --install
brew install bison mingw-w64 meson pkg-config git

# Clone and build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Build patched Wine (64-bit only, standard toolchain)

./scripts/build-wine.sh deps       # Install build dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit build under Rosetta
./scripts/build-wine.sh build      # Compile (20-60 min)

# Deploy to CrossOver copy

./scripts/swap-into-crossover.sh   # Requires CrossOver 26.3 at /Applications/CrossOver.app

# Create bottle

./scripts/create-bottle.sh         # Or: BACKEND=dxmt MSYNC=1 ./scripts/create-bottle.sh

# Install game (download GRYPHLINK installer first)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## 🎮 Graphics Configuration

### Recommended: DXMT + DirectX 11 (Best Performance)

```bash

# The create-bottle.sh script configures this by default

# Or manually in CrossOver:

# Bottle → Advanced Settings → Graphics → Backend: DXMT

# Launch game with: -force-d3d11 (via launcher's "Launch with DirectX 11")

```text

| Backend | Launch Flag | Performance | Mods (EFMI) | Notes |
|---------|-------------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ⭐ **Best** (120 FPS on M4 Pro) | ✅ Working | **Recommended** |
| **D3DMetal** | `-force-d3d11` | Good | ✅ Working | Slower than DXMT |
| **D3DMetal** | `-force-metal` | Good | ✅ Working | Native Metal path |
| **DXVK** | `-force-d3d11` | Slow | ❌ Fails | Extra Vulkan hop |
| **DirectX 12** | (default) | ❌ Broken | ❌ N/A | White screen |

> **GPTK4 (Game Porting Toolkit 4) is highly recommended** for best performance. The Patcher's Automated Setup can install it from Apple's DMG. See [graphics-performance.md](docs/graphics-performance.md).

---

## ✅ Verification Steps

### Verify FineWine Standalone

```bash

# 1. Check FineWine is running

ps aux | grep FineWine

# 2. Verify prefix exists

ls -la ~/Library/Application\ Support/FineWine/Prefixes/

# 3. Test Wine in prefix

~/Library/Application\ Support/FineWine/Runtimes/finewine-*/bin/wine --version

# 4. Launch game and check FPS (in-game overlay or Metal HUD)

# Enable Metal HUD: FineWine menu → Tools → Metal HUD…

```bash

### Verify FineWine Patcher

```bash

# 1. Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Check patched modules exist

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Verify bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# 4. Test launch

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Expected Log Output (Success)

```bash
set_graphics_backend using dxmt as the graphics backend
msync: up and running
DXMT: D3D11 device created successfully
ACE-Base64.dll loaded
ACE-Service64.exe started
ACE-BASE.sys driver registered
unityplayer.dll initialized
Game reached login screen
```text

---

## 🔧 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **Game opens stock CrossOver, not patched** | Delete `~/Applications/CrossOver/` launchers; re-create from patched app |
| **White/black screen on launch** | Use **Launch with DirectX 11** in Gryphline launcher; game defaults to DX12 |
| **Launcher window closes immediately** | Launch via CLI: `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **"driver error 13" from ACE** | Patched modules not loading; verify swap and re-seal |
| **Out of memory / freeze on 16 GB Mac** | Close background apps; lower Texture Quality; see [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| **DLSS black screen on DXMT** | Use **TAAU** or **AMD FSR3**; stock DXMT 0.80 has NGX bug |

### Debug Logging

```bash

# Light debug (errors only, playable)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy, for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom Wine debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+ntoskrnl,+module,+loaddll,+seh" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Capture Failure Logs

```bash

# Automated capture script

./scripts/01-capture-failure.sh

# Output: ~/endfield-debug/<timestamp>/cxlog.txt

# Include this in GitHub issues

```html

---

## 📚 Related Documentation

| Document | Description |
|----------|-------------|
| [README.md](README.md) | Project overview, quick start, architecture comparison |
| [docs/installation.md](docs/installation.md) | Detailed installation, build, deploy, bottle setup |
| [docs/graphics-performance.md](docs/graphics-performance.md) | Backend comparison, GPTK4, Vulkan, performance tuning |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Comprehensive troubleshooting guide |
| [docs/performance.md](docs/performance.md) | FPS targets, thermals, swap pressure, 16 GB Mac tuning |
| [docs/technical.md](docs/technical.md) | Deep dive: Rosetta fixes, ACE patches, module swap, graphics pipeline |
| [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Memory-constrained Mac optimization |
| [patcher-app/README.md](patcher-app/README.md) | FineWine Patcher app details, building, licensing |
| [finewine-app/README.md](finewine-app/README.md) | FineWine standalone app architecture, runtime format |
| [scripts/README.md](scripts/README.md) | All build/deploy/launch scripts reference |
| [patches/README.md](patches/README.md) | Complete patch inventory and provenance |

---

## 🐛 Reporting Issues

Before opening an issue:

1. **Check existing issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
2. **Capture logs**: Run `./scripts/01-capture-failure.sh`
3. **Include**:
  - macOS version (`sw_vers`)
  - Chip (`sysctl -n machdep.cpu.brand_string`)
  - CrossOver version (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString`)
  - FineWine version (from release zip or git commit)
  - Full `cxlog.txt` from capture script

---

## ⚖️ Legal & Ethics Notice

> **Scope & ethics:** You must own the game. This is compatibility work (like Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## 🔗 Quick Links

- **Project Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **Releases**: [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **YouTube Demo**: [Watch](https://www.youtube.com/watch?v=baokvOArBKc)
- **CrossOver 26.3**: [CodeWeavers](https://www.codeweavers.com/crossover)
- **GPTK4 Download**: [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
- **Gryphline Launcher**: [endfield.gryphline.com](https://endfield.gryphline.com)

---

*Last updated: 2026 — See [CHANGELOG](CHANGELOG.md) for version history*
