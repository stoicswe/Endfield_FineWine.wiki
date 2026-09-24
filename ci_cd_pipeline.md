# Endfield_FineWine — Development Documentation

> **Project Status:** ✅ Working (verified 2026-09-23 on M4 Pro / macOS 27.0 / CrossOver 26.3)  
> **Has Tests:** False (manual verification only)  
> **CI/CD:** True (GitHub Actions)

---

## 1. Development Environment Setup

### Hardware & OS Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) — **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk** | ~5 GB for build tree |
| **Time** | ~10 min on 10-core M4; 1.5–2.5 h cold on 3-VCI CI runner |

### Software Dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon path)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Contraband/homebrew/install/HEAD/install.sh)"

# CrossOver 26.3 (licensed, required for ABI match)

# Download from https://www.codeweavers.com/crossover

# Build dependencies (via Homebrew)

brew install bison mingw-w64 meson pkg-config flex
brew install freetype gnutls molten-vk sdl2
```bash

> **⚠️ Critical:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS system bison (2.3) on PATH, or configure fails after hours of compilation.

### Environment Variables (for manual builds)

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # if cx-llvm available
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

---

## 2. Project Structure & Architecture

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/
│       ├── build.yml                 # CI/CD: Wine builds
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki sync
├── patches/
│   ├── stage1-macos/                 # Rosetta 2 fixes (NOP skip, privileged instr)
│   └── stage2-dwproton/              # dw-proton ACE patches (int3, ntoskrnl, QPC)
├── scripts/
│   ├── build-wine.sh                 # Full build pipeline (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh        # Deploy patched modules + re-seal
│   ├── create-bottle.sh              # "Arknights Endfield" bottle setup
│   ├── launch-endfield.sh            # Game launcher with debug logging
│   └── 01-capture-failure.sh         # Failure capture helper
├── docs/
│   ├── installation.md               # User setup guide
│   ├── troubleshooting.md            # Common failures & fixes
│   ├── graphics-performance.md       # D3DMetal/DXMT/DXVK guidance
│   └── 00-14-*.md                    # Research/engineering archive
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
└── README.md
```text

### Architecture Overview

The project implements a **surgical module swap** into CrossOver:

1. **Build:** Custom x86_64 Wine under Rosetta 2 (not native arm64)
2. **Patch:** 3 core modules replaced:
  - `ntdll.so` — Rosetta signal fixes + `NtDelayExecution` QPC timing
  - `kernel32.dll` — `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` — 17 em-backports for ACE kernel API
3. **Deploy:** Ad-hoc code-signing + quarantine removal
4. **Runtime:** CrossOver provides D3DMetal/Metal + fonts/TLS; patched Wine handles anti-cheat

---

## 3. Coding Standards & Guidelines

### Shell Scripts (`scripts/`)

- Use `bash` with `set -euo pipefail`
- Verbose output for build steps
- Idempotent where possible (e.g., `UPDATE=1 ./scripts/create-bottle.sh`)
- Handle macOS-specific quirks (quarantine attributes, code-signing)

### Patches (`patches/`)

- Follow Wine coding style (K&R, `/* */` comments)
- Guard architecture-specific code with `#ifdef __x86_64__`
- Include upstream author attribution (dw-proton / Etaash Mathamsetty / Ziia Shi)
- Document macOS-specific divergences from Linux behavior

### Documentation (`docs/`)

- Use Markdown with confidence tags: `[confidence: high/medium/low]`
- Mark corrections with `⚠️ VERIFIER CAUTION` or `⚠️ VERIFIER CORRECTION`
- Distinguish Linux vs macOS behavior explicitly
- Link to primary sources (GitHub issues, WineHQ bugs, commit hashes)

### Python Scripts (`.github/scripts/`)

- Generate wiki from `docs/` markdown files
- Parse git tags for release notes
- Validate documentation structure

---

## 4. Testing Procedures

**Automated Tests:** None (Has Tests: False)

### Manual Verification Checklist

Since there are no automated tests, verification is manual and hardware-dependent:

1. **Build Verification**
   ```bash
   ./scripts/build-wine.sh all
   file build/wine-build64/dlls/ntdll/ntdll.so  # Must be Mach-O x86_64
```bash

2. **Swap Verification**
   ```bash
   ./scripts/swap-into-crossover.sh
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```javascript

3. **Runtime Verification**
  - Launch via `CrossOver_Endfield_Patch.app` (NOT stock CrossOver)
  - Verify "Launch with DirectX 11" reaches login screen
  - Check `DEBUG=1 ./scripts/launch-endfield.sh` for:
    - `set_graphics_backend using d3dmetal as the graphics backend`
    - No `c0000005` execute faults in `EndfieldBase.dll`
    - No `unimplemented function ntoskrnl.exe.*` errors

4. **Failure Capture (for bug reports)**
   ```bash
   ./scripts/01-capture-failure.sh

# Produces ~/endfield-debug/YYYYMMDD-HHMMSS/ with cxlog.txt

```bash

### Adversarial Verification Process

The project uses a documented adversarial review process:
- Each research doc includes `[confidence]` tags
- Verifier corrections are explicitly marked (`⚠️ VERIFIER CORRECTION`)
- Primary sources are required for all claims (no secondary sources alone)

---

## 5. CI/CD Pipeline

GitHub Actions workflows (`.github/workflows/`):

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| **build.yml** | Push/PR | Builds patched Wine, validates patches apply cleanly |
| **nightly.yml** | Schedule | Nightly builds against latest CrossOver source |
| **update-wiki.yml** | Push to main | Regenerates wiki documentation via `generate-wiki.py` |

### Build Workflow Details

The CI builds on a macOS runner (3 VCPU, limited cores):
- Cold build: 1.5–2.5 hours on CI runner
- Warm build: ~10 minutes on 10-core M4 local

**Key Environment:**
- macOS latest (Apple Silicon)
- Homebrew dependencies pre-installed
- CrossOver 26.3 source fetched from `media.codeweavers.com`

### Release Process

1. Tag release in git (e.g., `v1.0.0`)
2. `generate-release-notes.py` parses commits since last tag
3. `build-wine.sh` produces patched modules
4. `swap-into-crossover.sh` creates `CrossOver_Endfield_Patch.app`
5. `create-bottle.sh` prepares "Arknights Endfield" bottle
6. Upload `FineWine Patcher.app` to GitHub Releases

---

## 6. Contribution Guidelines

### What to Contribute

**Welcome:**
- PRs improving build/deploy scripts
- Packaging improvements (CXPatcher-style overlay)
- Testing on more chips/macOS versions
- Documentation corrections (with verifier tags)
- Upstreaming Rosetta fixes to CodeWeavers

**Not Welcome:**
- DRM circumvention attempts
- Game logic modifications
- Redistributing CrossOver/Wine/GPTK/game binaries

### Contribution Process

1. **Fork** the repository
2. **Branch** descriptively (`fix/ntoskrnl-stub`, `docs/correct-avx-claim`)
3. **Test** on actual Apple Silicon hardware (Intel/MacCloud won't catch Rosetta issues)
4. **Document** confidence levels for new findings
5. **Submit PR** with clear description of what was verified vs inferred

### Reporting Upstream

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs:
- Report to **CodeWeavers** with **Bug 45083** as reference
- Include the patch diff from `patches/stage1-macos/`
- Reference the WineHQ bug for context

---

## 7. Debugging & Troubleshooting

### Capture Failure Logs

```bash

# Full debug log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Manual capture with CX_LOG

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" --debugmsg "+seh,+virtual,+process" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

### Common Failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken signature seal | Re-run `swap-into-crossover.sh` or `codesign --force --sign - --preserve-metadata=entitlements` |
| White screen after game update | Renderer reset to Vulkan/DX12 | Use "Launch with DirectX 11" or `-force-d3d11` |
| `unityplayer.dll` error 1114 | Wrong D3DMetal DLLs injected | Restore stock `d3d11/d3d12/dxgi.dll` from CrossOver |
| ACE "driver error 13" | Patched modules not loading | Verify swap paths, launch patched app not stock |
| Memory pressure freeze | 16 GB Mac, swap exhausted | Quit other apps, lower texture quality |

### Debug Channels

CrossOver's
