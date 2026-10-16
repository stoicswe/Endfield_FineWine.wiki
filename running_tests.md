# Endfield_FineWine — Development Documentation

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to bring the game to near-native macOS gaming experience.

- **Status**: ✅ Working (verified on M4 Pro, M3, and base M4 with 16 GB RAM)
- **Engine**: Unity IL2CPP
- **Anti-cheat**: ACE (Anti-Cheat Expert, rebranded TenProtect)
- **Graphics**: D3DMetal/DXMT/DXVK via CrossOver Wine
- **License**: MIT (scripts/docs), LGPL-2.1-or-later (patches)

> ⚠️ **Important**: Own the game; this is compatibility work (same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention.

---

## 1. Development Environment Setup

### Prerequisites

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 |

### Homebrew Dependencies

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional (CrossOver < 22)

brew install faudio little-cms2 libpng mpg123

# DXVK (v21+)

brew install meson glslang
```bash

### Environment Verification

```bash

# CrossOver version + Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Hardware info

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string

# Rosetta 2 status

softwareupdate --list-rosetta
```text

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **⚠️ VERIFIER CAUTION**: Marks adversarial fact-check downgrades/corrections
- **macOS-specific unknowns**: Explicitly called out (primary evidence from Linux/Proton)
- **Numbering**: Docs `00`-`09` written during research; `10`-`14` track implementation results

### File Naming Conventions

- Scripts: `snake_case` (e.g., `build-wine.sh`, `swap-into-crossover.sh`)
- Patch files: `000X-descriptive-name.patch`
- Documentation: `kebab-case` with `.md` extension (e.g., `installation.md`)
- Test files: `test-*.py` or `test_*.sh`

### Code Style

- **Indentation**: 2 spaces (no tabs)
- **Line length**: Maximum 120 characters
- **Comments**: Explain *why*, not *what*; reference related docs with links
- **Error handling**: Fail fast with actionable messages; never silent failures
- **Idempotency**: Re-running operations should be safe (no-op or refresh only)

### Documentation Standards

- All claims tagged with confidence level
- Code examples tested and verified
- Cross-references use relative markdown links (`../docs/file.md`)
- Tables use consistent formatting with pipe `|` delimiters
- Mermaid diagrams for flowcharts and architecture

---

## 3. Project Structure and Architecture

### Repository Layout

```text
Endfield_FineWine/
├── docs/                    # User guides and engineering docs
├── patches/               # Wine patches (LGPL, dw-proton provenance)
├── scripts/               # Build/swap/bottle/launch/capture scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI/CD workflows
├── LICENSE                # MIT for scripts/docs
├── CONTRIBUTING.md        # Contribution guidelines
└── README.md              # Quick start overview
```text

### Key Documentation Sections

| Path | Purpose |
|------|---------|
| `docs/01-ace-anticheat-and-endfield.md` | ACE internals, Endfield specifics |
| `docs/02-dwproton-ace-patches.md` | Patch-level inventory of dw-proton fixes |
| `docs/03-crossover-wine-architecture.md` | CrossOver Wine on macOS architecture |
| `docs/04-building-crossover-wine.md` | Toolchain, dependencies, build flags |
| `docs/05-swapping-into-crossover.md` | Getting custom Wine into CrossOver.app |
| `docs/06-graphics-and-gptk.md` | GPTK4/D3DMetal/DXMT/DXVK backend landscape |
| `docs/07-rosetta-and-windows-spoofing.md` | Rosetta 2 detection surface, OS spoofing levers |
| `docs/08-risks-unknowns-open-questions.md` | Risk register and contradictions |
| `docs/09-implementation-roadmap.md` | Ordered de-risking milestone plan |
| `docs/10-milestone-1-results.md` | Actual failure signature captured |
| `docs/11-linux-vs-macos-comparison.md` | Linux vs macOS log comparison |
| `docs/12-stage1-protector-fault.md` | Stage-1 protector fault investigation |
| `docs/13-working-solution.md` | ✅ Working solution documentation |
| `docs/14-ace-core-regression.md` | ACE-CORE regression (Oct 2026) |
| `docs/15-launcher-qtwebengine-crash.md` | Gryphline launcher crash (unresolved) |

### Architecture Diagram (Mermaid)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Subsystem Research Packages

| Sub-package | Coverage |
|-------------|----------|
| `mod-injection/` | XXMI Launcher / EFMI mod loading, DLL loading, CrossOver backends, experiment plan |
| `patches/` | Wine patch inventory + licensing (LGPL, dw-proton provenance) |
| `scripts/` | Build/swap/bottle/launch/capture scripts with README |
| `patcher-app/` | FineWine Patcher.app GUI (SwiftPM) |
| `.github/workflows/` | Wine CI builds, nightly, wiki generator |

---

## 4. Testing Procedures

### Test Coverage: ✅ True

### Test Types

#### Unit Tests

```bash

# Run patcher app tests

cd patcher-app
swift test

# Example: ModChainTests

swift test --filter ModChainTests
```bash

#### Integration Tests

```bash

# Full build and deployment test

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
./scripts/launch-endfield.sh
```sql

#### Manual Testing Checklist

- [ ] Game launches past protector loop
- [ ] ACE anti-cheat passes (no driver-error-13)
- [ ] Login screen renders
- [ ] Graphics backend selected correctly
- [ ] FPS targets met (120 FPS on M4 Pro Max settings)
- [ ] No white/blank screen on DX11 mode
- [ ] Memory pressure within acceptable limits (16 GB Macs)
- [ ] Launcher accessible via direct `wine --cx-app` path

### Failure Capture

```bash

# Capture debug log

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+process" \
  --wait-children --cx-app "$TARGET" > "$OUTDIR/wine.log" 2>&1

# Or use the provided script

./scripts/01-capture-failure.sh
```python

---

## 5. CI/CD Pipeline

### CI/CD: ✅ True

### GitHub Workflows

#### Build Workflow

```yaml

# .github/workflows/build.yml

name: Build Wine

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
      
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64 pkg-config
          brew install gcenx/wine/cx-llvm
          
      - name: Build Wine
        run: |
          ./scripts/build-wine.sh all
          
      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh
```yaml

#### Nightly Workflow

```yaml

# .github/workflows/nightly.yml

name: Nightly Build

on:
  schedule:
    - cron: '0 3 * * *'  # 3 AM daily

jobs:
  nightly:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - runs: |
          ./scripts/build-wine.sh all
          ./scripts/swap-into-crossover.sh
          ./scripts/create-bottle.sh
```yaml

#### Wiki Update Workflow

```yaml

# .github/workflows/update-wiki.yml

name: Update Wiki Documentation

on:
  push:
    branches: [ main ]

jobs:
  wiki:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate wiki
        run: |
          ./scripts/generate-wiki.py
          ./scripts/generate-release-notes.py
```python

### Pipeline Verification

- All workflows tested on `macos-latest` runners
- Build times: ~10 min on 10-core M4, 1.5–2.5 h on 3-vCPU CI runner
- Artifacts stored as workflow runs for debugging

---

## 6. Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone locally
2. **Read the roadmap**: `docs/09-implementation-roadmap.md`
3. **Check the risk register**: `docs/08-risks-unknowns-open-questions.md`
4. **Review open issues** on GitHub

### Development Workflow

```bash

# 1. Create feature branch

git checkout -b feature/your-feature

# 2. Make changes following coding standards

# 3. Run tests

./scripts/test-suites.sh  # if available
swift test  # for patcher-app

# 4. Commit with descriptive message

git commit -m "feat: add descriptive change

Ref: docs/XX-*.md"

# 5. Push and create PR

git push origin feature/your-feature

# Open PR against main branch

```javascript

### PR Requirements

- [ ] All new code follows project coding standards
- [ ] Documentation updated (docs/ files)
- [ ] Tests added/updated for new functionality
- [ ] No regression in existing functionality
- [ ] Confidence tags added to all claims
- [ ] Links to related docs included
- [ ] Build passes locally (`./scripts/build-wine.sh all`)
- [ ] Swap test passes (`./scripts/swap-into-crossover.sh`)

### Code of Conduct

- Be respectful and inclusive
- Assume good faith in discussions
- Focus on technical merit, not personal attacks
- Help newcomers get up to speed
- Keep discussions focused on the project

---

## 7. Debugging and Troubleshooting

### Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver.app is damaged"** | Broken code signature after module swap | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"CrossOver_Endfield_Patch is damaged"** | Missing quarantine removal | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths; ensure launched from *patched* app |
| **Launcher crashes immediately** | QtWebEngine renderer failure (known issue) | Use direct path: `scripts/launch-endfield.sh` or double-click `Arknights Endfield.app` |
| **White/blank screen after update** | Game reset renderer to Vulkan/DX12 | Re-select DirectX 11 via launcher dropdown or `-force-d3d11` |
| **Black screen after FPS/V-Sync change (Vulkan)** | MoltenVK swapchain recreation bug | Upgrade to MoltenVK 1.4.2 or play in DX11 mode |
| **Game runs but ACE reports STOPPED/1067** | ACE-CORE watchdog timeout (harmless) | See `docs/14-ace-core-regression.md` §13.9 — gameplay unaffected |
| **High RAM usage / freeze on 16 GB Mac** | Memory-pressure freeze | Quit background apps; lower Texture Quality; see `docs/14-performance-on-16gb-macs.md` |
| **NVIDIA DLSS causes black screen** | DLSS requires real NVIDIA tensor cores | Use TAAU or AMD FSR3 instead; ⚠️ Do NOT enable DLSS under DXMT |

### Debug Logging Methods

```bash

# Lightweight: only error channels

"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" --wait-children --cx-app
