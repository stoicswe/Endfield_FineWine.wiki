# System Requirements

This page outlines the complete system requirements for running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine solution.

## Overview

Endfield_FineWine requires specific hardware, software, and dependencies to successfully patch and run Arknights: Endfield on macOS. All requirements must be met for the solution to work correctly.

## Hardware Requirements

| Requirement | Details |
|-------------|---------|
| **Mac Model** | Apple Silicon Mac (M-series chip only) |
| **Supported Chips** | M1, M2, M3, M4 series (including Pro, Max, and Ultra variants) |
| **Unsupported Hardware** | Intel-based Macs are **not supported** |
| **Minimum RAM** | 8 GB (16 GB recommended for playable experience) |
| **Cooling Requirement** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini) |
| **Excluded Models** | MacBook Air (any variant) - lacks active cooling and will thermal throttle severely |

> [!WARNING]
> **MacBook Air is OFF-LIMITS** - MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta 2 generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

## Software Requirements

| Requirement | Details |
|-------------|---------|
| **macOS Version** | 15 (Sequoia) or newer<br>• Tested on macOS 27.0 and 26.5<br>• Earlier versions may work but are not officially supported |
| **CrossOver Version** | **26.3** specifically<br>• Must be licensed from [CodeWeavers](https://www.codeweavers.com/crossover)<br>• The swapped modules must match the build's Wine 11.0 ABI<br>• Other versions (including 26.2, 26.4, or 27.0) are **not compatible** with this patch set |
| **Rosetta 2** | Required<br>• The patched Wine is x86_64 and requires Rosetta 2 for translation to ARM64<br>• Install via: `softwareupdate --install-rosetta --agree-to-license` |

## Development Tools

| Requirement | Details |
|-------------|---------|
| **Xcode Command Line Tools** | Required for compilation<br>• Install via: `xcode-select --install` |
| **Homebrew** | Required package manager<br>• Install from [brew.sh](https://brew.sh)<br>• Apple Silicon installation path: `/opt/homebrew` |
| **Required Homebrew Packages** | <ul><li>bison (≥3.0)</li><li>mingw-w64</li><li>meson</li><li>pkg-config</li><li>flex</li><li>gcc</li></ul> |

> [!NOTE]
> The system `bison` version on macOS is typically 2.3, which is too old. You **must** install bison ≥3.0 via Homebrew and ensure it comes before the system bison in your PATH.

## Game Requirements

| Requirement | Details |
|-------------|---------|
| **Game License** | A legally purchased copy of Arknights: Endfield |
| **Installation Method** | Must be installed via the Gryphline launcher into a CrossOver bottle |
| **Installation Location** | Default location in the bottle is recommended<br>• `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` |
| **Launcher** | Gryphline launcher must be functional in the bottle |

## Storage and Time Requirements

| Requirement | Details |
|-------------|---------|
| **Disk Space** | Approximately 5 GB for the build tree |
| **Build Time** | 20-60 minutes on modern Apple Silicon<br>• ~10 min on a 10-core M4<br>• 1.5-2.5 hours on lower-end CI runners (3 vCPU)<br>• Longer on older or less powerful Macs |
| **Temporary Space** | Additional space may be needed during the build process |

## Optional but Recommended Components

| Component | Details |
|-----------|---------|
| **Game Porting Toolkit 4 (GPTK4)** | • **Highly recommended** for best performance<br>• Provides ~120 FPS on Max settings with ~50% less RAM usage<br>• Not required for basic functionality<br>• See [graphics-performance.md](graphics-performance.md) for details<br>• Must be obtained directly from Apple (not redistributed)<br>• Requires mounting the "Evaluation environment for Windows games ..." DMG |
| **MoltenVK** | • Used for Vulkan rendering (experimental)<br>• Version 1.4.2 or newer recommended<br>• The patcher can install a patched version if needed |

## Verifying Your Setup

Before beginning the installation process, verify that your system meets all requirements:

### Check Your Mac Model

```bash

# Check if you're on Apple Silicon

uname -m

# Should return: arm64

# Get detailed chip information

sysctl -n machdep.cpu.brand_string
```bash

### Check macOS Version

```bash
sw_vers -productVersion

# Should be 15.0 or newer

```bash

### Check CrossOver Version

1. Open CrossOver
2. Go to CrossOver → About CrossOver
3. Verify version is exactly 26.3

### Check Rosetta 2 Status

```bash

# Check if Rosetta 2 is installed

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Should show: version: (null) if not installed

# After installation: version: 1.0.0

# Alternative check

sysctl -n sysctl.proc_translated

# Returns 1 when running translated code

```bash

### Check Xcode Command Line Tools

```bash
xcode-select -p

# Should return a valid path like: /Library/Developer/CommandLineTools

```bash

### Check Homebrew and Required Packages

```bash

# Check Homebrew is installed

brew --version

# Check specific packages

brew list bison mingw-w64 meson pkg-config flex

# All should be listed as installed

# Verify bison version (≥3.0 required)

bison --version

# Should show: bison (GNU Bison) 3.x

```bash

## Common Requirement Issues and Solutions

### Issue: "Your bison version is too old"

**Symptom:** Build fails with error "Your bison version is too old" after several hours of compilation
**Solution:**
```bash

# Install correct bison version

brew install bison

# Ensure Homebrew bison comes first in PATH

echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Verify

which bison  # Should return: /opt/homebrew/opt/bison/bin/bison
bison --version  # Should show 3.x
```text

### Issue: CrossOver version mismatch

**Symptom:** "CrossOver.app is version X, expected 26.3" error during patching
**Solution:**
1. Download CrossOver 26.3 directly from [CodeWeavers](https://www.codeweavers.com/crossover)
2. Do not use newer versions (26.4, 27.0, etc.) as they have different Wine ABIs
3. Keep your licensed copy updated to exactly 26.3 for this patch set

### Issue: Rosetta 2 not installed

**Symptom:** Errors about missing translation capability or inability to run x86_64 binaries
**Solution:**
```bash
softwareupdate --install-rosetta --agree-to-license

# May require administrator password

```bash

### Issue: Missing Homebrew dependencies

**Symptom:** Build fails during dependency resolution with "command not found" errors
**Solution:**
```bash

# Install all required dependencies at once

brew install bison mingw-w64 meson pkg-config flex

# For Apple Silicon Macs, also ensure you have:

brew install gcc  # If not already present
```yaml

## Performance Considerations

While not strict requirements, these factors significantly impact your experience:

| Factor | Impact | Recommendation |
|--------|--------|----------------|
| **RAM Amount** | Directly affects swap usage and stability | 16 GB minimum for playable experience; 24 GB+ recommended for max settings |
| **Thermal Solution** | Affects sustained performance | Actively cooled Mac required; ensure vents are unobstructed |
| **Background Applications** | Competes for CPU and RAM resources | Close browsers, Discord, and other heavy apps before playing |
| **Storage Type** | Affects load times and swap performance | SSD strongly recommended; Fusion Drive or HDD will cause significant stuttering |

> [!TIP]
> For the best experience on 16 GB Macs, see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for specific settings that work well within memory constraints.

## Related Documentation

- [Installation Guide](installation.md) - Complete step-by-step setup instructions
- [Graphics Performance](graphics-performance.md) - Details on graphics backends and GPTK4
- [Troubleshooting](troubleshooting.md) - Solutions for common issues
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Optimizations for memory-constrained systems
- [Technical Architecture](technical.md) - Deep dive into how the solution works under the hood

## Next Steps

Once you've verified that your system meets all requirements above, proceed to the [Installation Guide](installation.md) to begin setting up Endfield_FineWine on your Mac.

> [!IMPORTANT]
> Remember that this solution requires you to bring your own licensed copies of:
> 1. CrossOver 26.3 (from CodeWeavers)
> 2. Arknights: Endfield (from Gryphline)
> 3. Game Porting Toolkit 4 (optional, from Apple - not redistributed)
>
> The Endfield_FineWine repository only provides the patches, scripts, and documentation - it does not include or redistribute any of the above components.
```html
