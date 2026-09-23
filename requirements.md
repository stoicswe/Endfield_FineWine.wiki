# Requirements

This page covers the system requirements and prerequisites for running **Arknights: Endfield** on Apple Silicon Macs using the patched CrossOver Wine from the Endfield_FineWine project.

## Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **CPU** | Apple Silicon (M-series) | **Intel Macs are not supported** |
| **Memory** | 16 GB+ recommended | 16 GB works but is memory-constrained; see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) |
| **Storage** | ~5 GB free | For the build tree and bottle |

## Software Requirements

### macOS Version

- **macOS 15 (Sequoia) or newer** required
- Tested on macOS 27.0 and 26.5
- Earlier versions may work but are not officially supported

### Rosetta 2

Required for running x86_64 Wine binaries:
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### CrossOver

- **Version 26.2 specifically** (licensed from [codeweavers.com](https://www.codeweavers.com/crossover))
- The patched modules must match the build's Wine 11.0 ABI
- Later versions (27+) may work but require verification

### Development Tools

- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`)

### Dependencies (via Homebrew)

```bash
brew install bison mingw-w64 meson pkgconfig
brew install freetype gnutls molten-vk sdl2
```bash

**Critical**: Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure fails with "Your bison version is too old."

## Game Requirements

- A licensed copy of **Arknights: Endfield**
- Installed via the Gryphline launcher into a CrossOver bottle
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)

## Optional: GPTK4

Apple's Game Porting Toolkit 4 for best performance (see [Graphics & Performance](graphics-performance.md)):
- Requires macOS 27 (beta)
- Evaluation-only software; download from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
- CrossOver 26 bundles D3DMetal 3.0; GPTK4 adds D3DMetal 4 support

## Build Time & Resources

| Resource | Estimate |
|----------|----------|
| Disk space | ~5 GB |
| Build time | 20–60 minutes |
| Memory | 8 GB+ recommended for building |

## Quick Verification

Before building, verify your environment:

```bash

# Check macOS version

sw_vers

# Verify Rosetta 2

sysctl -n sysctl.proc_translated  # Should return 1 if running under Rosetta

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify bison version (must be ≥ 3.0)

which bison  # Should NOT be /usr/bin/bison
bison --version
```text

## Next Steps

Once requirements are met:
1. [Build the patched Wine](installation.md#1-build-the-patched-wine)
2. [Deploy into CrossOver](installation.md#2-deploy-into-crossover--scripted-recommended)
3. [Create the bottle](installation.md#4-create-the-bottle-and-install-the-game)
4. [Run the game](installation.md#5-run-the-game)

## Troubleshooting

### "CrossOver.app is version X, expected 26.2"

The swap requires a matching Wine ABI. Install CrossOver 26.2.

### Build fails with "bison version too old"

Homebrew's bison must precede the system bison on PATH:
```bash
export PATH="/opt/homebrew/bin:$PATH"
```bash

### Rosetta 2 not installed

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Insufficient disk space

The build tree requires ~5 GB. Clean up `~/Library/Caches/Homebrew` and `~/endfield-debug/` if needed.

## Related Documentation

- [Installation Guide](installation.md) — Full setup instructions
- [Graphics & Performance](graphics-performance.md) — GPTK4 and backend configuration
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Working Solution](13-working-solution.md) — The complete solution overview
