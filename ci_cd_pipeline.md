# Endfield_FineWine

## Table of Contents

- [Overview](#overview)
- [Development Environment](#development-environment)
- [Project Structure & Architecture](#project-structure--architecture)
- [Coding Standards & Guidelines](#coding-standards--guidelines)
- [Building & Release Process](#building--release-process)
- [CI/CD Pipeline](#ci-cd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
- [Code Review Procedures](#code-review-procedures)
- [Resources & Links](#resources--links)

---

## Overview

**Endfield_FineWine** enables *Arknights: Endfield* to run natively on Apple Silicon macOS (M1/M2/M3) via a custom-patched CrossOver Wine build. The project bridges the gap between the game's Unity engine (DirectX 11/12) and Apple's Metal framework through a surgically crafted Wine environment.

The core challenge: *Arknights: Endfield* employs VMProtect/TenProtect anti-cheat (the "tpshell" layer) and Anti-Cheat Expert (ACE) anti-cheat. The game fails under stock CrossOver due to:

1. **Rosetta 2 signal handling bugs** – VMProtect emits multi-byte NOPs (`0x0F 0x1F`) that Rosetta incorrectly treats as illegal instructions, triggering a cascade of unhandled exceptions.
2. **ACE anti-cheat compatibility** – The game's protected code (`EndfieldBase.dll`) throws an execute-fault at address `0x6CD268` (a multi-byte NOP) before ACE even loads, preventing the anti-cheat from initializing.

This repository contains the **custom Wine build** (cross-over), the **D3DMetal/DXMT graphics pipeline**, and the **patch set** that makes the game launch successfully on macOS.

---

## Development Environment

### Prerequisites

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| macOS | 13.0 (Monterey) | 14.5+ (Sonoma) |
| Apple Silicon | M1/M2/M3 (ARM64) | M4 (Arm64) |
| CrossOver | 26.3.0 (x86_64) | 27.0+ (native arm64) |
| Python | 3.10+ | 3.11+ |
| Rust | 1.70+ | 1.77+ |
| Node.js | 18+ | 20+ |

### Installation

```bash

# 1. Install CrossOver (macOS only)

# Download from https://codeweavers.com/crossover

# Verify installation:

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver --version

# 2. Clone the repository

git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine

# 3. Install build dependencies (macOS)

brew install \
    gcc@13 \
    python@3.11 \
    cmake \
    ninja \
    libtool \
    zlib \
    openssl

# 4. Configure the build

export CROSSOVER_VERSION="26.3.0"
export WINE_CONFIG="wineconfig.sh"

# 5. Build the patched Wine

./scripts/build-wine.sh all

# 6. Create the bottle (CrossOver patched)

./scripts/swap-into-crossover.sh

# 7. Test the build

./scripts/launch-endfield.sh
```yaml

### Environment Variables

| Variable | Purpose | Default |
|----------|---------|--------|
| `CROSSOVER_VERSION` | CrossOver version to build against | `26.3.0` |
| `WINE_CONFIG` | Path to Wine configuration | `~/Library/Application Support/CrossOver/Config/wineconfig.sh` |
| `GIT_COMMIT` | Specific commit to build (useful for reproducibility) | `HEAD` |

---

## Project Structure & Architecture

```text
Endfield_FineWine/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── scripts/
│   ├── build-wine.sh          # Main build orchestration
│   ├── build-lambda.sh        # Conditional builds
│   ├── swap-into-crossover.sh  # Wine replacement script
│   ├── launch-endfield.sh      # Launch helper
│   ├── capture-failure.sh      # Log capture utility
│   └── ...
├── patches/
│   ├── stage1-protector-fault.md   # Rosetta signal fixes
│   ├── stage2-dwproton-patches.md  # Em-backports & int3 spoof
│   ├── ntoskrnl-backports.md      # ntoskrnl em-backports
│   └── ...
├── bin/
│   ├── wine                 # Wine loader (x86_64)
│   ├── wine64                # Wine64 preloader
│   ├── wineloader             # Launcher entry point
│   └── winemac.drv            # macOS Wine driver
├── lib/
│   ├── win32on64/            # 32-bit guest code (x86_64 emulation)
│   ├── win64/                 # 64-bit guest code
│   ├── apple_gpt/             # GPTK/D3DMetal payload (CXPatcher)
│   └── moltenvklatest/        # MoltenVK driver
├── crossover/                 # CrossOver source (forked)
│   ├── src/
│   └── ...
├── cxbottle/                  # Bottle configurations
│   ├── Arknights_Endfield/
│   └── ...
└── docs/
    ├── architecture.md
    ├── api.md
    └── ...
```json

### Architectural Components

| Component | Role | Technology |
|-----------|------|------------|
| **CrossOver Wine** | Translates x86_64 guests to ARM64 | Custom-built Wine (cross-over) |
| **D3DMetal** | DirectX → Metal translation | Apple's Metal framework |
| **D3DMetal 3/4** | Runtime for DirectX 11/12 → Metal | Apple's D3DMetal 3.0/4.0 |
| **DXMT** | Optional D3D12 → Metal translation | Apple's DXMT implementation |
| **MoltenVK** | Vulkan → Metal translation | Khronos Group's MoltenVK |
| **GPTK** | Apple Game Porting Toolkit | Apple's game porting toolkit |

### Key Design Decisions

1. **Custom Wine (not Proton)** – CrossOver's Wine fork (`winecx`) provides a stable 64-bit Wine that supports Apple Silicon. Proton lacks native arm64 support and cannot handle the custom patches required for the Rosetta signal fixes.

2. **Surgical module replacement** – Instead of rebuilding the entire Wine, we replace only the affected modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) within the existing Wine tree. This minimizes build complexity and ensures compatibility with the rest of the Wine ecosystem.

3. **D3DMetal-first pipeline** – The game's Unity engine (DirectX 11) is routed through D3DMetal (Apple's Metal) rather than Vulkan/MoltenVK. This eliminates the experimental Vulkan path and leverages Apple's optimized Metal pipeline.

---

## Coding Standards & Guidelines

### Code Style

- **Language**: C++ (Wine core), Rust (scripts), Go (some utilities)
- **Formatting**: `clang-format` (C++) / `rustfmt` (Rust) enforced globally
- **Naming**: CamelCase for classes, snake_case for variables/functions
- **Comments**: JSDoc-style for public APIs; inline comments for non-obvious decisions
- **Type safety**: All new code must be type-safe; avoid raw pointers where possible

### Code Review

All code changes must pass the following review checklist before merging:

- [ ] Unit tests added (where applicable)
- [ ] Documentation updated (docstrings, README sections)
- [ ] No new warnings in CI (clang-format, rustfmt, clang-tidy)
- [ ] Build succeeds on both x86_64 and arm64 (if applicable)
- [ ] No breaking changes to the Wine API surface
- [ ] Security considerations reviewed (especially for the int3 spoof)

### Pull Request Template

When submitting a PR:

```markdown

## Description

Brief summary of the change (max 200 words).

## Changes

- List of files modified (with rationale)
- How this addresses the issue/feature

## Related Issues

- Link to GitHub issue(s)

## Testing

- Steps to reproduce the issue (if applicable)
- Steps to verify the fix
- Test environment (macOS version, hardware)

## Checklist

- [ ] Code formatted
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No breaking changes
```bash

---

## Building & Release Process

### Local Build

```bash

# 1. Clone and enter the repo

git clone https://github.com/Endfield_FineWine/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Install build dependencies

brew install gcc@13 python@3.11 cmake ninja libtool zlib openssl

# 3. Configure the build

export CROSSOVER_VERSION="26.3.0"
export WINE_CONFIG="wineconfig.sh"
export BUILD_DIR="./build"

# 4. Build

./scripts/build-wine.sh all
```bash

### Bottle Creation

The `swap-into-crossover.sh` script automates the replacement of the patched Wine binaries into a CrossOver bottle:

```bash

# Create a fresh bottle

./scripts/swap-into-crossover.sh

# The script:

# 1. Copies the patched Wine binaries into CrossOver.app/Contents/SharedSupport/CrossOver/

# 2. Updates the CXBottle configuration

# 3. Signs the bottle (if required)

# 4. Creates the final bottle at ~/Library/Application Support/CrossOver/Bottles/Arknights_Endfield/

```bash

### Release Process

1. **Build** the Wine with `--target-version=x86_64` (cross-over builds are x86_64 under Rosetta)
2. **Package** the bottle into a `.app` bundle
3. **Sign** the bottle (optional but recommended):
   ```bash
   codesign --force --deep --sign - CrossOver_Endfield_Patch.app
```python
4. **Upload** to the Gryphlink launcher (or distribute via your preferred method)
5. **Tag** a release tag in git (e.g., `v1.0.0-finewine`)
6. **Automated release** (CI/CD pipeline handles this)

### CI/CD Pipeline

The project uses GitHub Actions for automated testing and verification:

| Stage | Action | Trigger |
|-------|--------|----------|
| **Build** | Compile Wine, verify binaries load | `push` to `main` |
| **Unit Tests** | Run scripted unit tests (if any) | `push` to `main` |
| **Integration** | Launch Endfield in bottle, verify game runs | `push` to `main` |
| **Smoke Test** | Verify basic game functionality (login screen, menu navigation) | `push` to `main` |

**GitHub Actions Workflow** (`/.github/workflows/build-wine.yml`):

```yaml
name: Build Wine

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: macos-13
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: brew install gcc@13 python@3.11 cmake ninja libtool
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Verify build
        run: |
          ./scripts/launch-endfield.sh --quiet
```python

The CI pipeline ensures every commit produces a buildable Wine that can be tested locally.

---

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment.

### Workflow Overview

```text
┌─────────────┐
│   Push to   │
│   main/     │
└──────┬──────┘
       ▼
┌─────────────┐     ┌──────────────┐
│  Build Wine │────▶│  Smoke Test  │
│  (cross-over)│     │  (launch Endfield)│
└──────┬──────┘     └──────┬───────┘
       ▼                       ▼
┌─────────────┐     ┌──────────────┐
│  Unit Tests │     │  Integration  │
│  (if any)   │     │  (full game) │
└──────┬──────┘     └──────┬───────┘
       ▼                       ▼
┌─────────────┐     ┌──────────────┐
│  Package    │     │  Tag Release │
│  Bottle     │     │  (vX.Y.Z)    │
└─────────────┘     └──────────────┘
```text

### Automated Checks

- **Build verification** – Ensures the patched Wine compiles without errors
- **Binary sanity check** – Validates that the Wine binary is loadable and exposes expected symbols
- **Smoke test** – Launches the bottle and verifies the game can start (login screen visible)
- **Regression suite** – Periodic runs against known-good builds to catch regressions

### Release Process

1. **Branch protection** – Only `main` can be released
2. **Tagging** – Semantic versioning (e.g., `v1.0.0-finewine`)
3. **Artifact publishing** – Bottle packaged to `gh-pages` or distributed via Gryphlink
4. **Post-release verification** – Automatic smoke test on CI after release

---

## Contribution Guidelines

### Who Can Contribute

- Anyone with a working understanding of Wine development
- Contributors familiar with macOS-specific Wine quirks (Apple Silicon, Rosetta, SIP)
- Contributors interested in graphics pipeline optimization (D3DMetal, DXMT, MoltenVK)

### Setting Up Your Dev Environment

1. Fork the repository
2. Clone your fork
3. Install the prerequisites (see [Development Environment](#development-environment))
4. Create a dedicated branch for your work: `git checkout -b feature/my-change`
5. Make your changes following the [Coding Standards](#coding-standards--guidelines)
6. Write tests for new functionality
7. Submit a pull request with the [Pull Request Template](#contribution-guidelines))

### Pull Request Requirements

- **At least one test** added or updated (even if it's a smoke test)
- **Documentation** updated (README, API docs, or architecture docs)
- **No breaking changes** to the Wine API surface
- **CI passes** (build + smoke test)
- **Reviewed by at least one other contributor**

### Code Review Process

1. **Initial review** – Focus on correctness of the change and adherence to coding standards
2. **Functional review** – Verify the change doesn't break existing functionality
3. **Architecture review** – Ensure the change aligns with the overall project goals
4. **Approval** – Once all reviewers approve, merge to `main`

### Merge Strategy

- **Feature branches** → `main` (after review)
- **Hotfix branches** → `main` (after review)
- **Breaking changes** → Create a new release branch, merge to `main` via release branch

---

## Debugging & Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Game won't launch** | Wine binary not loaded | Run `xcrun wine --version`; ensure `wineloader` is in PATH |
| **Black
