# Requirements — Endfield_FineWine

## Overview

This page documents the hardware, software, and environmental requirements needed to run **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine compatibility layer. These requirements are based on extensive testing and real-world deployment experience.

---

## System Requirements

### Hardware

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **CPU** | Apple Silicon (M-series) | M4 Pro / M4 Max | Intel not supported |
| **Memory** | 16 GB Unified Memory | 24 GB+ | 16 GB is playable but memory-bound |
| **Storage** | 5 GB free space | 10 GB+ | For build tree and patches |
| **Graphics** | Apple Silicon GPU | Apple Silicon GPU | No discrete GPU required |
| **Thermal** | Actively cooled | Actively cooled | MacBook Air is OFF-LIMITS |

> **⚠️ MacBook Air is OFF LIMITS** – No active cooling means sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

### Operating System

- **macOS**: 15 (Sequoia) or newer
- **Tested on**: macOS 27.0, macOS 26.5
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)

---

## Software Requirements

### CrossOver

| Item | Version | Source | Notes |
|------|---------|--------|-------|
| **CrossOver** | **26.3** (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) | Must match build's Wine 11.0 ABI |
| **CrossOver Preview** | 27.0+ (optional) | Same source | May work but 26.3 is tested |

> **Critical**: Use **CrossOver 26.3** specifically. The swapped modules must match the build's Wine 11.0 ABI.

### Development Tools

| Tool | Installation | Purpose |
|------|-------------|---------|
| **Xcode Command Line Tools** | `xcode-select --install` | Required for building Wine |
| **Homebrew** | [brew.sh](https://brew.sh) | Package manager for dependencies |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Required for x86_64 Wine |

### Build Dependencies

```bash

# Required Homebrew packages

brew install bison gnutls mingw-w64 meson pkg-config

# Additional for specific builds

brew install freetype sdl2 molten-vk
```python

> **⚠️ Important**: System `bison` is often too old (2.3). Homebrew's `bison` must be first on PATH, or configure fails after hours of compilation.

---

## Game & Additional Software

### The Game

- **Arknights: Endfield** – A licensed copy
- **Installation method**: Via the Gryphline launcher inside a CrossOver bottle
- **Alternative**: Direct `Endfield.exe` launch (requires `-force-d3d11`)

### Apple's Game Porting Toolkit (Optional but Recommended)

> **GPTK4 is highly recommended** for best performance (120 FPS, ~50% RAM reduction).

**Installation steps:**
1. Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the **"Evaluation environment for Windows games 4.x"** DMG
3. Use the patcher or `swap-into-crossover.sh` with `GPTK_DIR` pointing to the DMG

**Performance impact:**
- Without GPTK4: ~16 GB RAM, lower FPS
- With GPTK4: ~8–12 GB RAM, ~120 FPS on M4 Pro

---

## Build Requirements (If Building from Source)

### Source Code

- Clone this repository: `git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine`
- **~5 GB** for the build tree

### Build Time & Resources

| Metric | Estimate | Notes |
|--------|----------|-------|
| **Build time** | 20–60 minutes | Varies by CPU core count |
| **Cold build on 3-vCPU CI** | 1.5–2.5 hours | Longer on fewer cores |
| **Memory during build** | 8–16 GB | Monitor with `top -o mem` |

### Build Commands

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

---

## Environment Variables & Configuration

### Required Environment Variables

```bash

# Set before building

export MACOSX_DEPLOYMENT_TARGET=10.14  # Avoid linker errors
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
```bash

### Bottle Configuration

The `Arknights Endfield` bottle requires these settings:

```bash

# In cxbottle.conf

"DXMT_ENABLE_NVEXT" = "1"
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "1"
```yaml

---

## Performance Considerations

### Memory Requirements

| Configuration | RAM Usage | FPS | Notes |
|--------------|-----------|-----|-------|
| **D3DMetal + GPTK4** | ~8–12 GB | ~120 FPS | Optimal |
| **DXMT + GPTK4** | ~8–12 GB | ~120 FPS | Optimal |
| **D3DMetal (no GPTK4)** | ~16 GB | Lower | Slower, more stutter |
| **16 GB Mac** | 8–12 GB | ~45–60 FPS | Medium/Low settings recommended |

### Thermal Management

- Expect **~90 °C** thermals under sustained play
- This is normal for Apple Silicon chips under this workload
- **Quit background applications** (browsers, Discord, Creative Cloud) before launching

### CPU Usage

- Expect **100% of one core** under Rosetta 2 translation
- The Unity IL2CPP main thread is extremely hot
- Performance is **CPU + RAM bound, not GPU bound**

---

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

**Solution**: Install CrossOver 26.3 specifically. The swapped modules must match the build's Wine 11.0 ABI.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution**:
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If manually edited files, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### White/blank screen after game update

**Solution**: Run the game in DirectX 11 mode:
- Use launcher\'s **Launch with DirectX 11** (dropdown next to Start)
- Or launch with `-force-d3d11` flag
- Do NOT try to fix by overwriting CrossOver's `d3d11/d3d12/dxgi.dll`

### High Resolution Mode renders white screen

**Solution**: Leave High Resolution Mode **off** (see [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

---

## Minimum System Checklist

```bash

# ✅ System requirements

- Apple Silicon Mac (not Air)
- macOS 15+ (tested on 27.0)
- Rosetta 2 installed

# ✅ Software requirements

- Licensed CrossOver 26.3
- Xcode CLT installed
- Homebrew with required packages

# ✅ Game requirements

- Licensed Arknights: Endfield
- GPTK4 DMG (highly recommended)

# ✅ Build requirements (if building)

- 5+ GB free space
- 20+ minutes build time
- 8+ GB RAM during build
```text

---

## Additional Resources

- [Installation Guide](installation.md) – Step-by-step setup
- [Technical Architecture](technical.md) – How it works under the hood
- [Performance Guide](performance.md) – Real-world performance metrics
- [Troubleshooting](troubleshooting.md) – Common issues and solutions
- [Graphics Performance](graphics-performance.md) – Backend selection and optimization

---

## License & Ethics

> ⚠️ **Important**: Running the game in an unsupported configuration may violate its Terms of Service. This risk is yours. This project is compatibility work (like Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention.

For complete licensing information, see [LICENSE](LICENSE).
