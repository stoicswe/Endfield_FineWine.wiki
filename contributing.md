# Endfield_FineWine — Development Documentation

## 1. Development Environment Setup

### 1.1 Prerequisites

| Component | Requirements |
|-----------|--------------|
| **OS** | macOS 15 (Sequoia) or newer; tested on macOS 27.0 / 26.5 |
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **CrossOver** | Licensed version 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover) |

### 1.2 Build Dependencies

```bash

# Install Homebrew dependencies

brew install bison gnutls mingw-w64 meson pkg-config \
  freetype sdl2 molten-vk

# Verify bison version (must be ≥ 3.0)

which bison  # Must NOT be /usr/bin/bison
```bash

### 1.3 Repository Structure

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Directory layout

.
├── docs/                    # Comprehensive documentation
├── patches/                 # Wine patches (LGPL-2.1-or-later)
├── scripts/                 # Build/deploy/launch scripts
├── patcher-app/             # FineWine Patcher.app (SwiftPM GUI)
├── mod-injection/           # XXMI/EFMI mod research sub-package
└── README.md                # Quick-start overview
```bash

### 1.4 Environment Variables

```bash

# Required for building under Rosetta 2

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"  # or stock clang for 64-bit-only build
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

## 2. Coding Standards and Guidelines

### 2.1 General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **⚠️ VERIFIER CAUTION** marks adversarial fact-check corrections/refutations
- **macOS-specific unknowns** explicitly called out (primary evidence from Linux/Proton)
- All code follows LGPL-2.1-or-later for Wine portions
- Patches originating from dw-proton retain upstream authors' rights

### 2.2 Shell Script Conventions

```bash

# Error handling

set -euo pipefail

# Logging

log() { echo "[$(date +'%Y-%m-%dT%H:%M:%S')] $*" >&2; }

# Idempotent operations check for existing state before modifying

if [ -f "existing_file" ]; then
  log "Skipping - already exists"
else

# perform operation

fi
```css

### 2.3 Swift (Patcher-app) Conventions

- `PatchError` for clean failures with actionable messages
- `run("/usr/bin/codesign", ...)`-style helpers app-side only
- `CryptoKit.SHA256` for real hashes rather than size alone
- `run("/usr/bin/codesign", ...)` style — no signing needed for copied DLLs (not modified)
- Verification by size + real hash (`CryptoKit.SHA256`) rather than size alone

## 3. Project Structure and Architecture

### 3.1 High-Level Architecture

```bash
Arknights: Endfield
  │
  ├─ VMProtect/TenProtect "tpshell" protector (EndfieldBase.dll)
  │   └─ Fixed by Rosetta 2 signal handling fixes in signal_x86_64.c
  │
  ├─ ACE Anti-Cheat Expert
  │   ├─ User-mode: ACE-Base64.dll, ACE-Service64.exe
  │   └─ Kernel driver: ACE-BASE.sys (emulated via ntoskrnl backports)
  │
  └─ Graphics pipeline
      ├─ DXMT (D3D11 → Metal translation, recommended)
      ├─ D3DMetal (GPTK4 upgrade path)
      └─ DXVK + MoltenVK (experimental)
```python

### 3.2 Patch Set Overview

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. Two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,...}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

### 3.3 Module Swap Architecture

Instead of replacing entire CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

### 3.4 Graphics Backend Selection

CrossOver 26 exposes **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

- `CX_GRAPHICS_BACKEND` key in `cxbottle.conf` controls selection
- Extra toggles: `DXMT_ENABLE_NVEXT`, `D3DM_ENABLE_METALFX`, `WINEMSYNC`
- GPTK4 upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame-generation, HDR)

## 4. Testing Procedures

### 4.1 Test Coverage

- **Has Tests: True** — project includes comprehensive test suite
- Test scripts located in `scripts/` directory
- Key test scripts:
  - `scripts/test-msync-waitall.py` — MSync behavior validation
  - `scripts/01-capture-failure.sh` — debug log capture helper
  - `scripts/build-wine.sh` — build verification
  - `scripts/swap-into-crossover.sh` — deployment validation

### 4.2 Test Execution

```bash

# Run failure capture helper

./scripts/01-capture-failure.sh

# Test MSync behavior

python3 scripts/test-msync-waitall.py

# Verify build

./scripts/build-wine.sh all
```python

### 4.3 Test Results Documentation

All test outcomes documented in:
- `10-milestone-1-results.md` — actual failure signature capture
- `14-performance-on-16gb-macs.md` — measured performance data
- `graphics-performance.md` — backend comparison tables

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Workflows

Three active workflows documented in `.github/workflows/`:

| Workflow | Purpose |
|----------|---------|
| `build.yml` | Automated Wine build validation |
| `nightly.yml` | Nightly builds and deployments |
| `update-wiki.yml` | Wiki documentation generation |

### 5.2 CI Pipeline Stages

```yaml

# Simplified build workflow structure

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup dependencies
        run: brew install ...  # install build deps
      - name: Build Wine
        run: ./scripts/build-wine.sh all
      - name: Deploy to CrossOver
        run: ./scripts/swap-into-crossover.sh
      - name: Verify
        run: codesign --verify --deep --strict ...
```text

### 5.3 Nightly Builds

- Automated builds of latest release patcher
- Nightly releases ship `Arknights.Endfield.app.zip` — the double-clickable launcher alias
- Also includes latest patched Wine build

## 6. Contribution Guidelines

### 6.1 How to Contribute

1. **Fork the repository** and create a feature branch
2. **Run the roadmap milestones** in order (see Roadmap section)
3. **Submit PR** with clear description of changes
4. **Pass code review** (see Code Review Procedures)

### 6.2 Contribution Workflow

```bash

# 1. Fork and clone

git fork https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Create feature branch

git checkout -b feature/some-improvement

# 3. Make changes following conventions

# - Add/modify docs in docs/ directory

# - Modify patches in patches/ directory

# - Update scripts in scripts/ directory

# 4. Test your changes

./scripts/test-your-change.sh

# 5. Commit and push

git commit -m "feat: some improvement description"
git push origin feature/some-improvement

# 6. Open PR

# - Fill PR template

# - Link to related issues

# - Tag reviewers

```text

### 6.3 Code of Conduct

- Be respectful and inclusive
- Focus on technical discussion
- No harassment or discrimination
- Follow project's ethical guidelines (no in-game advantage, no DRM circumvention)

## 7. Debugging and Troubleshooting Tips

### 7.1 Common Failures and Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Version mismatch | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` which re-seals |
| **ACE "driver error 13"** | Patched ntdll.so/ntoskrnl.exe not loading | Verify swap paths; launch patched app only |
| **Launcher crashes immediately** | QtWebEngine renderer issue | Use `scripts/launch-endfield.sh` or direct `wine --cx-app` path |
| **White/blank screen after game update** | Renderer reset to Vulkan/DX12 | Re-select DirectX 11 via launcher dropdown or `-force-d3d11` |
| **Black screen on later launches** | Registry data corruption | Delete `HKCU\\Software\\Gryphline\\Endfield` via CrossOver → Run Command → `regedit` |
| **Game runs but ACE reports STOPPED** | Harmless watchdog timeout | See `14-ace-core-regression.md §13.9` — gameplay unaffected |

### 7.2 Debug Logging

```bash

# Lightweight: only error channels

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process,+module,+loaddll,+seh" --wait-children --cx-app "$TARGET"

# With GPTK4 and DXMT

DEBUG=1 CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

### 7.3 Capture Failure Logs

```bash

# Using the project's helper script

./scripts/01-capture-failure.sh

# Manual capture

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k  # kill existing wineserver first
```bash

## 8. Build and Release Processes

### 8.1 Build Process

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (if needed)

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### 8.2 Deployment

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual (auditable)

# 1. Copy CrossOver

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap modules

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Add rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix
