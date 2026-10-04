# Endfield_FineWine Development Documentation

## Project Overview

Endfield_FineWine provides compatibility patches to enable **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine implementation. This project does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself—users must provide their own licensed copies.

The solution combines:
- Two novel Rosetta 2 CPU bug fixes (NOP skipping and privileged instruction handling)
- Ported dw-proton anti-cheat patches for ACE compatibility
- Surgical module swapping into CrossOver (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Graphics translation optimization via D3DMetal

## Development Environment Setup

### Prerequisites

| Requirement | Specification |
|-------------|---------------|
| **Hardware** | Apple Silicon (M-series Mac required; Intel not supported) |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Developer Tools** | Xcode Command Line Tools (`xcode-select --install`) |
| **Package Manager** | [Homebrew](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~10-60 minutes depending on hardware |

### Required Dependencies (via Homebrew)

```bash
brew install bison mingw-w64 meson pkg-config

# Optional but recommended for graphics work

brew install molten-vk
```bash

### Initial Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Verify environment

./scripts/build-wine.sh deps  # Installs Homebrew dependencies
```python

## Project Structure and Architecture

### Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # Python automation scripts
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/            # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/                     # Comprehensive documentation
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   └── [other technical docs]
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/         # Rosetta 2 fixes
│   └── stage2-dwproton/      # dw-proton anti-cheat ports
├── scripts/                  # Bash automation scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── [other utility scripts]
├── patcher-app/              # FineWine Patcher.app GUI (Swift)
└── README.md                 # Project overview and quick start
```text

### Core Components

1. **Patch Modules** (`patches/`)
  - `stage1-macos/`: Rosetta 2 signal handling fixes (NOP skipping, privileged instruction handling)
  - `stage2-dwproton/`: Ported dw-proton anti-cheat patches (ntoskrnl.exe backports, KiUser*Dispatcher spoof, QPC timing)

2. **Build Scripts** (`scripts/`)
  - `build-wine.sh`: Fetches, patches, builds Wine (64-bit-only)
  - `swap-into-crossover.sh`: Deploys patched modules into CrossOver bundle
  - `create-bottle.sh`: Creates game bottle with D3DMetal/DLSS/MSync settings
  - `launch-endfield.sh`: Launcher script with debug logging options
  - `01-capture-failure.sh`: Debug log capture utility

3. **Documentation** (`docs/`)
  - User guides: installation, troubleshooting, performance
  - Technical deep dives: architecture, graphics, Rosetta fixes
  - Research documentation: mod injection, performance measurements

4. **GUI Tool** (`patcher-app/`)
  - `FineWine Patcher.app`: Swift-based GUI for automated patching/deployment

### Technical Architecture

The solution implements a layered approach to compatibility:

```mermaid
flowchart TD
    A[Endfield.exe] --> B[VMProtect/TenProtect Protector]
    B --> C[ROSSETTA 2 FIXES]
    C --> D[ACE Anti-Cheat]
    D --> E[DW-PROTON PATCHES]
    E --> F[GRAPHICS TRANSLATION]
    F --> G[D3DMetal → Metal → Apple Silicon GPU]
    
    subgraph ROSSETTA 2 FIXES
        C1[NOP Skip (0F 1F decoding)]
        C2[Privileged Instruction Handling (mov cr3)]
    end
    
    subgraph DW-PROTON PATCHES
        E1[ntoskrnl.exe 17 backports]
        E2[KiUser*Dispatcher int3 spoof]
        E3[NtDelayExecution QPC timing]
    end
    
    subgraph GRAPHICS TRANSLATION
        F1[DirectX 11 → D3DMetal]
        F2[Optional: GPTK4 upgrade]
        F3[DLSS via MetalFX]
    end
```python

Key architectural decisions:
- **Minimal Wine build**: Only 64-bit Wine built (no win32on64 needed as game is 64-bit-only)
- **Surgical module swap**: Only 3 core modules swapped into CrossOver (ntdll.so, kernel32.dll, ntoskrnl.exe)
- **Dynamic linking fix**: `@loader_path/../../../lib64` rpath injected for D3DMetal dependency resolution
- **Graphics optimization**: Direct DX11→Metal pipeline preferred over Vulkan/DX12 paths

## Coding Standards and Guidelines

### Script Standards (Bash)

1. **Shebang**: All scripts must use `#!/usr/bin/env bash` for portability
2. **Error handling**:
  - `set -euo pipefail` for strict error handling
  - Explicit error checking for critical operations
  - Descriptive error messages with context
3. **Idempotency**: Scripts should be safe to run multiple times
4. **Logging**:
  - Informational messages to stdout
  - Errors and warnings to stderr
  - Verbose mode via environment variables (e.g., `DEBUG=1`)
5. **Security**:
  - Avoid `eval` and unquoted variable expansion
  - Validate all inputs
  - Use absolute paths where possible

### Python Script Standards (.github/scripts/)

1. **Style**: Follow PEP 8 with 100-character line limit
2. **Documentation**: Docstrings for all public functions
3. **Error handling**: Explicit exceptions with meaningful messages
4. **Dependencies**: Minimal external dependencies (standard library preferred)
5. **Testing**: While the project has no formal test suite, scripts should be manually verified

### Documentation Standards

1. **Format**: Markdown with consistent heading hierarchy
2. **Clarity**: Clear, concise language with technical precision
3. **Examples**: Code blocks with syntax highlighting where appropriate
4. **Links**: Relative links for internal documentation, absolute for external
5. **Maintenance**: Documentation updated alongside code changes

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and documentation updates:

### Workflows

1. **Build** (`.github/workflows/build.yml`)
  - Triggers: Push to main, pull requests
  - Jobs:
    - Dependency installation (Homebrew)
    - Wine source fetching
    - Patch application
    - 64-bit Wine build
    - Artifact storage (build logs, patch verification)

2. **Nightly** (`.github/workflows/nightly.yml`)
  - Triggers: Daily schedule
  - Jobs:
    - Fresh build from latest source
    - Performance benchmarking (when hardware available)
    - Regression testing against known-good configurations

3. **Wiki Update** (`.github/workflows/update-wiki.yml`)
  - Triggers: Push to main branch
  - Jobs:
    - Markdown to wiki conversion via `generate-wiki.py`
    - Automatic GitHub wiki updates
    - Release notes generation via `generate-release-notes.py`

### Pipeline Characteristics

- **No unit/integration tests**: As specified in project information (`Has Tests: False`)
- **Focus on build verification**: Ensures patches apply cleanly and Wine builds successfully
- **Manual validation required**: Actual game testing must be performed by users
- **Resource constraints**: Limited by GitHub Actions macOS runner capabilities
- **Artifacts**: Build logs and verification reports stored as workflow artifacts

## Contribution Guidelines

### Reporting Issues

1. **Check existing issues**: Search before submitting new issues
2. **Include environment details**:
  - Mac model and chip (e.g., M4 Pro)
  - macOS version
  - CrossOver version
  - Relevant logs (see [Debug Logging](#debug-logging))
3. **Reproduction steps**: Clear, minimal steps to reproduce the issue
4. **Expected vs actual behavior**: Specific description of the problem

### Submitting Changes

1. **Fork the repository**: Create your own fork for development
2. **Create a feature branch**: `git checkout -b feature/descriptive-name`
3. **Make changes**: Follow coding standards above
4. **Test locally**: Verify changes work as expected
5. **Submit pull request**:
  - Clear title and description
  - Reference related issues
  - Include before/after screenshots if applicable
  - Ensure all checks pass in CI

### Contribution Types Welcome

- **Bug fixes**: Especially for edge cases in build/deploy process
- **Documentation improvements**: Clarity, accuracy, completeness
- **Script enhancements**: Better error handling, additional features
- **Performance optimizations**: Build time reductions, deployment improvements
- **Platform support**: Testing and documentation for new Mac models/macOS versions

### Code Review Process

1. **Automatic checks**: CI pipeline runs on all PRs
2. **Maintainer review**: At least one maintainer must approve
3. **Focus areas**:
  - Correctness of patches and scripts
  - Adherence to coding standards
  - Potential side effects or regressions
  - Clarity of documentation changes
4. **Merge requirements**:
  - All CI checks passing
  - At least one approval from maintainer
  - No merge conflicts with base branch

## Build and Release Processes

### Local Build Process

#### Step 1: Build Patched Wine

```bash

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for debugging

./scripts/build-wine.sh deps    # Install dependencies
./scripts/build-wine.sh fetch   # Download Wine source
./scripts/build-wine.sh apply   # Apply all patches
./scripts/build-wine.sh configure # Configure build environment
./scripts/build-wine.sh build   # Compile Wine
```bash

#### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh

# Creates: /Applications/CrossOver_Endfield_Patch.app

```bash

#### Step 3: Create Game Bottle

```bash
./scripts/create-bottle.sh

# Creates: "Arknights Endfield" bottle with D3DMetal + DLSS + MSync

```bash

#### Step 4: Install and Launch Game

1. Install Gryphline launcher into the bottle via CrossOver GUI
2. Launch game using:
  - **Recommended**: `./scripts/launch-endfield.sh` (with optional `DEBUG=`)
  - **Direct**: Launch `CrossOver_Endfield_Patch.app` → Arknights Endfield bottle → GRYPHLINK → "Launch with DirectX 11"

### Release Process

1. **Tag creation**: Maintainers create annotated Git tags for releases
2. **Release assets**:
  - Source code (automatically by GitHub)
  - Pre-built `FineWine Patcher.app` (built and signed)
  - Release notes (generated by `generate-release-notes.py`)
3. **Verification**:
  - Patcher app notarization (for Gatekeeper)
  - Build log verification
  - Manual spot-check of key scripts

### Patcher App Build

The `FineWine Patcher.app` is built separately:

```bash
cd patcher-app
swift build -c release --product FineWinePatcher

# Creates: .build/release/FineWinePatcher.app

# Then packaged and signed for distribution

```bash

## Debugging and Troubleshooting

### Debug Logging

Control verbosity via environment variables:

```bash

# Light debugging (Wine errors only - safe for continuous use)

DEBUG=light ./scripts/launch-endfield.sh

# Full debugging (heavy performance impact)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with custom channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all
```bash

### Log Capture

Capture comprehensive failure diagnostics:

```bash
./scripts/01-capture-failure.sh

# Creates timestamped directory in ~/endfield-debug/ with:

# - cxlog.txt: Full CrossOver log

# - inventory.txt: System and environment info

# - macos-log.txt: Relevant macOS subsystem logs

```text

### Common Issues and Solutions

See [troubleshooting.md](docs/troubleshooting.md) for comprehensive guide, including:

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` |
| White/blank screen | Game reset to Vulkan/DX12 | Launch with "Launch with DirectX 11" |
| ACE "driver error 13" | Patched modules not loading | Verify swap paths and patched app launch |
| Freeze with sound playing | Memory pressure (16GB Macs) | Quit background apps, reduce texture quality |
| Vulkan black screen after FPS change | MoltenVK swapchain issue | Use MoltenVK 1.4.2+ or switch to DX11 |

### Performance Debugging

Monitor system resources during gameplay:

```bash

# Memory pressure

memory_pressure | tail -1

# Swap usage

sysctl vm.swapusage

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

## Links to Development Tools

### Essential Tools

- [Homebrew](https://brew.sh) - Package manager for macOS
- [Xcode](https://developer.apple.com/xcode/) - IDE and command line tools
- [GitHub Desktop](https://desktop.github.com/) - GUI for Git (optional)
- [Sourcetree](https://www.sourcetreeapp.com/) - Alternative Git GUI (optional)

### Debugging and Analysis

- [Console.app](https://support.apple.com/guide/console/welcome/mac) - System logs
- [Activity Monitor](https://support.apple.com/guide/activity-monitor/welcome/mac) - Process and resource monitoring
- [Instrument](https://developer
