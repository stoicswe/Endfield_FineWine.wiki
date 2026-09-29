# Endfield_FineWine — Development Documentation

> **Project:** Patches to CrossOver Wine enabling Arknights: Endfield on Apple Silicon macOS  
> **Status:** ✅ Working (verified M4 Pro / macOS 27.0 / CrossOver 26.3)  
> **Tests:** None (project does not include automated tests)  
> **CI/CD:** Active (GitHub Actions)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** licensed (must match build ABI) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk/Time** | ~5 GB build tree; ~20–60 min build on M4 |

### 1.2 Toolchain Installation

```bash

# Core build tools

brew install bison mingw-w64 meson pkgconfig freetype gnutls molten-vk sdl2

# Verify bison version (must be ≥ 3.0, ahead of system bison 2.3)

which bison  # Must NOT be /usr/bin/bison
```bash

### 1.3 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive

# Confirm CrossOver version installed

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```python

---

## 2. Coding Standards and Guidelines

### 2.1 Shell Scripts (`scripts/`)

- Use `bash` with `set -euo pipefail` for error handling
- Quote all variable expansions: `"$VAR"`
- Use lowercase with underscores for local variables; UPPERCASE for environment exports
- Include usage comments at the top of each script
- Log actions to stderr; keep stdout clean for piping

**Example pattern:**
```bash

# !/usr/bin/env bash

set -euo pipefail

# script-name.sh — brief description

# Usage: script-name.sh [options]

LOG_DIR="${LOG_DIR:-./logs}"
mkdir -p "$LOG_DIR"

echo "→ Action description" >&2
```python

### 2.2 Python Scripts (`.github/scripts/`)

- Follow PEP 8
- Type hints where practical
- Use `#!/usr/bin/env python3` shebang
- Document dependencies in script header (project has no external deps)

### 2.3 Wine Patches (`patches/`)

- Patches are modifications to Wine source; follow Wine patch style
- Include `Author:` and `Date:` headers
- Document the bug/WineHQ bug number being fixed
- Stage 1 (Rosetta fixes): `patches/stage1-macos/`
- Stage 2 (dw-proton port): `patches/stage2-dwproton/`

### 2.4 Documentation Conventions

- Confidence tags: `[confidence: high/medium/low]` on claims
- Verifier corrections: `⚠️ VERIFIER CORRECTION:` for fact-check updates
- macOS-specific unknowns explicitly called out
- Numbered docs `00`–`09` = research phase; `10`–`14` = implementation results

---

## 3. Project Structure and Architecture

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/
│       ├── build.yml                # CI build
│       ├── nightly.yml              # Nightly builds
│       └── update-wiki.yml          # Wiki sync
├── patches/
│   ├── stage1-macos/                # Rosetta 2 bug fixes (NOP skip, privileged instr)
│   └── stage2-dwproton/             # dw-proton ACE patches (int3 spoof, ntoskrnl backports)
├── scripts/
│   ├── build-wine.sh                # Build patched Wine (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh       # Deploy into CrossOver copy + re-seal
│   ├── create-bottle.sh             # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh           # Game launcher with debug logging
│   └── 01-capture-failure.sh        # Failure log capture helper
├── docs/                            # Technical documentation & user guides
├── patcher-app/                     # FineWine Patcher.app GUI (SwiftPM)
└── README.md
```text

### 3.1 Architecture Overview

The solution is a **surgical module swap** into CrossOver:

1. **Build minimal 64-bit-only Wine** under Rosetta 2 (`arch -x86_64`)
2. **Swap 3 patched modules** into a CrossOver copy:
  - `ntdll.so` — Rosetta signal fixes + QPC timing
  - `kernel32.dll` — `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` — 17 kernel function backports
3. **Re-seal bundle** ad-hoc signature
4. **Create bottle** with D3DMetal + DLSS + MSync settings

---

## 4. Testing Procedures

> **Note:** This project does **not** include automated tests (`Has Tests: False`). Verification is manual.

### 4.1 Manual Verification Checklist

After `swap-into-crossover.sh`:

```bash

# 1. Verify bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Verify modules swapped

file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# 3. Check rpath on ntdll.so

otool -l .../ntdll.so | grep -A2 LC_RPATH

# 4. Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh
```bash

### 4.2 Failure Capture

```bash

# Capture full failure logs for bug reports

./scripts/01-capture-failure.sh

# Logs go to ~/endfield-debug/YYYYMMDD-HHMMSS/

```python

---

## 5. CI/CD Pipeline

The project uses GitHub Actions (`Has CI/CD: True`). Three workflows are defined:

### 5.1 Build Workflow (`.github/workflows/build.yml`)

- **Triggers:** Push to main, PRs
- **Purpose:** Validates the Wine build pipeline on macOS runners
- **Steps:**
  1. Checkout repository
  2. Install Homebrew dependencies
  3. Run `./scripts/build-wine.sh all`
  4. Run `./scripts/swap-into-crossover.sh`
  5. Verify signature and module presence

### 5.2 Nightly Workflow (`.github/workflows/nightly.yml`)

- **Triggers:** Scheduled (daily)
- **Purpose:** Builds against latest CrossOver source to detect upstream breakage
- **Artifacts:** Built Wine tarball, test logs

### 5.3 Wiki Update Workflow (`.github/workflows/update-wiki.yml`)

- **Triggers:** Push to main, manual dispatch
- **Purpose:** Regenerates wiki documentation via `.github/scripts/generate-wiki.py`
- **Depends on:** docs/ markdown files

### 5.4 Release Notes Generation

`.github/scripts/generate-release-notes.py` automates changelog creation from commit history and patch metadata.

---

## 6. Contribution Guidelines

### 6.1 How to Contribute

**Accepted contributions:**
- Improvements to build/deploy scripts
- Packaging enhancements (e.g., CXPatcher-style overlay)
- Testing on more chips/macOS versions
- Upstreaming Rosetta fixes to CodeWeavers (with Bug 45083 reference)
- Documentation corrections

**Not accepted:**
- Bundling CrossOver, Wine, GPTK, or the game
- DRM circumvention patches
- Game logic modifications

### 6.2 Patch Submission

1. Fork the repository
2. Create a feature branch from `main`
3. For Wine patches: test against CrossOver 26.3 source
4. Update relevant `docs/` file with findings
5. Submit PR with:
  - Description of the problem
  - Technical approach
  - Test results / verification steps

### 6.3 Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs. Report to **CodeWeavers** referencing WineHQ Bug 45083.

---

## 7. Debugging and Troubleshooting

### 7.1 Debug Logging

```bash

# Light logging (Wine errors only — safe during play)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+seh,+virtual,+process" ...
```bash

### 7.2 Common Failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| "CrossOver.app is version X, expected 26.3" | ABI mismatch | Install CrossOver 26.3 |
| "damaged and can't open" / exit 137 | Broken signature seal | Re-run `swap-into-crossover.sh` |
| ACE "driver error 13" | ntdll.so/ntoskrnl.exe not loading | Verify swap paths; launch patched app |
| White screen after update | Renderer reset to Vulkan/DX12 | Use "Launch with DirectX 11" |
| Black screen after FPS change | MoltenVK swapchain bug | Delete `vulkan_pso_cache.bin` |
| `unityplayer.dll` error 1114 | Wrong D3DMetal DLL placement | Restore stock CrossOver DLLs |

### 7.3 Diagnostic Commands

```bash

# Check swap status

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Verify signature

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app

# Check bottle config

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Memory pressure check (16 GB Macs)

memory_pressure | tail -1
sysctl vm.swapusage
```bash

---

## 8. Build and Release Processes

### 8.1 Building the Patched Wine

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step for debugging

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

**Output:** `build/wine-build64/` (64-bit-only Wine, x86_64 under Rosetta 2)

### 8.2 Deployment

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Creates: /Applications/CrossOver_Endfield_Patch.app

```bash

### 8.3 Bottle Creation

```bash

# Create bottle with D3DMetal + DLSS + MSync

./scripts/create-bottle.sh

# Update existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```python

### 8.4 Release Process

1. Build Wine and verify on target hardware
2. Run `./scripts/swap-into-crossover.sh`
3. Test launch to login screen
4. Generate release notes: `python3 .github/scripts/generate-release-notes.py`
5. Tag release with patcher.app binary
6. Upload to GitHub Releases

**Note:** The patcher.app bundles patched Wine modules (LGPL-2.1) and MoltenVK (Apache-2.0). CrossOver, GPTK, and the game are **not** included.

---

## 9. Code Review Procedures

### 9.1 Review Checklist

**For Wine patches:**
- [ ] Patch applies cleanly against CrossOver 26.3 Wine 11.0 source
- [ ] No unintended changes to graphics/audio subsystems
- [ ] `#ifdef __x86_64__` guards present for architecture-specific code
- [ ] Debug logging removed or made conditional for production
- [ ] License headers correct (LGPL-2.1-or-later for Wine patches)

**For scripts:**
- [ ] Idempotent where possible (safe to re-run)
- [ ] Proper error handling (`set -euo pipefail`)
- [ ] No hardcoded paths except where required by CrossOver bundle structure
- [ ] Quarantine attributes handled (`xattr -drs com.apple.quarantine`)

**For documentation:**
- [ ] Confidence tags on all claims
- [ ] VERIFIER CORRECTION markers for any fact-check updates
- [ ] macOS-specific unknowns explicitly stated
- [ ] Links to primary
