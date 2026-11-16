# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Development Environment Setup](#development-environment-setup)
2. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
3. [Project Structure and Architecture](#project-structure-and-architecture)
4. [Testing Procedures](#testing-procedures)
5. [CI/CD Pipeline](#cicd-pipeline)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Debugging and Troubleshooting](#debugging-and-troubleshooting)
8. [Build and Release Processes](#build-and-release-processes)
9. [Code Review Procedures](#code-review-procedures)
10. [Development Tools](#development-tools)

---

## Development Environment Setup

### Hardware Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk Space** | ~5 GB for the build tree |

### Software Dependencies

```bash

# Toolchain

xcode-select --install          # Xcode Command Line Tools
brew install bison              # Build tool (≥ 3.0, ahead of macOS system bison)
brew install mingw-w64          # MinGW cross-compiler
brew install meson              # Build system (for MoltenVK, DXMT)
brew install pkg-config         # Package configuration
brew install flex               # Lexical analyzer

# Runtime dependencies

brew install freetype           # Font rendering
brew install gnutls             # TLS support
brew install molten-vk          # Vulkan-on-Metal (or build from source)
brew install sdl2               # Audio/backend

# For patcher app development

swift package                   # Swift Package Manager (built-in with Xcode)
```bash

### CrossOver Requirements

- **CrossOver 26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI)
- Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)

### Environment Configuration

```bash

# Set up PATH for build tools

export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"

# Verify toolchain

which bison     # Must NOT be /usr/bin/bison (that's version 2.3)
bison --version
clang --version
```bash

### Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install pre-commit hooks (if configured)

./scripts/install-hooks.sh  # if available
```yaml

---

## Coding Standards and Guidelines

### Language-Specific Standards

#### Swift (Patcher App)

The `patcher-app/` directory contains a SwiftPM project. Follow these conventions:

- **Naming**: Use descriptive Swift naming (camelCase for variables/functions, PascalCase for types)
- **Error Handling**: Use `PatchError` custom error types with actionable messages
- **Concurrency**: Use `async/await` with `MainActor` for UI updates
- **Testing**: All new logic must have unit tests in `patcher-app/Tests/`

```swift
// Example: Error handling pattern
enum PatchError: Error, LocalizedError {
    case bundleNotSigned
    case moduleSwapFailed(String)
    case codeSignatureInvalid
    
    var errorDescription: String? {
        switch self {
        case .bundleNotSigned:
            return "The patched bundle's signature is missing or broken. Re-run the swap script."
        case .moduleSwapFailed(let module):
            return "Failed to swap module: \(module). Check file permissions and disk space."
        case .codeSignatureInvalid:
            return "Code signature verification failed. Re-seal the bundle with codesign."
        }
    }
}
```python

#### Shell Scripts (`scripts/`)

- **Bash 5.0+** required
- **`set -euo pipefail`** at the top of all scripts
- Use `./scripts/lib/` helper functions where possible
- **NO_UI=1** to force plain output (for CI/pipes)
- Log output always written to `build/<step>.log`

```bash

# !/usr/bin/env bash

set -euo pipefail

# Source common library

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/lib/build-utils.sh"

# Use the dashboard or plain output

if [[ "${NO_UI:-0}" != "1" ]]; then
    source "$SCRIPT_DIR/lib/dashboard.sh"
fi
```python

#### Python (Scripts)

- **Python 3.10+**
- Follow PEP 8
- Type hints encouraged for public functions
- Use `pathlib` for path operations

#### C (Wine Patches)

The `patches/` directory contains modifications to Wine (LGPL-2.1). Follow Wine's existing code style:
- K&R brace style
- `/* */` comments
- 4-space indentation
- `#ifdef __x86_64__` guards for architecture-specific code

### Patch Development Standards

1. **Patches must apply cleanly** to the target Wine version
2. **Semantic comments** explaining *why* a change is needed, not *what*
3. **Minimal diffs** — only change what's necessary
4. **Backport documentation** — note the upstream commit/issue being addressed

```c
/* FIX: Rosetta 2 raises EXCEPTION_ILLEGAL_INSTRUCTION on multi-byte 0F 1F NOPs.
- VMProtect emits these pervasively; decode and skip past the instruction.
- Upstream reference: WineHQ Bug 45083 */
case 0x1F:
    /* Decode mod/rm, SIB, displacement to compute instruction length */
    ...
```html

### Commit Message Format

```html
<type>(<scope>): <subject>

<body>
<footer>
```html

- **Types**: `fix`, `feat`, `patch`, `docs`, `scripts`, `ci`
- **Scopes**: `stage1-macos`, `stage2-dwproton`, `patcher-app`, `scripts`, `docs`

Example:
```python
fix(stage1-macos): skip multi-byte 0F 1F NOPs in Rosetta signal handler

VMProtect emits 0F 1F C1 (nop ecx) pervasively; Rosetta 2 raises
EXCEPTION_ILLEGAL_INSTRUCTION on these, causing infinite SEH loops.
Add a case to handle_cet_nop() to decode and skip past the instruction.

Fixes WineHQ Bug 45083 class issue.
```python

---

## Project Structure and Architecture

### High-Level Architecture

```text
Endfield_FineWine/
├── patches/                      # Wine patches (LGPL-2.1)
│   ├── x64/
│   │   ├── stage1-macos/         # Our Rosetta 2 signal fixes
│   │   └── stage2-dwproton/      # dw-proton ACE patches
│   ├── ARM/                      # ARM64-specific patches
│   └── runtime/                  # FineWine runtime patches
├── scripts/                      # Build, deploy, and utility scripts
│   ├── build-wine.sh             # Build patched Wine from source
│   ├── swap-into-crossover.sh    # Deploy into CrossOver.app
│   ├── create-bottle.sh          # Create game bottle
│   ├── launch-endfield.sh        # Direct game launch (unsupported)
│   ├── build-moltenvk.sh         # Build patched MoltenVK
│   ├── build-dxmt.sh             # Build DXMT
│   ├── build-fex.sh              # Build FEX
│   ├── build-finewine-runtime.sh # Build FineWine runtime
│   ├── lib/                      # Shared bash libraries
│   └── 01-capture-failure.sh     # Failure log capture helper
├── patcher-app/                  # FineWine Patcher.app (Swift)
│   ├── Sources/
│   │   ├── FineWinePatcher/      # Main app logic
│   │   └── FineWineCore/         # Core library
│   ├── Tests/                    # Unit tests
│   └── Resources/                # App resources
├── docs/                         # User and technical documentation
├── mod-injection/                # Mod injection research
├── .github/
│   ├── scripts/                  # CI helper scripts
│   └── workflows/                # GitHub Actions workflows
├── build/                        # Build output directory (gitignored)
└── patches/README.md             # Patch inventory and licensing
```text

### Core Architecture Patterns

#### 1. Module Swap Architecture

Instead of rebuilding the entire CrossOver app, only three core modules are surgically swapped:

| Module | Path in CrossOver | Purpose |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

The `LC_RPATH` injection ensures `cxcompatdb.so` can resolve its dependencies:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so
```javascript

#### 2. Two-Stage Fix Model

```text
STAGE 1 — Protector self-check (EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES (dw-proton int3 hack)
           └─ macOS:  Rosetta 2 NOP fix → clears this stage

STAGE 2 — ACE init (ace-base.sys + KiUser* dispatcher + timing)
           ├─ Linux:  dw-proton em-backports + int3 spoof
           └─ macOS:  Same dw-proton patches ported
```sql

#### 3. Graphics Backend Selection

CrossOver selects graphics backend per-process via `cxcompatdb.so`:

| Backend | Flag | Translation Path |
|---|---|---|
| D3DMetal | `CX_GRAPHICS_BACKEND=d3dmetal` | DX11/DX12 → Metal directly |
| DXMT | `CX_GRAPHICS_BACKEND=dxmt` | DX11 → Metal (own implementation) |
| DXVK | `CX_GRAPHICS_BACKEND=dxvk` | DX10/11 → Vulkan → MoltenVK |

#### 4. Patcher App Architecture

```text
FineWine Patcher.app
├── PatcherEngine.swift          # Orchestrates all patching steps
├── ModChain.swift               # EFMI mod chain support
├── ChainBackend.swift           # Backend enum + target resolution
├── ArmNtdllFix.swift            # ARM ntdll binary patching
├── D3DMetalRepair.swift         # D3DMetal glue mismatch repair
├── SetupEngine.swift            # Automated setup logic
├── ContentView.swift            # Main UI
└── PayloadModule.swift          # Module payload definitions
```text

---

## Testing Procedures

### Test Types

#### 1. Unit Tests (Patcher App)

```bash
cd patcher-app
swift test
```bash

Test categories:
- **ModChainTests**: Apply/re-apply idempotence, byte-identical revert, CRLF preservation
- **RuntimeIntegrationTests**: Prefix creation, settings application, command execution
- **ArmNtdllFixTests**: Binary patch verification against known stock hashes

#### 2. Runtime Tests

```bash

# Run all runtime tests

./scripts/test-finewine-runtime.sh

# Specific test categories

FINEWINE_TEST_FULLSCREEN=1 ./scripts/test-finewine-runtime.sh  # Fullscreen tests
FINEWINE_NSIS_SAMPLE=/path/to/setup.exe FINEWINE_NSIS_OUT=/tmp/drive_c \
    swift test --filter NSISSampleTests
```bash

#### 3. MoltenVK Ray Tracing Tests

```bash

# Native tests

./scripts/test-moltenvk-raytracing.sh

# Through Wine (x64 under FEX)

./scripts/test-finewine-runtime.sh
```bash

#### 4. Performance Benchmarks

```bash

# Run the benchmark suite

./scripts/bench-finewine-runtime.sh
```bash

### Test Coverage Requirements

| Area | Minimum Coverage | Notes |
|---|---|---|
| ModChain apply/revert | 100% | Byte-identical revert required |
| Binary patching | Per known build hash | Must reject unknown builds |
| Runtime startup | Smoke test | `wine --version`, `wineserver --version` |
| Prefix creation | Integration test | Full prefix lifecycle |
| Code signing | Verification | `codesign --verify --deep --strict` |

### Manual Testing Checklist

- [ ] Build patched Wine from clean clone
- [ ] Swap modules into CrossOver copy
- [ ] Verify code signature: `codesign --verify --deep --strict`
- [ ] Create bottle with `create-bottle.sh`
- [ ] Install Gryphline launcher into bottle
- [ ] Launch game via launcher with DirectX 11
- [ ] Verify ACE passes (no driver error 13)
- [ ] Verify D3DMetal backend engaged in logs

---

## CI/CD Pipeline

### GitHub Actions Workflows

The project has three main workflows:

#### 1. Build Workflow (`.github/workflows/build.yml`)

```yaml
name: build
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build patched Wine
        run: ./scripts/build-wine.sh all
      - name: Run unit tests
        run: cd patcher-app && swift test
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: wine-build-${{ github.sha }}
          path: build/
```bash

#### 2. Nightly Workflow (`.github/workflows/nightly.yml`)

Runs nightly builds with the latest patches and generates release candidates.

#### 3. Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

Generates and syncs project documentation to the GitHub wiki.

### CI Environment

| Variable | Purpose |
|---|---|
| `NO_UI=1` | Force plain log output (no terminal dashboard) |
| `CI=true` | CI environment detection for scripts |
| `ARM_PAYLOAD_DIR` | Override ARM payload location for testing |

### CI Scripts (`.github/scripts/`)

- `update-issue-version-dropdowns.py` — Maintains version dropdowns in issue templates
- `validate-issue-version.py` — Validates version references in issues
- `post-bluesky-thread.py` — Posts release announcements to Bluesky
- `announce-discord-release.py` — Posts release announcements to Discord
- `generate-wiki.py` — Generates wiki documentation from `docs/`
- `generate-release-notes.py` — Generates release notes from changelog

### CI Reliability Notes

- Build time on CI: ~1.5–2.5 hours cold on the 3-vCPU runner
- Full output of every step is always written to `build/<step>.log`
- Piped/CI output gets plain log format; set `NO_UI=1` to force it

---

## Contribution Guidelines

### Getting Started

1. **Fork the repository** and clone your fork
2. **Create a feature branch**: `git checkout -b feature/my-change`
3. **Make changes** following the [Coding Standards](#coding-standards-and-guidelines)
4. **Run tests**: `swift test` in `patcher-app/`
5. **Commit** using the [commit message format](#commit-message-format)
6. **Push** and open a Pull Request

### Pull Request Process

1. **Ensure CI passes** — all workflows must be green
2. **Link related issues** — use `Closes #<issue>` in the PR description
3. **Include documentation** — update relevant docs if behavior changes
4. **Add tests** — new code must have test coverage
5. **Wait for review** — maintainers will review within 1–2 business days

### What Contributions Are Welcome

| Area | Status |
|---|---|
| Build/deploy scripts | ✅ Welcome |
| Patcher app UI/UX | ✅ Welcome |
| Testing on more chips/macOS versions | ✅ Welcome |
| Documentation improvements | ✅ Welcome |
| Upstreaming Rosetta signal fixes | ✅ Welcome (report to CodeWeavers) |
| Wine patches | ⚠️ Must be LGPL-compatible and documented |

###
