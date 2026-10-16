# Endfield_FineWine — Development Documentation

## 1. Development Environment Setup

### 1.1 Hardware Requirements

- **Apple Silicon Mac** (M-series chips recommended)
- **macOS 15 (Sequoia) or newer** — tested on macOS 27.0 and 26.5
- **Rosetta 2** required for x86_64 Wine builds under Apple Silicon

### 1.2 Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

brew install bison flex mingw-w64 pkg-config git make

# Additional build dependencies

brew install gnutls sdl2 freetype molten-vk

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```text

### 1.3 CrossOver Requirements

- **CrossOver 26.3** specifically (matching Wine 11.0 ABI)
- Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)
- Must keep original `CrossOver.app` intact during swapping

### 1.4 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims
- **⚠️ VERIFIER CAUTION** marks adversarial fact-check corrections
- **macOS-specific unknowns** explicitly called out
- Numbered docs `00`-`09` from research phase; `10`-`14` track implementation results

### 2.2 Markdown Style

- All tables use pipe `|` syntax with header row
- Code blocks fenced with triple backticks ``` language
- Inline code with single backticks `code`
- Mermaid diagrams for flowcharts where appropriate
- Confidence levels tagged inline

### 2.3 Documentation Conventions

```markdown
> [!IMPORTANT]
> This is a critical note the user must see.

> [!WARNING]
> Warning about potential issues.

> [!TIP]
> Helpful tip for the user.
```python

### 2.4 Code Style (Shell/Python)

- 4-space indentation (no tabs)
- Descriptive variable names
- Comments for non-obvious logic
- Error handling with clear messages
- Shebang `#!/usr/bin/env arch -x86_64 bash` for Rosetta 2 builds

## 3. Project Structure and Architecture

```bash
Endfield_FineWine/
├── docs/                    # Comprehensive documentation
│   ├── installation.md      # Build, deploy, launch steps
│   ├── graphics-performance.md  # Backend selection and GPTK4
│   ├── troubleshooting.md   # Common failures and fixes
│   ├── performance.md       # Hardware specs and FPS targets
│   ├── technical.md         # Under-the-hood architecture
│   └── ... (14+ docs)
├── patches/                # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/       # Rosetta 2 bug fixes
│   └── stage2-dwproton/    # ACE anti-cheat patches
├── scripts/               # Build/deploy/launch scripts
│   ├── build-wine.sh      # CrossOver Wine build
│   ├── swap-into-crossover.sh  # Module swap and signing
│   ├── create-bottle.sh   # Bottle creation
│   └── launch-endfield.sh # Game launch script
├── mod-injection/         # XXMI/EFMI mod research
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── project-information/   # Detailed engineering write-ups
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   └── 10-milestone-1-results.md
├── .github/              # CI/CD workflows
│   └── workflows/
├── README.md             # Quick start and status
└── LICENSE              # MIT for scripts/docs, LGPL for patches
```text

### 3.1 Key Architecture Components

- **Two Rosetta 2 bug fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  - `0F 1F` multi-byte NOP skip
  - Privileged `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` delivery
- **DW-proton ACE patches** ported from Linux dw-proton project
- **Surgical module swap** of 3 Wine modules into CrossOver
- **Graphics backends**: D3DMetal, DXMT, DXVK, Vulkan/MoltenVK
- **GPTK4/D3DMetal** optional upgrade for performance

## 4. Testing Procedures

### 4.1 Test Coverage

- **Has Tests: True** — test suite exists
- **Unit tests** for build scripts
- **Integration tests** for module swapping
- **Launch verification** — game reaches login screen

### 4.2 Test Execution

```bash

# Run failure capture

./scripts/01-capture-failure.sh

# Debug logging

DEBUG=1 ./scripts/launch-endfield.sh

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+loaddll" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```python

### 4.3 Test Scenarios

- Stage 1: Protector fault (`EndfieldBase.dll` exception loop)
- Stage 2: ACE anti-cheat initialization
- Stage 3: Graphics rendering verification
- Performance benchmarks on target hardware

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

```yaml

# .github/workflows/build.yml

name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
      - run: pip install -e .
      - run: ./scripts/build-wine.sh all
      - run: ./scripts/swap-into-crossover.sh
```python

```yaml

# .github/workflows/nightly.yml

name: Nightly

on:
  schedule:
    - cron: '0 2 * * *'  # Daily at 2 AM

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/build-wine.sh all
      - run: ./scripts/swap-into-crossover.sh
      - run: ./scripts/create-bottle.sh
```yaml

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki

on:
  push:
    branches: [ main ]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/generate-wiki.py
      - run: ./scripts/generate-release-notes.py
```python

### 5.2 CI/CD Pipeline Stages

1. **Build** — Compile patched Wine from source
2. **Swap** — Deploy into CrossOver copy, re-sign bundle
3. **Bottle** — Create game bottle with proper settings
4. **Launch** — Verify game reaches login screen
5. **Wiki** — Generate documentation from code

### 5.3 Nightly Builds

- Automatic build of latest patches
- Deployment to test environment
- Wiki documentation regeneration
- Artifact retention for 30 days

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/awesome-feature`)
3. **Make changes** following coding standards
4. **Run tests** (`./scripts/test.sh` if available, or manual verification)
5. **Commit with clear messages**
6. **Push and create Pull Request**

### 6.2 Contribution Workflow

```bash

# 1. Set up upstream remote

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git

# 2. Keep fork updated

git fetch upstream
git rebase upstream/main

# 3. Work on feature

git checkout -b feature/some-feature

# 4. After completion

git add .
git commit -m "feat: some descriptive message"
git push origin feature/some-feature

# 5. Create PR against stoicswe/main

```text

### 6.3 Code of Conduct

- Be respectful and constructive
- Focus on the technical problem
- No harassment or discrimination
- Follow the project's ethical guidelines (own the game, no DRM circumvention)

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements ...` |
| White/blank screen after update | Renderer reset to Vulkan/DX12 | Force DX11: `-force-d3d11` or launcher dropdown |
| Game crashes at launch | ACE driver error 13 | Verify Rosetta fixes applied, check `ntoskrnl` patches |
| Launcher crashes (QtWebEngine) | Chromium renderer failure | Use direct `wine --cx-app` path, not GUI Start button |
| Black screen with DLSS | DXMT 0.80 NGX bug | Use TAAU/FSR3, or DXMT with NGX fix PR #235 |
| Memory pressure freeze (16 GB Macs) | Swap past 6 GB | Quit background apps, lower texture quality |

### 7.2 Debug Logging Methods

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine call with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" ~/Endfield.exe
```bash

### 7.3 Capture Failure Script

```bash
./scripts/01-capture-failure.sh

# Generates logs in ~/endfield-debug/<timestamp>/

# Includes cxlog.txt, inventory.txt, macos-log.txt

```bash

### 7.4 Performance Monitoring

```bash

# Check swap usage

sysctl vm.swapusage

# Monitor memory pressure

memory_pressure | tail -1

# Per-thread CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# GPU statistics

ioreg -r -d 1 -w 0 -c IOAccelerator \
  | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

## 8. Build and Release Processes

### 8.1 Build Process

```bash

# Full build from scratch

./scripts/build-wine.sh all

# Step by step (if needed)

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine under Rosetta
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

### 8.2 Deployment Process

```bash

# Swap patched modules into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle and install game

./scripts/create-bottle.sh

# Launch game

open /Applications/CrossOver_Endfield_Patch.app

# Or use the generated Arknights Endfield.app alias

```text

### 8.3 Release Checklist

- [ ] All 24 patches applied and verified
- [ ] CrossOver 26.3 swapped and re-signed
- [ ] Bottle created with D3DMetal + DXMT + MSync
- [ ] Game installed and reaches login screen
- [ ] Performance tested on target hardware
- [ ] Documentation regenerated
- [ ] Wiki updated
- [ ] All CI/CD workflows passing

### 8.4 Artifact Management

- Build artifacts stored in `build/` directory
- Signed app at `/Applications/CrossOver_Endfield_Patch.app`
- Launcher alias at `Arknights Endfield.app` beside patched app
- Debug logs in `~/endfield-debug/`

## 9. Code Review Procedures

### 9.1 Pull Request Requirements

- **Title**: Clear, descriptive summary
- **Description**: What problem is solved, how
- **Testing**: Evidence of test results
- **Documentation**: Updated docs if applicable
- **No regressions**: Existing functionality preserved

### 9.2 Review Checklist

- [ ] Code follows project style guidelines
- [ ] No introduction of new warnings/errors
- [ ] Patches apply cleanly against current tree
- [ ] Confidence tags accurately reflect evidence level
- [ ] VERIFIER CAUTION notes addressed
- [ ] Cross-platform compatibility considered (macOS/Linux)
- [ ] Performance impact assessed

### 9.3 Review Commands

```bash

# Check patch application

git apply --check patches/stage1-macos/*.patch

# Run tests (if available)

./scripts/test.sh

# Verify build

./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

### 9.4 Merge Requirements

- ✅ All CI checks passing
- ✅ At least one maintainer approval
- ✅ No merge conflicts
- ✅ Documentation updated if needed

## 10. Development Tools

### 10.1 Essential Tools

```bash

# Version control

git                                          # Already used

# Build tools

make                                         # For Wine build
pkg-config                                   # Dependency detection
bison (≥ 3.0)                                # Parser generator

# System tools

arch -x86_64                                 # Rosetta 2 execution
codesign                                     # macOS code signing
xattr                                        # Extended attributes
spctl                                        # Gatekeeper assessment

# Debugging

WINEDEBUG                                    # Wine debug channels
CX_LOG                                       # CrossOver logging
fs_usage                                     # File system tracing
