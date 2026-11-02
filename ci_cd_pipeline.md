# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

### Hardware Requirements

- **Mac**: Apple Silicon (M-series) - Intel not supported
- **macOS**: 15 (Sequoia) or newer - tested on macOS 27.0 / 26.5
- **Rosetta 2**: Required (`softwareupdate --install-rosetta --agree-to-license`)

### Software Dependencies

```bash

# Install Homebrew dependencies

brew install bison flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison

# Install CrossOver 26.3 (licensed from CodeWeavers)

# https://www.codeweavers.com/crossover

# Xcode Command Line Tools

xcode-select --install
```bash

### Clone Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Build Environment Verification

```bash

# Check architecture

uname -m

# Should output: arm64 (Apple Silicon)

# Check macOS version

sw_vers -productVersion

# Verify Rosetta 2 is installed

softwareupdate --list-rosetta --verbose
```text

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: Inline as `[confidence: high/medium/low]` on claims
- **VERIFIER CAUTION**: Marks where adversarial fact-checking downgraded/corrected findings
- **macOS unknown**: Claims where primary evidence is Linux/Proton and macOS behavior is inferred

### Naming Conventions

- Scripts: `snake_case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Swift files: `PascalCase` for types, `camelCase` for variables
- Documentation: `kebab-case` for filenames, `SCREAMING_SNAKE_CASE` for constants
- Patch files: `kebab-case` with descriptive names

### Code Style

- Maximum line length: 100 characters
- Two-space indentation
- Trailing newlines at end of files
- Blank lines between function definitions
- Single space after commas in function calls

### Documentation Standards

- All user-facing documentation in markdown
- Code examples fenced with triple backticks
- Tables for configuration options
- Clear section hierarchy (H1-H6)
- Link references using `[text](url)` format

## 3. Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── docs/                    # User guides and engineering docs
├── patches/               # Wine patches (LGPL-2.1-or-later)
├── scripts/               # Build/swap/bottle/launch/capture scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI/CD workflows
├── LICENSE                # GNU GPL-3.0-or-later (scripts/docs)
├── references.md          # Consolidated source list
└── README.md              # Quick start guide
```python

### Code Structure (Python scripts)

```python
tests/test-msync-waitall.py
.github/scripts/generate-wiki.py
.github/scripts/announce-discord-release.py
.github/scripts/validate-issue-version.py
.github/scripts/post-bluesky-thread.py
.github/scripts/update-issue-version-dropdowns.py
.github/scripts/generate-release-notes.py
patcher-app/scripts/verify-app-payload.py
patcher-app/scripts/check-telemetry-privacy.py
```text

### Architecture Overview

The project combines:
1. **Two Rosetta 2 signal handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`
  - `0F 1F` NOP skip (VMProtect/TenProtect exception handling)
  - Privileged instruction (`mov cr3`) classification fix
2. **dw-proton anti-cheat port** (17 ntoskrnl.exe kernel backports)
3. **Surgical module swap** of only 3 core Wine modules:
  - `ntdll.so` - Rosetta signal fixes + QPC timing
  - `kernel32.dll` - `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` - 17 backported NT kernel functions
4. **Graphics translation pipeline** (D3DMetal/DXMT/DXVK/MoltenVK)

### Key Dependencies

- **Wine 11.0** (CrossOver 26.3 base)
- **CrossOver** licensed from CodeWeavers
- **Apple Game Porting Toolkit** (optional, GPTK4)
- **MoltenVK** (Apache-2.0, bundled patched)
- **DXMT** (3Shain/dxmt, D3D11→Metal translation)

## 4. Testing Procedures

### Test Coverage

- **Has Tests: True** - Project includes test scripts
- **Test scripts located in**: `tests/test-msync-waitall.py`

### Test Execution

```bash

# Run MSync waitall test

python3 tests/test-msync-waitall.py

# Verify build integrity

./scripts/build-wine.sh all  # Full build with UI
NO_UI=1 ./scripts/build-wine.sh all  # Piped output for CI

# Capture failure logs

./scripts/01-capture-failure.sh  # Uses CX_LOG + --debugmsg
```python

### Test Coverage Areas

| Area | Test Method |
|------|-------------|
| Anti-cheat initialization | `WINEDEBUG=+ntoskrnl,+module,+loaddll` |
| Graphics backend selection | `CX_LOG` output verification |
| Module swap integrity | Hash comparison of swapped files |
| Code-signing verification | `codesign --verify --deep --strict` |
| Performance benchmarks | FPS measurement on target hardware |

### Known Test Points

- **Stage 1**: `EndfieldBase.dll` protector fault (0x6CD268 execute-fault)
- **Stage 2**: ACE anti-cheat initialization
- **Stage 3**: Graphics renderer selection and stability
- **Stage 4**: Memory pressure and thermal behavior

## 5. CI/CD Pipeline

### GitHub Actions Workflows

Three primary workflows defined in `.github/workflows/`:

1. **build.yml** - Wine build and deployment
2. **nightly.yml** - Nightly builds and testing
3. **update-wiki.yml** - Wiki documentation generation

### CI Pipeline Stages

```yaml

# Simplified workflow example

name: Build and Test

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup dependencies
        run: |
          brew install bison flex mingw-w64
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
      - name: Deploy patched CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
      - name: Run tests
        run: |
          python3 tests/test-msync-waitall.py
```python

### Nightly Build Pipeline

- Triggers nightly on macOS runners
- Builds patched Wine from latest source
- Deploys to `/Applications/CrossOver_Endfield_Patch.app`
- Generates wiki documentation
- Posts release notes to Discord/Bluesky

### CI Artifacts

- `build/*.log` - Full build logs per step
- `build/wine-build64/` - Built Wine artifacts
- `CrossOver_Endfield_Patch.app` - Deployed patched app
- Wiki documentation updates

## 6. Contribution Guidelines

### Getting Started

1. Fork the repository
2. Clone your fork locally
3. Set up development environment (see Section 1)
4. Read existing documentation thoroughly

### Branch Naming Conventions

- `feature/short-description` - New features
- `bug/issue-number` - Bug fixes
- `docs/update-topic` - Documentation updates
- `hotfix/critical-issue` - Critical production fixes

### Commit Message Format

```html
<type>(<scope>): <description>

<optional body>

<optional footer>
```yaml

Types:
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Formatting, missing semi-colons, etc.
- `refactor` - Code refactoring
- `test` - Adding missing tests
- `chore` - Update build tasks, package manager configs, etc.

### Pull Request Process

1. Ensure branch is up to date with `main`
2. Run all applicable tests
3. Fill PR template completely
4. Address review comments
5. Squash merge upon approval

### Code of Conduct

- Be respectful and inclusive
- Focus on technical discussions
- Assume good faith in others
- Follow the project's coding standards

## 7. Debugging and Troubleshooting Tips

### Common Issues and Solutions

#### Bundle Seal Broken

```text
Error: "CrossOver_Endfield_Patch is damaged and can't be opened"
Solution: Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle
```text

#### ACE "driver error 13"

```sql
Verify: Patched modules are loaded in the correct CrossOver app
Check: You launched the *patched* app, not stock CrossOver
```sql

#### White/Blank Screen After Game Update

```sql
Fix: Run game with `-force-d3d11` flag
      or select "Launch with DirectX 11" in launcher dropdown
```sql

#### Black Window on Direct Launch

```sql
Not supported: Starting Endfield.exe directly
Use: Gryphline launcher with "Launch with DirectX 11"
```text

#### Memory Pressure Freeze (16 GB Macs)

```bash
Diagnose: `sysctl vm.swapusage`, `memory_pressure`
Fix: Quit background apps, cap FPS at 60, lower texture quality
```bash

### Debug Logging Methods

#### Using CX_LOG

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process" --wait-children --cx-app "$TARGET"
```bash

#### Using WINEDEBUG (CrossOver wrapper aware)

```bash
"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

#### OS-Level Tracing

```bash

# File system tracing

sudo fs_usage -f filesys

# GPU statistics

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### Instrumentation Points

- `CX_DEBUGMSG` - Choose debug channels
- `WINEDEBUG` - CrossOver wrapper overwrites this variable
- `CX_LOG` - Always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname`
- `--wait-children` - Keeps wrapper attached until game children exit

## 8. Build and Release Processes

### Build Process

#### One-Shot Build

```bash
./scripts/build-wine.sh all  # Deps → fetch → patch → configure → build
```bash

#### Step-by-Step Build

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

#### Build Notes

- **No `cx-llvm` / `win32on64` needed** - Endfield is 64-bit only
- **Minimal build** - No bundled fonts/TLS/graphics libs
- **Build time**: ~20-60 minutes on target hardware
- **Full logs** always written to `build/<step>.log`

### Release Process

#### Versioning

- Follows semantic versioning: `MAJOR.MINOR.PATCH`
- Pre-release tags for beta versions
- Release notes auto-generated via `./scripts/generate-release-notes.py`

#### Deployment Steps

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle

./scripts/create-bottle.sh

# 4. Install game via Gryphline launcher

# 5. Test on target hardware

# 6. Generate release notes

./scripts/generate-release-notes.py
```text

#### Release Checklist

- [ ] All tests pass
- [ ] Code-signing verification passes
- [ ] Bundle seal verified with `codesign --verify --deep --strict`
- [ ] Performance benchmarks documented
- [ ] Troubleshooting guide updated
- [ ] Wiki documentation generated
- [ ] Release notes published

### Artifact Distribution

- **Patched CrossOver app**: `/Applications/CrossOver_Endfield_Patch.app`
- **Build scripts**: `scripts/` directory
- **Documentation**: `docs/` directory (generated wiki)
- **Patcher UI**: `patcher-app/` (SwiftPM build)

## 9. Code Review Procedures

### Review Checklist

- [ ] Code follows project styling guidelines
- [ ] All new functions have documentation comments
- [ ] Error handling is comprehensive
- [ ] No hardcoded paths (use configuration/environment)
- [ ] Tests cover new functionality
- [ ] No sensitive data (API keys, tokens) in code
- [ ] Performance impact assessed
- [ ] Backward compatibility maintained

### Review Requirements

- **Minimum 2 reviewers** for core functionality changes
- **1 reviewer** for documentation-only changes
- **Security review** for any changes affecting:
  - Code signing
  - Bundle modification
  - Module swapping
  - Network operations

### Review Workflow

1. Author pushes branch
2. Reviewers are assigned (automatically or manually)
3. Reviewers comment on PR
4. Author addresses feedback
5. Reviewers approve or request changes
6. Once approved, PR is squash-merged

### Special Review Considerations

- **Patch set changes**: Require review from maintainers familiar with Wine patching
- **Graphics backend changes**: Require input from graphics experts
- **Anti-cheat related changes**: Require thorough testing discussion
- **Code-signing modifications**: Require security team sign-off

## 10. Links to Development Tools

### Essential Tools

| Tool | Purpose | Link |
|------|---------|------|
| **Homebrew** | Package manager for macOS | https://brew.sh |
| **Xcode** | CLT and development tools | https://developer.apple.com/xcode/ |
| **Git** | Version control | https://git-scm.com |
| **CodeWeavers CrossOver** | Wine distribution for macOS | https://www.codeweavers.com/crossover |
| **3DMigoto/XXMI Launcher** | Mod injection framework | https://github.com/Spectrum
