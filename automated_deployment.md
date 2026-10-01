# Endfield_FineWine Development Documentation

## 1. Development Environment Setup

The development environment for Endfield_FineWine requires specific hardware and software configurations to build and deploy the patched CrossOver Wine.

### Hardware Requirements

- **Apple Silicon Mac** (M-series chip required; Intel not supported)
- **macOS 15 (Sequoia)** or newer recommended; tested on macOS 27.0 and 26.5
- Actively cooled machine required (MacBook Pro, Mac Studio, or Mac mini); MacBook Air is off-limits due to thermal constraints

### Software Requirements

```bash

# Rosetta 2 (required for x86_64 Wine under Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon, /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install)"

# Essential build dependencies

brew install bison gnutls mingw-w64 meson pkg-config flex
brew install freetype sdl2

# CrossOver 26.3 (licensed from CodeWeavers)

# Download from: https://www.codeweavers.com/crossover

```bash

### Clone and Initial Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify environment

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
sw_vers
uname -m
```text

**Record for later milestones:** CrossOver version, Wine base version, macOS version, and hardware details.

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **VERIFIER CAUTION** marks where adversarial fact-check downgraded or corrected original findings
- **macOS-specific unknowns** called out explicitly since primary evidence is from Linux/Proton

### Documentation Style

- Clear heading hierarchy (ATX style `# Heading`, `## Subheading`)
- Code blocks fenced with triple backticks, language specified
- Inline code with single backticks
- Tables for structured data (requirements, settings, etc.)
- Links grouped by topic in references sections

### Naming Conventions

- Scripts: `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`
- Documentation files: `01-ace-anticheat-and-endfield.md`, `installation.md`
- Patch files follow naming: `0001-patch-description`, `0002-another-patch`
- Environment variables use UPPER_SNAKE_CASE

### Code Quality

- All patches must apply cleanly against the target Wine version
- No redistribution of proprietary components (CrossOver, GPTK, game)
- Built artifacts bundle only LGPL/dw-proton modules with proper source offers
- Ad-hoc code-signing with `--sign -` for patched bundles

---

## 3. Project Structure and Architecture

### Directory Layout

```text
Endfield_FineWine/
├── docs/                    # Comprehensive markdown documentation
│   ├── 01-ace-anticheat-and-endfield.md
│   ├── 02-dwproton-ace-patches.md
│   ├── 03-crossover-wine-architecture.md
│   ├── 04-building-crossover-wine.md
│   ├── 05-swapping-into-crossover.md
│   ├── 06-graphics-and-gptk.md
│   ├── 07-rosetta-and-windows-spoofing.md
│   ├── 08-risks-unknowns-open-questions.md
│   ├── 09-implementation-roadmap.md
│   ├── 10-milestone-1-results.md
│   ├── 11-linux-vs-macos-comparison.md
│   ├── 12-stage1-protector-fault.md
│   ├── 13-working-solution.md
│   ├── 14-performance-on-16gb-macs.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── references.md
│   └── README.md
├── patches/               # Wine patch inventory
│   ├── stage1-macos/      # Rosetta 2 bug fixes
│   └── stage2-dwproton/   # dw-proton ACE patches
├── scripts/               # Build/deploy/launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── .github/               # CI/CD workflows
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
└── LICENSE
```yaml

### Core Architecture

The project solves three independent compatibility layers:

1. **VMProtect/TenProtect protector** (`EndfieldBase.dll`)
  - Two Rosetta 2 bug fixes in `dlls/ntdll/unix/signal_x86_64.c`
  - `0F 1F` multi-byte NOP decode and skip
  - Privileged instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION` delivery

2. **ACE Anti-Cheat** (Tencent/ TenProtect rebrand)
  - 17 `ntoskrnl.exe` kernel backports
  - `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)
  - `NtDelayExecution` QPC reimplementation (`ntdll.so`)

3. **Graphics Translation** (DirectX → Metal)
  - D3DMetal 3.0 (bundled with CrossOver 26)
  - Optional GPTK4/D3DMetal 4 upgrade
  - DirectX 11 recommended; Vulkan experimental

### Module Swap Architecture

Instead of rebuilding entire CrossOver, surgical swap of 3 core modules:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing, CX compat |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backported functions |

All other libraries remain stock CodeWeavers binaries.

### RPATH Dependency

Critical `LC_RPATH` correction ensures D3DMetal initializes:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python
Without this, `cxcompatdb.so` silently fails, causing DX11 device creation error `80004005`.

---

## 4. CI/CD Pipeline

The project uses GitHub Actions for automated builds and documentation generation.

### Workflows

#### `build.yml`

- Triggers on push to main branch
- Builds patched Wine from source
- Runs test suite (if applicable)
- Artifacts: patched Wine binaries

#### `nightly.yml`

- Daily builds to catch regressions
- Tests on multiple macOS versions if available
- Generates performance benchmarks

#### `update-wiki.yml`

- Updates project wiki from markdown docs
- Runs `generate-wiki.py` and `generate-release-notes.py` scripts
- Publishes to GitHub Pages

### CI Configuration Example

```yaml

# .github/workflows/build.yml

name: Build Patched Wine

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install dependencies
        run: |
          brew install bison gnutls mingw-w64 meson pkg-config flex
          
      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all
          
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
```python

### Pipeline Status

- Badges in README track workflow status
- Nightly runs ensure fresh builds
- Wiki updates keep documentation current

---

## 5. Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap** (`09-implementation-roadmap.md`) to understand current milestone
3. **Check open issues** before starting work
4. **Ensure environment matches** milestone requirements

### Pull Request Process

1. **Create a descriptive branch**: `fix/stage1-nop-skip` or `feat/d3dmetal-upgrade`
2. **Write clear commit messages** following conventional commits format
3. **Include test coverage** for new functionality (when testing is applicable)
4. **Update documentation** if user-facing behavior changes
5. **Submit PR** with detailed description of changes

### Code of Conduct

- Be respectful and constructive in all interactions
- Focus on technical merit, not personal opinions
- Assume good faith in code reviews
- Escalate blockers to maintainers promptly

### Welcome Contributions

- PRs to improve build/deploy scripts are welcome
- Testing on more chips/macOS versions encouraged
- Documentation improvements valued
- The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (with Bug 45083 as reference)

### Recognition

Contributors to the Rosetta fixes or patch set will be credited in:
- `docs/technical.md` credits section
- Project README
- Release notes

---

## 6. Debugging and Troubleshooting Tips

### Common Failures and Fixes

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

- **Cause:** Bundle seal broken or provenance xattr present
- **Fix:** Re-seal with `codesign --force --sign - --preserve-metadata=entitlements`
- If provenance xattr present: strip quarantine first `xattr -drs com.apple.quarantine`

#### White/Blank Screen After Game Update

- **Cause:** Game reset renderer to Vulkan/DX12
- **Fix:** Set renderer to DirectX 11 via launcher dropdown or `-force-d3d11`
- Do NOT overwrite `d3d11/d3d12/dxgi.dll` with GPTK copies (causes error 1114)

#### ACE "driver error 13"

- **Cause:** Patched modules not loading correctly
- **Fix:** Verify swap paths and that launched from patched app, not stock CrossOver
- Check `codesign --verify --deep --strict` passes on patched app

#### Vulkan Black Screen After FPS/V-Sync Change

- **Cause:** MoltenVK swapchain recreation bug
- **Fix:**
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
  Then install MoltenVK 1.4.2 or delete pipeline cache:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

#### Error 1114: `unityplayer.dll` missing or corrupt

- **Cause:** Swapped graphics DLLs or direct `Endfield.exe` launch
- **Fix:** Restore CrossOver's default DLLs from stock `CrossOver.app`
- Launch via Gryphline launcher, not direct executable

### Debug Logging Methods

#### Full CrossOver Log

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"
```bash

#### Lightweight Error Log

```bash
"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

#### Process-Targeted Relay

```bash
RELAY=1 WINEDEBUG=+seh,+virtual scripts/01-capture-failure.sh
```bash

### Performance Optimization

#### 16 GB Mac Specifics

- Quit background apps (browsers, Discord, Creative Cloud) before launching
- Set Texture Quality to Low or Medium (main memory lever)
- Use `-force-d
