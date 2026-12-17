# FineWine Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

```bash

# Install Homebrew dependencies

brew install bison flex mingw-w64 pkg-config git make

# Install build tools

xcode-select --install

# Verify environment

which clang
which cc
which make
```bash

### 1.2 Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Set up git submodules (if any)

git submodule update --init --recursive

# Configure git for development

git config user.name "Your Name"
git config user.email "your.email@example.com"
```bash

### 1.3 Development Environment Verification

```bash

# Check CrossOver installation

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify macOS version

sw_vers

# Check Apple Silicon

sysctl -n machdep.cpu.brand_string
```python

## 2. Coding Standards and Guidelines

### 2.1 Python Code Style

```python

# Good practices from project scripts

def build_wine():
    """Build Wine with proper error handling."""
    try:

# Step-by-step build

        run_command(["scripts/build-wine.sh", "deps"])
        run_command(["scripts/build-wine.sh", "fetch"])

# ... etc

    except subprocess.CalledProcessError as e:
        logger.error(f"Build failed: {e}")
        raise
```python

### 2.2 Shell Script Conventions

```bash

# !/usr/bin/env bash

set -euo pipefail

# Error handling

handle_error() {
    echo "Error on line $1: $2" >&2
    exit 1
}
trap 'handle_error $? "$BASH_COMMAND"' ERR

# Logging

log() {
    echo "[FineWine] $*" >&2
}

# Required environment variables

require_var() {
    local name="$1"
    local value="${!name:-}"
    if [[ -z "$value" ]]; then
        log "Missing required environment variable: $name"
        exit 1
    fi
    log "Using $name=$value"
}
```python

### 2.3 Documentation Standards

- All markdown files follow the existing project structure
- Code blocks use triple backticks with language specification
- Tables use pipe `|` syntax with header row
- Cross-references use relative paths where possible
- All new features include unit tests

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── finewine-app/              # Standalone menu bar app
│   ├── Sources/              # Swift source code
│   ├── Resources/            # Assets and entitlements
│   └── Tests/                # XCTest cases
├── patcher-app/              # CrossOver patcher GUI
│   ├── Sources/             # Swift source code
│   └── Tests/               # Unit tests
├── patches/                  # Wine patches
│   ├── x64/                 # x86_64 patches
│   └── ARM/                 # ARM64 patches
├── scripts/                  # Build and deployment scripts
│   ├── build-wine.sh        # Wine build script
│   ├── swap-into-crossover.sh  # Deploy patches
│   └── test-finewine-runtime.sh  # Test suite
├── project-information/      # Engineering notes (00-59)
│   ├── 00-EXECUTIVE-SUMMARY.md
│   ├── 01-ace-anticheat-and-endfield.md
│   └── ... (59 numbered docs)
├── runtime-extras/           # Steam bridge and helpers
│   └── steam-bridge/         # NotProton integration
├── mod-injection/            # Mod loading research
│   └── ... (7 numbered docs)
└── README.md                 # Project overview
```javascript

### 3.2 Key Components

| Component | Purpose | Location |
|-----------|---------|----------|
| FineWine Runtime | Wine build + runtime.json | `finewine-app/` |
| FineWine Patcher | CrossOver patching GUI | `patcher-app/` |
| Wine Build | Custom Wine with patches | `scripts/build-wine.sh` |
| Module Swap | Deploy patches to CrossOver | `scripts/swap-into-crossover.sh` |
| Test Suite | Verify functionality | `scripts/test-finewine-runtime.sh` |

### 3.3 Architecture Diagram

```mermaid
graph TD
    Game["Windows Game (Endfield)"]
    Game -->|Runs under| FEX["FEX Translator (x64/32-bit)"]
    FEX -->|Wine prefix| Wine["Wine (x86_64 under Rosetta 2)"]
    Wine -->|Graphics| DXMT["DXMT (D3D11→Metal)"]
    Wine -->|Graphics| MoltenVK["MoltenVK (Vulkan→Metal)"]
    Wine -->|Graphics| D3DMetal["D3DMetal (GPTK)"]
    Wine -->|Anti-cheat| ACE["ACE Anti-Cheat"]
    
    style FineWine fill:#f9f,stroke:#333,stroke-width:2px
    style Wine fill:#bbf,stroke:#333,stroke-width:2px
```bash

## 4. Testing Procedures

### 4.1 Test Suite Structure

```bash

# Run the full test suite

./scripts/test-finewine-runtime.sh

# Run specific test categories

./scripts/test-finewine-runtime.sh --category cjk
./scripts/test-finewine-runtime.sh --category dxmt
./scripts/test-finewine-runtime.sh --category vulkan

# Run individual tests

python3 -m pytest tests/runtime/ -k "dxmt"
```python

### 4.2 Test Categories

| Category | Tests Included |
|----------|----------------|
| `cjk` | Chinese, Japanese, Korean text rendering |
| `dxmt` | Direct3D 10/11 through DXMT |
| `vulkan` | Vulkan through MoltenVK/KosmicKrisp |
| `d3d12` | Direct3D 12 through vkd3d-proton |
| `nsis` | 32-bit NSIS installer handling |
| `hang` | Hang snapshot and diagnostics |

### 4.3 Adding New Tests

```bash

# Add a new test to the suite

cat >> scripts/test-finewine-runtime.sh << 'EOF'

# New test for [feature name]

tests/runtime/[test-name].c:

# Test code here

# Returns 0 on success, non-zero on failure

EOF
```python

### 4.4 Test Coverage Requirements

- All new features must have unit tests
- Critical paths require integration tests
- Test suite must pass on all supported macOS versions (15+)
- Performance tests must run on target hardware

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

```yaml

# .github/workflows/build-finewine-full.yml

name: FineWine Full Build

on:
  push:
    branches: [main, release/*]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"
      
      - name: Install dependencies
        run: |
          brew install bison flex mingw-w64
          pip install -r requirements.txt
      
      - name: Build FineWine
        run: |
          ./scripts/build-finewine.sh app
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: finewine-build
          path: /Applications/FineWine.app
```text

### 5.2 CI Secrets

| Secret | Purpose |
|--------|---------|
| `MACOS_SIGNING_CERTIFICATE` | Developer ID certificate for signing |
| `MACOS_SIGNING_CERTIFICATE_PASSWORD` | Certificate password |
| `NOTARY_KEY` | Notary key for Apple notarization |
| `NOTARY_KEY_ID` | Notary key ID |
| `NOTARY_ISSUER` | Notary issuer ID |

### 5.3 Pipeline Stages

```mermaid
graph LR
    A[Push to main] --> B[Run tests]
    B -->|Pass| C[Build runtime]
    B -->|Fail| D[Fail pipeline]
    C --> E[Sign app]
    E --> F[Notarize]
    F --> G[Publish release]
```python

### 5.4 Local CI Simulation

```bash

# Simulate CI locally

./scripts/build-finewine-full.yml

# Check test results

scripts/test-finewine-runtime.sh --verbose
```javascript

## 6. Contribution Guidelines

### 6.1 Pull Request Process

1. **Fork the repository**
2. **Create a branch** from `main`: `git checkout -b feature/awesome-feature`
3. **Make changes** following coding standards
4. **Add/Update tests** for new functionality
5. **Commit with clear messages**:
```javascript
   git commit -m "feat: add support for [feature]"
```javascript
6. **Push to your fork**
7. **Open a Pull Request** against `stoicswe:main`
8. **Address review feedback**

### 6.2 Branch Naming Conventions

| Branch Type | Naming Pattern |
|-------------|----------------|
| Feature | `feature/descriptive-name` |
| Bug fix | `bugfix/issue-description` |
| Hotfix | `hotfix/critical-issue` |
| Documentation | `docs/update-readme` |

### 6.3 Commit Message Format

```html
<type>(<scope>): <description>

[optional body]

[optional footer(s)]

Types: feat, fix, docs, style, refactor, test, chore
```python

### 6.4 Contribution Checklist

- [ ] Code follows project style guidelines
- [ ] Tests added/updated for new functionality
- [ ] Documentation updated
- [ ] No existing tests broken
- [ ] CI pipeline passes
- [ ] Changes are minimal and focused

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Issues

| Issue | Solution |
|-------|----------|
| `CrossOver.app is damaged` | Re-sign the app: `codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app` |
| Black screen on launch | Use `-force-d3d11` flag: `./scripts/launch-endfield.sh --force-d3d11` |
| ACE driver error 13 | Ensure patched modules are deployed: `./scripts/swap-into-crossover.sh` |
| Memory pressure freeze | Quit background apps, cap frame rate at 60 FPS |
| Launcher crash | Use direct launch: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |

### 7.2 Debug Logging

```bash

# Capture full debug log

CX_LOG="/tmp/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+loaddll,+seh,+relay" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > /tmp/wine.log 2>&1

# Check specific channels

WINEDEBUG="+seh,+virtual" ./scripts/01-capture-failure.sh
```bash

### 7.3 Performance Tuning

```bash

# Cap frame rate

MAX_FPS=60 ./scripts/create-bottle.sh

# Disable MSync (if causing issues)

MSYNC=0 BACKEND=d3dmetal ./scripts/create-bottle.sh

# Enable Metal HUD

METAL_HUD=1 ./scripts/create-bottle.sh
```text

### 7.4 Environment Variable Reference

| Variable | Purpose | Default |
|----------|---------|---------|
| `WINEMSYNC` | MSync enable/disable | `1` |
| `CX_GRAPHICS_BACKEND` | Graphics backend | `d3dmetal` |
| `DXMT_ENABLE_NVEXT` | DLSS through MetalFX | `0` |
| `FINEWINE_METALFX_AUTO` | Automatic MetalFX upscaling | `1` |
| `FINEWINE_VULKAN_DRIVER` | Vulkan driver choice | `moltenvk` |

## 8. Build and Release Processes

### 8.1 Building the Runtime

```bash

# Build FineWine runtime

./scripts/build-finewine.sh app

# Build with specific runtime

CODESIGN_ID="Developer ID Application" \
  NOTARIZE=1 \
  NOTARY_PROFILE=finewine-notary \
  ./scripts/build-finewine.sh app
```bash

### 8.2 Packaging

```bash

# Package runtime for distribution

./scripts/build-finewine-runtime.sh package

# Create release archive

./scripts/build-finewine-runtime.sh archive
```yaml

### 8.3 Release Workflow

```yaml

# .github/workflows/release.yml

name: FineWine Release

on:
  push:
    tags: ['v*']

jobs:
  release:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up signing
        env:
          MACOS_SIGNING_CERTIFICATE: ${{ secrets.MACOS_SIGNING_CERTIFICATE }}
          MACOS_SIGNING_CERTIFICATE_PASSWORD: ${{ secrets.MACOS_SIGNING_CERTIFICATE_PASSWORD }}
          NOTARY_KEY: ${{ secrets.NOTARY_KEY }}
          NOTARY_KEY_ID: ${{ secrets.NOTARY_KEY_ID }}
          NOTARY_ISSUER: ${{ secrets.NOTARY_ISSUER }}
      
      - name: Build and sign
        run: |
          ./scripts/build-finewine-full.yml
      
      - name: Create GitHub release
        uses: softprops/action-gh-release@v1
        with:
          tag_name: ${{ github.ref_name }}
          name: "FineWine v${{ github.ref_name }} release"
          files: |
            /Applications/FineWine.app.zip
            /path/to/finewine-runtime.tar.xz
```bash

### 8.4 Versioning

- Follow [Semantic Versioning](https://semver.org/) (MAJOR.MINOR.PATCH)
- Update `finewine-sources.lock` when changing dependencies
- Tag releases: `git tag v1.2.3 && git push origin v1.2.3`

## 9. Code Review Procedures

### 9.1 Review Checklist

```markdown

## Code Review Checklist

### Functional Correctness

- [ ] Feature works as intended
- [ ] Edge cases handled
- [ ] No regressions introduced

### Code Quality

- [ ] Follows project coding standards
- [ ] Proper error handling
- [ ] Memory management (if applicable)
- [ ] No hardcoded paths

### Testing

- [ ] New tests added
- [ ] Existing tests pass
- [ ] Test coverage adequate

### Documentation

- [ ] Code documented (where needed)
- [ ] README/notes updated
- [ ] CHANGELOG updated

### Security

- [ ] No sensitive data exposed
- [ ] Proper code signing
- [ ] No new vulnerabilities
```text

### 9.2 Review Requirements

| Change Type | Minimum Reviewers |
|-------------|-------------------|
| Bug fix | 1 reviewer |
| New feature | 2 reviewers |
| Documentation |
