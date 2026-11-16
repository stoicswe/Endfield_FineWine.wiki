# Endfield_FineWine Development Documentation

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to build and deploy compatibility fixes for:

- VMProtect/TenProtect protector (`EndfieldBase.dll`)
- ACE Anti-Cheat Expert (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
- Graphics translation pipeline (DXMT, D3DMetal, Vulkan/MoltenVK)

**Status**: ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 |

### 1.2 Required Tools

```bash

# Install dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2

# Verify Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Clone repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### 1.3 Build Environment Verification

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Wine architecture

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Hardware info

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string
```bash

### 1.4 Building Patched Wine

```bash

# One-shot build

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # 64-bit-only configure under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**
- No `cx-llvm`/`win32on64` needed — Endfield is 64-bit only
- Build is intentionally minimal (no bundled fonts/TLS/graphics libs)
- Patch set details: [patches/README.md](../patches/README.md)

---

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims
- **macOS-specific unknowns**: Called out explicitly (primary evidence from Linux/Proton)
- **VERIFIER CAUTION**: Marks where adversarial fact-check corrected/refuted findings
- **Code blocks**: Use fenced code blocks with language specification

### 2.2 Patch Development Guidelines

```diff

# When adding patches:

# - Follow the existing patch format in patches/x64/stage1-macos/ and patches/x64/stage2-dwproton/

# - Document purpose and expected outcome

# - Test patches compile: make dlls/ntoskrnl.exe/all

# - Verify against current Wine tree, not historical patches

# Patch naming convention:

# - stage1-macos/: Rosetta 2 signal handling fixes

# - stage2-dwproton/: dw-proton ACE patches

# - runtime/: FineWine runtime patches

# - ARM/: ARM64 CrossOver patches

```bash

### 2.3 Shell Script Standards

```bash

# Use descriptive variable names

DEST_APP="/Applications/CrossOver_Endfield_Patch.app"

# Always backup before modifying

cp "$FILE" "$FILE.cxorig"

# Verify changes after modification

codesign --force --sign - "$FILE"
codesign --verify --deep --strict "$FILE"

# Use env vars for optional features

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

### 2.4 Swift (Patcher App) Guidelines

- Follow existing `PatcherEngine.swift` patterns
- Reuse `PatchError` for clean failures
- Use `CryptoKit.SHA256` for hash verification
- Never bundle CrossOver DLLs in `Resources/payload/` (licensing)
- Edit `d3dx.ini` only within `[System]` section, preserve rest byte-for-byte

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```text
Endfield_FineWine/
├── docs/                    # Comprehensive documentation
├── patches/               # Wine patch inventory (LGPL, dw-proton provenance)
├── scripts/               # Build/swap/bottle/launch/capture scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── .github/               # CI workflows
├── LICENSE                # GNU GPL-3.0-or-later (tooling/scripts/docs)
├── patches/README.md      # Patch licensing (LGPL-2.1-or-later)
├── CONTRIBUTING.md        # Contribution guidelines
└── README.md              # Quick start guide
```text

### 3.2 Core Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    Arknights: Endfield                      │
│  (Unity IL2CPP, 64-bit Windows binary)                      │
└───────────────────────┬───────────────────────────────────┘
                        │
              ┌─────────────────────┐
              │  CrossOver Wine     │
              │  (patched, x86_64)  │
              │  under Rosetta 2    │
              └───────┬─────────────┘
                      │
          ┌───────────▼───────────┐
          │ Patched Modules       │
          │ 1. ntdll.so           │
          │   - Rosetta signal fixes  │
          │   - NOP 0F 1F skip    │
          │   - QPC timing        │
          │ 2. kernel32.dll       │
          │   - int3 KiUser*Dispatcher spoof │
          │ 3. ntoskrnl.exe       │
          │   - 17 em-backports   │
          └───────┬─────────────┘
                  │
          ┌───────▼───────┐
          │ D3DMetal/DXMT │
          │ Graphics backend │
          └───────┬───────┘
                  │
          ┌───────▼───────┐
          │ Apple Silicon GPU │
          │ (Metal 3 / 4)     │
          └───────────────┘
```text

### 3.3 Key Components

| Component | Purpose |
|-----------|---------|
| `scripts/build-wine.sh` | Build patched Wine from CrossOver 26.3 source |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver.app |
| `scripts/create-bottle.sh` | Create game bottle (Win11 64-bit, D3DMetal/DXMT) |
| `scripts/launch-endfield.sh` | Launch game (unsupported direct path) |
| `patcher-app/` | GUI for building/deploying/configure |
| `patches/x64/stage1-macos/` | Rosetta 2 NOP skip + privileged instr fix |
| `patches/x64/stage2-dwproton/` | dw-proton ACE patches (int3, ntoskrnl, QPC) |
| `patches/runtime/` | FineWine runtime patches (x18, memory, etc.) |

### 3.4 Module Swap Architecture

Instead of replacing entire CrossOver app, surgical swap of 3 core modules:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

**RPATH fix**: `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` ensures D3DMetal initializes correctly.

---

## 4. Testing Procedures

### 4.1 Test Coverage

The project has `Has Tests: True` — testing focuses on:

- **Build verification**: `make dlls/ntoskrnl.exe/all` compiles successfully
- **Module swap verification**: Patched modules load without errors
- **Game launch**: Endfield reaches login screen
- **ACE anti-cheat**: `ACE-Base64.dll`, `ACE-Service64.exe` pass initialization
- **Graphics rendering**: DXMT/D3DMetal/Vulkan backends render correctly
- **Performance**: FPS targets met on test hardware

### 4.2 Test Commands

```bash

# Build verification

./scripts/build-wine.sh all && make dlls/ntoskrnl.exe/all

# Module swap test

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# Launch test (through Gryphline launcher)

open /Applications/CrossOver_Endfield_Patch.app

# Debug logging

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+seh,+loaddll" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# ACE service tracing

WINEDEBUG=+ntoskrnl,+module,+loaddll scripts/launch-endfield.sh
```text

### 4.3 Test Infrastructure

- `scripts/test-finewine-runtime.sh` — 12 checks for runtime validity
- `scripts/01-capture-failure.sh` — Capture failure signatures with `CX_LOG`
- `scripts/bench-finewine-runtime.sh` — Performance benchmarks
- `tests/runtime/` — Unit tests for DLSS, raytracing, fullscreen

### 4.4 Test-Driven Development

- New features include corresponding tests
- Tests run as part of CI pipeline (see §5)
- Test state snapshots before/after changes
- Regression tests prevent known failure modes

---

## 5. CI/CD Pipeline

### 5.1 Workflow Overview

The project has `Has CI/CD: True` with the following GitHub Actions:

```yaml

# .github/workflows/build.yml

# Build patched Wine and artifacts

# On: push to main, pull requests

# .github/workflows/nightly.yml

# Nightly builds to catch regressions

# On: schedule (daily)

# .github/workflows/update-wiki.yml

# Generate wiki documentation

# On: push to main

```python

### 5.2 CI Pipeline Steps

1. **Environment setup**: macOS-latest runner with Apple Silicon emulation
2. **Dependencies**: Install Homebrew, required tools
3. **Source fetch**: Download CrossOver 26.3 Wine source
4. **Patch application**: Apply all patches from `patches/`
5. **Build**: Compile patched Wine
6. **Module swap**: Deploy into CrossOver.app copy
7. **Code sign**: Ad-hoc sign the patched bundle
8. **Verification**: Run test suite (`scripts/test-finewine-runtime.sh`)
9. **Artifact upload**: Publish build outputs

### 5.3 Nightly Checks

- Build success/failure monitoring
- Patch application cleanliness
- Test suite pass/fail trends
- Artifact availability

### 5.4 CI/CD Best Practices

```bash

# Local CI simulation

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh
./scripts/test-finewine-runtime.sh

# Set NO_UI=1 for CI output

NO_UI=1 ./scripts/build-wine.sh all
```yaml

### 5.5 Release Process

1. Tag release: `git tag v1.2.3 && git push origin v1.2.3`
2. CI builds patched Wine + patched CrossOver.app
3. Generate release notes from changelog
4. Upload artifacts: `FineWine Patcher.app`, build scripts, documentation
5. Update wiki documentation via `update-wiki.yml`
6. Announce on project channels

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository** and create a branch from `main`
2. **Run existing tests** to ensure no regressions
3. **Make changes** following project conventions
4. **Add tests** for new functionality
5. **Submit pull request** with clear description

### 6.2 Contribution Workflow

```bash

# 1. Set up fork

git fork https://github.com/stoicswe/Endfield_FineWine
git clone <your-fork>
cd Endfield_FineWine

# 2. Create feature branch

git checkout -b feature/awesome-fix

# 3. Make changes and test

./scripts/build-wine.sh all

# ... make patches ...

./scripts/test-finewine-runtime.sh

# 4. Commit with convention

git commit -m "feat: add Rosetta 0F 1F NOP skip [confidence: high]"

# 5. Push and PR

git push origin feature/awesome-fix

# Create PR on GitHub

```text

### 6.3 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Assume good faith in discussions

### 6.4 Recognition

Contributors to critical fixes are acknowledged in:
- `CREDITS` file
- Release notes
- Wiki documentation
- Project website credits section

---

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Failure Modes

| Symptom | Cause | Fix |
|---------|-------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-sign: `codesign --force --sign - --preserve-metadata=entitlements <app>` |
| Game opens stock CrossOver | Bottle created before patching | Delete stock launchers, recreate from patched app |
| ACE "driver error 13" | Missing ntoskrnl exports | Ensure em-backports installed |
| White screen / black screen | DX12 renderer not supported | Force DX11: `-force-d3d11` or launcher dropdown |
| Launcher crashes immediately | QtWebEngine renderer failure | Use direct `wine --cx-app` path |
| Memory pressure freeze | Unified memory exhaustion | Quit background apps, lower settings
