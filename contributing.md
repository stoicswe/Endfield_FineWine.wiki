# Endfield_FineWine Development Documentation

## Project Overview

Endfield_FineWine provides compatibility patches to enable Arknights: Endfield to run on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. The project focuses on solving anti-cheat and graphics translation issues to provide a near-native gaming experience.

**Key Features:**
- Patches CrossOver Wine to bypass VMProtect/TenProtect protection
- Implements ACE anti-cheat compatibility through dw-proton port
- Enables DirectX 11 → Metal translation via Apple's D3DMetal
- Provides automated build and deployment scripts
- Includes troubleshooting guidance for common issues

**Important Notes:**
- This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game
- Users must provide their own licensed copies of each component
- Running in unsupported configurations may violate the game's Terms of Service

## Development Environment Setup

### System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for the build tree |
| **Build Time** | ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on CI) |

### Initial Setup

```bash

# Install prerequisites

xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required Homebrew packages

brew install bison mingw-w64 meson pkg-config

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```html

## Project Structure

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── technical.md
│   └── 14-performance-on-16gb-macs.md
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── patcher-app/
│   ├── Sources/
│   └── README.md
├── patches/
│   ├── stage1-macos/
│   ├── stage2-dwproton/
│   └── README.md
├── mod-injection/
│   ├── README.md
│   └── 08-patcher-integration-plan.md
└── project-information/
    ├── README.md
    ├── 00-EXECUTIVE-SUMMARY.md
    ├── 01-ace-anticheat-and-endfield.md
    ├── 02-dwproton-ace-patches.md
    ├── 03-crossover-wine-architecture.md
    ├── 04-building-crossover-wine.md
    ├── 05-swapping-into-crossover.md
    ├── 06-graphics-and-gptk.md
    ├── 07-rosetta-and-windows-spoofing.md
    ├── 08-risks-unknowns-open-questions.md
    ├── 09-implementation-roadmap.md
    ├── 10-milestone-1-results.md
    ├── 11-linux-vs-macos-comparison.md
    ├── 12-stage1-protector-fault.md
    ├── 13-working-solution.md
    └── references.md
```python

## Coding Standards and Guidelines

### Language-Specific Standards

- **Shell Scripts**: Follow POSIX conventions with bash-specific features where necessary
- **Python Scripts**: PEP 8 compliant with type hints where appropriate
- **Swift** (patcher-app): Follow Swift API Design Guidelines

### Documentation Standards

- All user-facing documentation in Markdown format
- Technical documentation follows the project-information/ structure
- Code comments explain *why* rather than *what*
- README files in each directory describe the purpose of that directory

### Commit Message Convention

- Use imperative mood ("Add feature" not "Added feature")
- Reference issue numbers when applicable: `Fix memory leak in swap script (#123)`
- Keep subject line under 50 characters
- Provide detailed explanation in body when necessary

## Build and Release Processes

### Local Build Process

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for debugging

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download Wine source
./scripts/build-wine.sh apply      # Apply patches
./scripts/build-wine.sh configure  # Configure build
./scripts/build-wine.sh build      # Compile Wine
```bash

### Deployment Process

```bash

# Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# Create game bottle and install launcher

./scripts/create-bottle.sh

# Launch the game

open /Applications/CrossOver_Endfield_Patch.app

# Then use Gryphline launcher → "Launch with DirectX 11"

```text

### Release Process

Releases are managed through GitHub Releases:
1. Tag a release: `git tag vX.Y.Z && git push origin vX.Y.Z`
2. GitHub Actions automatically:
  - Builds the patched Wine
  - Creates the FineWine Patcher.app
  - Generates release notes
  - Publishes to GitHub Releases

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment:

### Workflows

1. **Build Workflow** (`.github/workflows/build.yml`)
  - Triggers on push to main and pull requests
  - Builds patched Wine for multiple macOS versions
  - Runs basic validation tests

2. **Nightly Workflow** (`.github/workflows/nightly.yml`)
  - Runs on a schedule
  - Tests latest CrossOver versions
  - Validates against newest game updates

3. **Wiki Update Workflow** (`.github/workflows/update-wiki.yml`)
  - Triggers on releases
  - Automatically generates and updates project wiki
  - Creates release notes from commit history

### CI Configuration Highlights

- Uses macOS-latest runners (Apple Silicon)
- Caches Homebrew packages and build dependencies
- Validates code-signing of patched applications
- Performs cross-platform compatibility checks
- Generates artifacts for release process

## Testing Procedures

**Note**: This project does **not** include automated test suites (`Has Tests: False`). Validation is performed through:

1. **Manual Verification**
  - Game launches successfully to login screen
  - ACE anti-cheat passes initialization
  - Graphics render correctly in DirectX 11 mode
  - Basic gameplay functionality works

2. **CI Validation**
  - Build process completes successfully
  - Patched application launches without immediate crashes
  - Basic functionality tests in CI environment

3. **User Feedback**
  - Community testing reported in Issues
  - Performance metrics shared in documentation
  - Troubleshooting based on real-world usage

## Contribution Guidelines

Contributions are welcome! Please follow these guidelines:

### How to Contribute

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Commit with clear messages: `git commit -m "Add amazing feature"`
5. Push to branch: `git push origin feature/amazing-feature`
6. Open a Pull Request

### What We're Looking For

- Improvements to build/deploy scripts
- Packaging enhancements (e.g., CXPatcher-style overlays)
- Testing on additional Apple Silicon chips/macOS versions
- Documentation improvements
- Bug fixes for reported issues

### Contribution Requirements

- All code must be original or properly licensed
- Patches to Wine must maintain LGPL-2.1-or-later compatibility
- Documentation must accompany code changes
- PRs should reference related issues when applicable

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Code Review Process

1. **Automatic Checks**
  - CI runs on all PRs
  - Code must build successfully
  - No security vulnerabilities introduced

2. **Manual Review**
  - At least one maintainer reviews the code
  - Focus on correctness, safety, and maintainability
  - Reviewers check for adherence to project goals

3. **Review Criteria**
  - Does the change solve the stated problem?
  - Is the implementation secure and stable?
  - Does it follow existing patterns in the codebase?
  - Is documentation updated appropriately?
  - Are there any licensing concerns?

4. **Merging**
  - After approval, maintainer squashes and merges
  - Release process may be triggered for significant changes
  - Contributor is credited in release notes

## Debugging and Troubleshooting

### Common Issues and Solutions

#### Setup & Deployment

| Issue | Solution |
|-------|----------|
| "CrossOver.app is version X, expected 26.3" | Install CrossOver 26.3 |
| "CrossOver_Endfield_Patch is damaged" | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| ACE "driver error 13" | Verify patched modules are loading; launch via patched app |
| GRYPHLINK not listed in bottle | Re-register shortcuts: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |

#### In-Game Graphics

| Issue | Solution |
|-------|----------|
| White/blank screen | Launch with "Launch with DirectX 11" (dropdown next to Start button) |
| Black screen after FPS/V-Sync change (Vulkan) | Kill wineserver process or upgrade to MoltenVK 1.4.2+ |
| Stretched polygons in Vulkan mode | Delete Vulkan pipeline cache: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| "missing or corrupt" unityplayer.dll (error 1114) | Restore default d3d11/d3d12/dxgi.dll and launch via Gryphline launcher |

#### General Issues

| Issue | Solution |
|-------|----------|
| Multiple game instances running | Quit all instances and restart one |
| Freeze with sound playing (16GB Mac) | Force-quit, free memory, relaunch |
| High memory usage | Close background apps; reduce texture quality |

### Debug Logging

```bash

# Light debugging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debugging (heavy impact)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all
```bash

## Links to Development Tools

### Essential Tools

- [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine)
- [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)
- [CrossOver](https://www.codeweavers.com/crossover)
- [Homebrew](https://brew.sh)
- [Apple Developer Tools](https://developer.apple.com/tools/)

### Documentation Resources

- [Installation Guide](docs/installation.md)
- [Troubleshooting Guide](docs/troubleshooting.md)
- [Performance Guide](docs/performance.md)
- [Technical Architecture](docs/technical.md)
- [Graphics Performance](docs/graphics-performance.md)

### Related Projects

- [dw-proton / Dawn Winery](https://dawn.wine/)
- [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- [MoltenVK](https://github.com/KhronosGroup/MoltenVK)
- [Code
