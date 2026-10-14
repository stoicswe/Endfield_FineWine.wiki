# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### Hardware Requirements

- **Apple Silicon Mac** (M-series chips recommended)
- **macOS 15 (Sequoia) or newer** - tested on macOS 27.0 and 26.5
- **Actively cooled machine** required (MacBook Pro, Mac Studio, or Mac mini)
- **MacBook Air is OFF-LIMITS** - no active cooling, severe thermal throttling expected (~90°C sustained)

### Software Dependencies

| Component | Requirement |
|-----------|-------------|
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Version 26.3 specifically (licensed from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Build tools** | `bison` (≥3.0, must be on PATH before system bison), `mingw-w64`, `meson`, `pkg-config` |
| **Disk space** | ~5 GB for build tree |
| **Time** | Build ~10 min on 10-core M4, 1.5-2.5 h on 3-vCPU CI runner |

### Python Dependencies

The project includes Python scripts for wiki and release notes generation:
- `.github/scripts/generate-wiki.py`
- `.github/scripts/generate-release-notes.py`

## 2. Coding Standards and Guidelines

### Python Style

- Follow [PEP 8](https://pep8.org/) style guide
- Use type hints where appropriate
- Docstrings for all public functions (Google style)
- Maximum line length: 88 characters (per black formatter)

### Shell Script Guidelines

- Use `#!/usr/bin/env bash` shebang
- Quote all variable expansions
- Exit on error: `set -euo pipefail`
- Validate inputs before processing
- Provide clear error messages with troubleshooting guidance

### Documentation Conventions

- All claims tagged with confidence levels: `[confidence: high/medium/low]`
- macOS-specific unknowns explicitly called out with `⚠️`
- Verifier cautions for claims that require additional validation
- Inline code formatted with backticks, code blocks with triple backticks

### File Naming Conventions

- Scripts: `kebab-case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Documentation: `snake_case` markdown files (e.g., `installation.md`, `troubleshooting.md`)
- Patches: Descriptive names with version context
- Config files: Uppercase environment variables

## 3. Project Structure and Architecture

```yaml
Endfield_FineWine/
├── docs/                    # Comprehensive documentation
│   ├── installation.md      # Build, deploy, and launch instructions
│   ├── graphics-performance.md  # Backend selection and GPTK4
│   ├── troubleshooting.md   # Common failures and fixes
│   ├── performance.md       # Hardware specs and real-world performance
│   ├── technical.md         # Under-the-hood architecture deep dive
│   └── ... (additional technical docs)
├── patches/               # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/      # Rosetta 2 bug fixes
│   └── stage2-dwproton/   # dw-proton anti-cheat patches
├── scripts/               # Build and deployment scripts
│   ├── build-wine.sh      # CrossOver Wine build
│   ├── swap-into-crossover.sh  # Module deployment
│   ├── create-bottle.sh   # Bottle creation
│   └── launch-endfield.sh # Game launch script
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
│   ├── Sources/           # Swift source files
│   └── Tests/             # Test suite
├── mod-injection/         # Mod injection research sub-package
│   └── README.md          # XXMI/EFMI mod loading documentation
├── .github/               # CI/CD workflows
│   └── workflows/         # GitHub Actions
├── project-information/   # Research-phase archives
│   └── ... (milestone docs)
└── README.md              # Quick start guide
```text

### Key Architecture Components

**Two Novel Rosetta 2 Bug Fixes** (in `dlls/ntdll/unix/signal_x86_64.c`):
1. **NOP skip**: Decode `0F 1F` multi-byte NOP length and advance RIP past instruction
2. **Privileged instruction fix**: Detect `mov cr3` and deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

**Anti-Cheat Port** (from dw-proton/Linux):
- 17 `ntoskrnl.exe` kernel backports
- `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
- `NtDelayExecution` QPC timing reimplementation

**Surgical Module Swap**:
- Only 3 Wine modules swapped into CrossOver:
  - `ntdll.so` (Rosetta fixes + QPC timing)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (17 em-backports)

**Graphics Translation Pipeline**:
- DXMT (`-force-d3d11`): D3D11→Metal translation, recommended backend
- D3DMetal: Apple's GPTK translator (optional GPTK4 upgrade)
- DXVK: DirectX→Vulkan→MoltenVK (experimental)

## 4. Testing Procedures

**Note**: Project has `Has Tests: False` - no automated test suite exists for this project.

### Manual Testing Approach

- **Stage-gated testing** as documented in `09-implementation-roadmap.md`
- **Experiment ladder** (06-experiment-plan.md) with cheapest-first configuration changes
- **Log capture** using `scripts/01-capture-failure.sh` with `CX_LOG` and `--debugmsg`
- **Performance measurement** using `top`, `vm_stat`, `sysctl vm.swapusage`

### Key Testing Commands

```bash

# Capture full debug log

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight error-only log

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1

# Launch with DX11 flag

./scripts/launch-endfield.sh    # Easy launcher script

# Or directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" -- \
  Endfield.exe -force-d3d11
```python

## 5. CI/CD Pipeline

**Has CI/CD: True** - GitHub Actions workflows are configured for this project.

### Workflows

**.github/workflows/build.yml**
- Builds patched CrossOver Wine from source
- Runs on macOS-latest runners
- Compiles Wine with required dependencies
- Outputs build artifacts for deployment

**.github/workflows/nightly.yml**
- Nightly builds to catch regressions
- Updates documentation wiki
- Tests build pipeline stability

**.github/workflows/update-wiki.yml**
- Generates wiki documentation from docs/
- Runs on document changes
- Publishes to GitHub Pages

### CI/CD Pipeline Steps

1. **Trigger**: Push to main branch or pull request
2. **Build**: Compile CrossOver Wine from source
3. **Test**: Run integration tests (manual, documented)
4. **Deploy**: Package patched app for distribution
5. **Document**: Update wiki and release notes

### Local Development Workflow

```bash

# Clone and set up

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle and install game

./scripts/create-bottle.sh

# Launch game

./scripts/launch-endfield.sh
```text

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository** and create a feature branch
2. **Read the roadmap** in `09-implementation-roadmap.md` and `13-working-solution.md`
3. **Understand the current state** - project is at milestone completion (2026-09-23: ✅ working)

### Contribution Types Welcome

- **Build/deploy script improvements**
- **Documentation enhancements**
- **Patch refinements** (Rosetta fixes, anti-cheat ports)
- **Graphics backend tuning**
- **Troubleshooting guides**

### Pull Request Process

1. **Fill PR template** with context and testing evidence
2. **Pass CI checks** (build, sign, basic launch)
3. **Code review** by maintainers (see Code Review Procedures below)
4. **Address feedback** and update PR
5. **Merge** after approvals

### Code of Conduct

- Be respectful and inclusive
- Focus on technical merit
- No harassment or discrimination
- Assume good faith in discussions

### Recognition

Contributors to successful patches or documentation are acknowledged in:
- `CREDITS` file (if created)
- Release notes
- Project website credits section

## 7. Debugging and Troubleshooting Tips

### Common Failures and Solutions

**"CrossOver.app is version X, expected 26.3"**
- Install CrossOver 26.3 - the swapped modules must match the build's Wine 11.0 ABI

**"CrossOver_Endfield_Patch is damaged and can't be opened"**
- Click **Cancel** (not *Move to Trash*)
- Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle
- If manually edited, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

**"ACE "driver error 13" comes back"**
- Verify swap paths are correct
- Ensure launched from *patched* app, not stock CrossOver

**"Launcher opens inconsistently, then crashes"**
- Force-quit leftover Wine processes
- Re-apply bottle with MSync disabled:
  ```bash
  MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

**"White/blank screen after game update"**
- Game update reset renderer to Vulkan/DX12
- **Fix**: Run in DirectX 11 - use launcher's "Launch with DirectX 11" dropdown or `-force-d3d11` flag

**"Vulkan mode: black screen after FPS/V-Sync change"**
- CrossOver's MoltenVK doesn't survive swapchain recreation
- Force-close:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
- Install MoltenVK 1.4.2 or play in DX11

**"Vulkan mode: bushes/grass render oddly"**
- Stale pipeline cache
- **Fix**: Delete `vulkan_pso_cache.bin` and let game rebuild

**"unityplayer.dll "missing or corrupt" (error 1114)****
- DLL-init failure from swapping graphics DLLs
- **Fix**: Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, launch via Gryphline launcher

**"High Resolution Mode renders white screen"**
- **Fix**: Leave High Resolution Mode off (known issue #2)

**"Black screen on later launches"**
- Delete game registry data via CrossOver → Run Command → `regedit`
- Remove `HKCU\Software\Gryphline\Endfield` and `...\sdk_data\...` settings/cache

**"Two copies of game running"**
- Quit both instances, start one

**"Freeze with sound still playing on 16 GB Mac"**
- Memory-pressure freeze (see `14-performance-on-16gb-macs.md`)
- Force-quit, free memory, relaunch

### Debug Logging Commands

```bash

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight (Wine errors only - safe to leave on)

DEBUG=light ./scripts/launch-endfield.sh

# Direct wine invocation with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## 8. Build and Release Processes

### Build Process

**1. Build Patched Wine**
```bash
./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts-build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

**2. Deploy into CrossOver**
```bash
./scripts/swap-into-crossover.sh

# Script copies CrossOver.app, swaps 3 patched modules, re-seals bundle

```bash

**3. Create Bottle and Install Game**
```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle

# Then install Gryphline launcher via CrossOver GUI

```bash

**4. Launch Game**
```bash
./scripts/launch-endfield.sh   # Easy launcher script

# Or:

open /Applications/CrossOver_Endfield_Patch.app
```text

### Release Process

**Current Release Status (2026-09-23): ✅ Working**
- Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0)
- Also tested on M3 / macOS 26.5
- Base M4 with
