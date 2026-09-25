# Endfield_FineWine — Development Documentation

> **Project:** Patches to CrossOver's (LGPL) Wine enabling **Arknights: Endfield** on Apple Silicon macOS.
> **Status:** ✅ Working (verified on Apple M4 Pro / M3, macOS 27.0 / 26.5, CrossOver 26.3).
> **License:** Scripts & docs — MIT · Patches — LGPL-2.1-or-later (Wine's license).

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, 1.5–2.5 h cold on a 3-vCPU CI runner. |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling, ~90 °C thermals, fully maxed CPU. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### 1.2 Installing Dependencies

```bash

# Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew toolchain

brew install bison mingw-w64 meson pkg-config flex git make

# Verify bison version (must be ≥3.0, NOT /usr/bin/bison)

which bison          # must resolve to /opt/homebrew/bin/bison
bison --version      # must show ≥3.0
```bash

### 1.3 Fork & Clone

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 1.4 Environment Variables

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.5 CrossOver Version Verification

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver   # must be Mach-O x86_64
```bash

> **Critical:** CrossOver **26.3** is required. The swapped Wine modules must match the build's Wine 11.0 ABI. A mismatch produces `"CrossOver.app is version X, expected 26.3"`.

---

## 2. Coding Standards and Guidelines

### 2.1 Patch Development

All patches are **Wine modifications** and must follow Wine's coding conventions:

- **Language:** C (plain portable C unless arch-specific).
- **Arch guards:** Any x86_64-specific code **must** be guarded by `#ifdef __x86_64__`. This is load-bearing — the build is an x86_64 Wine running under Rosetta 2.
- **Patch format:** Standard `git apply` unified diffs. All patches in `patches/` are verified to apply cleanly against CrossOver 26.3's Wine 11.0 source.
- **Naming convention:** Patches are organized into families:
  - `patches/stage1-macos/` — macOS-specific Rosetta fixes
  - `patches/stage2-dwproton/` — dw-proton anti-cheat port
  - `patches/moltenvk/` — MoltenVK graphics patches

### 2.2 Shell Script Conventions

Build and deployment scripts use **Bash** with strict error handling:

```bash

# !/usr/bin/env bash

set -euo pipefail   # fail on error, undefined variable, or pipe failure
```python

- All scripts live in `scripts/` and are executable (`chmod +x`).
- Script names follow the pattern `NN-descriptive-name.sh` (e.g., `01-capture-failure.sh`, `build-wine.sh`, `swap-into-crossover.sh`).
- Scripts accept environment variable overrides for configuration (e.g., `GPTK_DIR`, `UPDATE`, `GFXARGS`, `DEBUG`).

### 2.3 Documentation Conventions

- **Confidence tags:** Inline `[confidence: high/medium/low]` on all claims where certainty varies.
- **VERIFIER CAUTION:** Marks places where adversarial fact-checking downgraded, corrected, or refuted original research. **Do not skip these** — several are load-bearing.
- **macOS-specific unknowns** are called out explicitly, because nearly all primary evidence comes from Linux/Proton.
- Docs are numbered `00`–`09` (research phase) and `10`–`14` (implementation results). Unnumbered pages are user-facing guides.

### 2.4 Licensing

| Component | License | Notes |
|---|---|---|
| Scripts (`scripts/`) | MIT | |
| Documentation (`docs/`, README) | MIT | |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; cannot be relicensed as MIT |
| `stage2-dwproton/` patches | Upstream authors' rights | Originate from dw-proton (Dawn Winery) |
| Built artifacts | LGPL-2.1-or-later + Apache-2.0 | Bundled MoltenVK is Apache-2.0 |

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # CI build pipeline
│       ├── nightly.yml               # Nightly build pipeline
│       └── update-wiki.yml           # Wiki documentation update
├── docs/                             # Full engineering write-up (see index in README.md)
│   ├── 00-EXECUTIVE-SUMMARY.md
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
│   ├── installation.md
│   ├── technical.md
│   └── troubleshooting.md
├── patches/
│   ├── README.md
│   ├── stage1-macos/                 # Rosetta 2 NOP-skip + privileged-instruction fixes
│   └── stage2-dwproton/              # dw-proton anti-cheat port (17 ntoskrnl backports, int3 spoof, QPC)
├── scripts/
│   ├── 01-capture-failure.sh         # Debug log capture helper
│   ├── build-wine.sh                 # Full build pipeline (deps→fetch→patch→configure→build)
│   ├── swap-into-crossover.sh        # Deploy patched modules into CrossOver
│   ├── create-bottle.sh              # Create "Arknights Endfield" bottle
│   ├── launch-endfield.sh            # Game launch wrapper with -force-d3d11
│   ├── build-moltenvk.sh             # Build patched MoltenVK
│   └── package.sh                    # Package patched modules
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
├── patches/README.md                 # Patch inventory + licensing
├── scripts/README.md                 # Every script documented
├── CONTRIBUTING.md                   # Contribution guidelines
├── LICENSE                           # MIT (scripts/docs)
└── README.md                         # Quick start + project overview
```text

### 3.2 Architecture Overview

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement:

```text
Endfield.exe (Unity IL2CPP, 64-bit)
       │
       ▼
VMProtect/TenProtect Protector (EndfieldBase.dll)
       │  ── Rosetta Fix 1: Decode & skip 0F 1F NOP faults ──►
       │  ── Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION for mov cr3 ──►
       ▼
ACE Anti-Cheat (ACE-BASE.sys, ACE-Service64.exe)
       │  ── kernel32.dll int3 dispatcher spoof ──►
       │  ── ntoskrnl.exe 17 backported functions ──►
       │  ── ntdll.so NtDelayExecution via QPC ──►
       ▼
Unity Engine Renderer
       │  ── DirectX 11 mode ──►
       ▼
Apple D3DMetal (GPTK 3.0/4.0) → Metal Framework → Apple Silicon GPU
```text

### 3.3 The Surgical Module Swap

Instead of replacing the entire CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.4 The LC_RPATH Fix

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal build's `ntdll.so` only had `@loader_path/` — so `cxcompatdb.so` silently failed, no backend was applied, and d3d11 fell through to wined3d (error `80004005`).

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so` — now automated in `swap-into-crossover.sh`.

---

## 4. Testing Procedures

> **Note:** This project does **not** have an automated test suite (`Has Tests: False`). Verification is performed through manual end-to-end testing on real hardware.

### 4.1 Manual Verification Checklist

After building and deploying, verify each component:

```bash

# 1. Verify the patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✅ patched app verifies"

# 2. Verify swapped modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# 3. Verify the rpath was injected

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# 4. Verify the bottle configuration

defaults read ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

### 4.2 End-to-End Test

```bash

# Launch the game and verify it reaches the login screen

open /Applications/CrossOver_Endfield_Patch.app

# In the Gryphline launcher: select "Arknights Endfield" bottle → GRYPHLINK →

# dropdown next to Start → "Launch with DirectX 11"

```bash

**Expected result:** Game reaches the login screen within ~1–2 minutes. No `driver error 13`, no white screen, no stack overflow.

### 4.3 Debug Log Capture

```bash

# Lightweight: Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Manual: specific channels via --debugmsg

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "$TARGET"
```bash

> ⚠️ CrossOver's `bin/wine` is a **Perl wrapper** that overwrites `WINEDEBUG`. Use `--debugmsg` or `CX_LOG`, not `WINEDEBUG`.

### 4.4 Performance Verification

```bash

# Monitor memory, CPU, GPU

sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```python

**Expected on M4 Pro (24 GB):** ~60 FPS on Medium at 100% render scale. CPU maxed, ~90 °C thermals. Swap pressure significant — quit background apps.

---

## 5. CI/CD Pipeline

The project has CI/CD enabled (`Has CI/CD: True`) with three GitHub Actions workflows.

### 5.1 Workflow Overview

| Workflow | File | Purpose |
|---|---|---|
| **Build** | `.github/workflows/build.yml` | Builds the patched Wine from source |
| **Nightly** | `.github/workflows/nightly.yml` | Scheduled nightly builds |
| **Update Wiki** | `.github/workflows/update-wiki.yml` | Auto-generates wiki documentation |

### 5.2 Build Pipeline (`.github/workflows/build.yml`)

The build pipeline executes the full build sequence:

```yaml

# Simplified representation of
