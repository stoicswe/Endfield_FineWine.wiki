# Endfield_FineWine — Development Documentation

## Project Overview

**Endfield_FineWine** provides a compatibility layer to run *Arknights: Endfield* on Apple Silicon macOS via a custom-patched CrossOver Wine. The project patches Wine to bypass VMProtect/TenProtect protector (`EndfieldBase.dll`) and ACE (Anti-Cheat Expert) anti-cheat, enabling the game to launch and render through Apple's D3DMetal/DXMT pipelines.

- **Status (2026-09-23):** ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and base M4 with 16 GB (playable, memory-limited).
- **Goal:** Enable Endfield to reach the login screen and be playable, with documented performance targets and settings.
- **Scope:** Compatibility work only — no game logic modification, no DRM circumvention, no in-game advantage.

> ⚠️ **Own your copies:** This project does not bundle CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You provide licensed copies under their respective licenses.

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro/Max (12+ core CPU, 16+ GB RAM) |
| **macOS** | 15 (Sequoia) or newer | 27.0 / 26.5 (tested) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | — |
| **CrossOver** | **26.3** licensed from CodeWeavers | — |
| **Xcode CLT** | `xcode-select --install` | — |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | — |
| **Disk / time** | ~5 GB build tree; ~20–60 min build | — |

### 1.2 Clone & Initial Setup

```bash

# Clone your fork (replace <your-fork-url> with your GitHub repo URL)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install Homebrew dependencies (see §4.3)

brew install bison gnutls mingw-w64 pkg-config flex

# Install Rosetta 2 (if not already)

softwareupdate --install-rosetta --agree-to-license
```yaml

### 1.3 Build Dependencies

The project builds a minimal 64-bit-only Wine from source. Required tools:

- `bison` (≥ 3.0; Homebrew's `bison` must be first on `PATH`)
- `flex`
- `mingw-w64` (for Windows headers/libraries)
- `pkg-config`
- `make`
- `git`

> ⚠️ **Critical:** Verify `which bison` resolves to a Homebrew-installed version (not `/usr/bin/bison` 2.3), or configure will fail.

---

## 2. Coding Standards and Guidelines

### 2.1 Markdown Conventions

- **Confidence tags** inline on claims: `[confidence: high/medium/low]`
- **⚠️ VERIFIER CAUTION** marks adversarially corrected or refuted findings
- **macOS-specific unknowns** called out explicitly (primary evidence is Linux/Proton)
- Numbered docs `00`–`09` were research-phase; `10`–`14` track implementation results
- Unnumbered user guides (`installation.md`, `graphics-performance.md`, etc.) are the primary reference

### 2.2 Code-Level Style (where applicable)

- Shell scripts: POSIX-compatible, `set -euo pipefail`, quoted variables
- Python scripts: `black`-formatted, type hints where practical
- Patch files: `git apply`-clean, descriptive commit messages
- Documentation: same conventions as parent `docs/` package (confidence tags, caution markers)

### 2.3 License Awareness

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license); `stage2-dwproton/` patches retain upstream authors' rights
- **Never bundle** CrossOver DLLs, Apple GPTK, or the game in releases

---

## 3. Project Structure and Architecture

```yaml
Endfield_FineWine/
├── .github/                # CI/CD workflows (build.yml, nightly.yml, update-wiki.yml)
├── docs/                   # Comprehensive engineering write-ups (13+ markdown files)
├── patches/                # Wine patches (LGPL; stage1-macos + stage2-dwproton)
├── scripts/                # Build/swap/bottle/launch/capture helper scripts
├── patcher-app/            # FineWine Patcher.app (SwiftPM GUI)
├── tests/                  # Unit/test scripts (test-msync-waitall.py)
├── LICENSE                 # MIT for scripts/docs
├── CONTRIBUTING.md         # Contribution guidelines
└── README.md               # Quick-start overview
```bash

### 3.1 Key Directories

| Directory | Purpose |
|---|---|
| `docs/` | In-depth technical architecture, research logs, troubleshooting, performance measurements |
| `patches/` | Patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe, etc.) |
| `scripts/` | CLI tools: `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `launch-endfield.sh` |
| `patcher-app/` | GUI equivalent of the shell scripts (mod chain, bottle config, etc.) |
| `tests/` | Integration test: `test-msync-waitall.py` |
| `.github/workflows/` | CI: nightly builds, wiki updates, release checks |

### 3.2 Architecture Overview

The solution combines:

1. **Two Rosetta 2 signal-handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`:
  - Skip multi-byte `0F 1F` NOPs that Rosetta erroneously faults on
  - Deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` privileged instructions
2. **Port of dw-proton anti-cheat patches** (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing)
3. **Surgical module swap** of only three core Wine modules into CrossOver:
  - `ntdll.so` (signal fixes + QPC)
  - `kernel32.dll` (int3 dispatcher spoof)
  - `ntoskrnl.exe` (em-backports)
4. **Graphics translation** via DXMT (`-force-d3d11`) or D3DMetal (GPTK4 optional)
5. **`LC_RPATH` injection** into `ntdll.so` to resolve `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal

> 📈 **Performance:** DXMT + `-force-d3d11` + GPTK4 achieves ~120 FPS on M4 Pro (Max settings), ~8–12 GB RAM. On 16 GB Macs, memory is the limit (not GPU).

---

## 4. Testing Procedures

### 4.1 Test Infrastructure

- **Unit/integration test:** `tests/test-msync-waitall.py` (validates MSync behavior)
- **Failure-capture helper:** `scripts/01-capture-failure.sh` (captures `CX_LOG` + debug channels)
- **Debug logging:** `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only) or `DEBUG=1` (full log)

### 4.2 Testing Workflow

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh    # creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# Then install Gryphline launcher via CrossOver GUI

# 4. Launch and verify

./scripts/launch-endfield.sh  # starts Endfield.exe with -force-d3d11

# 5. Capture failure logs if needed

./scripts/01-capture-failure.sh   # writes to ~/endfield-debug/<ts>/
```bash

### 4.3 Test Coverage

| Test Type | Scope | Command |
|---|---|---|
| **Build verification** | `build-wine.sh all` exits 0 | `./scripts/build-wine.sh all` |
| **Swap verification** | Patched app launches without "damaged" error | `./scripts/swap-into-crossover.sh && codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` |
| **Bottle configuration** | `cxbottle.conf` has expected backend/MSync keys | `sed -n 's/.*"CX_GRAPHICS_BACKEND" *= *"\\([^"]*\\)".*/\\1/p' ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf` |
| **Launch success** | Game reaches login screen | `./scripts/launch-endfield.sh` exits without crash; check for "login screen renders" in logs |
| **MSync behavior** | `test-msync-waitall.py` passes | `python tests/test-msync-waitall.py` |

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| **build.yml** | Push to `main` / pull request | Build patched Wine, run basic sanity checks |
| **nightly.yml** | Daily (02:00 UTC) | Nightly build of patched Wine + deploy to test machine |
| **update-wiki.yml** | Push to `main` | Regenerate wiki documentation from docs/ |

### 5.2 CI Check Expectations

- **Build succeeds** without configure/make errors
- **Patches apply cleanly** (`git apply --check` passes)
- **Swapped app code-signs** and verifies (`codesign --verify --deep --strict`)
- **Wine binary arch** is x86_64 (Rosetta 2 compatible)
- **No provenance xattr** left on patched app (or handled via `xattr -drs`)

### 5.3 Local CI Emulation

```bash

# Emulate CI build step locally

./scripts/build-wine.sh deps      # install dependencies
./scripts/build-wine.sh fetch   # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply   # apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build    # make -j$(sysctl -n hw.ncpu)
```bash

---

## 6. Contribution Guidelines

### 6.1 Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally
3. **Read** `CONTRIBUTING.md` (this file) and the relevant `docs/` files for the area you want to touch
4. **Run** the build/swap pipeline to verify your environment
5. **Make** changes in a feature branch (`git checkout -b feature/xxx`)
6. **Test** your changes end-to-end (build → swap → launch)
7. **Commit** with descriptive messages
8. **Push** and open a Pull Request

### 6.2 Pull Request Process

- **Title:** concise, imperative (`Add X support`, `Fix Y crash`)
- **Description:** summarize what, why, how; reference issues/bug numbers
- **Checklist:**
  - [ ] Build and swap pipeline verified
  - [ ] Tested on target hardware (or documented test plan)
  - [ ] No `com.apple.provenance` xattr on patched app (or handled)
  - [ ] Code-signing verified (`codesign --verify --deep --strict`)
  - [ ] Documentation updated (if user-visible behavior changed)
- **Review:** maintainers will review for:
  - Correctness against the engineering write-up
  - License compliance (no bundled proprietary assets)
  - Conflict with existing patches
  - Code quality and adherence to project conventions

### 6.3 Code of Conduct

- Be respectful and inclusive
- Assume good faith
- Keep discussions focused on the project
- Harassment or exclusionary behavior is not tolerated

---

## 7. Debugging and Troubleshooting

### 7.1 Common Failure Modes

| Symptom | Likely Cause | Fix |
|---|---|---|
| **"CrossOver_Endfield_Patch is damaged"** | Broken code-signature seal | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **White/blank screen after game update** | Renderer reset to DX12 | Re-select "Launch with DirectX 11" in
