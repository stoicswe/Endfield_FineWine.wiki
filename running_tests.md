# Endfield_FineWine — Development Documentation

**Project:** Endfield_FineWine  
**Description:** Compatibility patches and deployment tooling for running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.  
**Latest Release:** Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
**Tests:** Yes  
**CI/CD:** Yes  

---

## 1. Overview

Endfield_FineWine provides a set of **patches to CrossOver's (LGPL) Wine**, plus **scripts and documentation** to build and deploy them. The project enables Arknights: Endfield to run on Apple Silicon Macs by addressing three independent blocking layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### What this is

- A set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them.
- Compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention.

### What this is NOT

- Does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
- Does **not** bypass anti-cheat; it adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

> **⚠️ Warning:** These patches for CrossOver are provided as-is. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. Development Environment Setup

### 2.1 Hardware Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk** | ~5 GB for the build tree |
| **Build time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

> **⚠️ MacBook Air is OFF-LIMITS for development/testing.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### 2.2 Software Dependencies

| Tool | Purpose | Install Command |
|------|---------|-----------------|
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) | Download from vendor |
| **Xcode Command Line Tools** | Compiler, headers, build tools | `xcode-select --install` |
| **Homebrew** | Package manager for macOS | [brew.sh](https://brew.sh) |
| **bison** | Parser generator (must be ≥ 3.0, ahead of system bison 2.3 on PATH) | `brew install bison` |
| **mingw-w64** | Windows cross-compiler | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **pkg-config** | Library configuration | `brew install pkg-config` |
| **Python 3** | CI/CD and tooling scripts | Bundled with macOS / Homebrew |
| **Swift** | Patcher.app GUI development | Bundled with Xcode |

### 2.3 Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

### 2.4 Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `NO_UI=1` | Force plain log output instead of terminal dashboard (for piped output / CI) | `NO_UI=1 ./scripts/build-wine.sh all` |
| `DEBUG=light` | Wine errors only — cheap enough to leave on while playing | `DEBUG=light ./scripts/launch-endfield.sh` |
| `DEBUG=1` | Full CrossOver log — heavy | `DEBUG=1 ./scripts/launch-endfield.sh` |
| `GPTK_DIR` | Path to Apple GPTK4 `redist/lib/external` for optional D3DMetal upgrade | `GPTK_DIR="/Volumes/GPTK/redist/lib/external"` |
| `CX_LOG` | CrossOver log file path | `CX_LOG="$OUTDIR/cxlog.txt"` |
| `WINEMSYNC` | MSync toggle for bottle creation | `MSYNC=0 ./scripts/create-bottle.sh` |
| `BACKEND` | Graphics backend for bottle creation | `BACKEND=d3dmetal ./scripts/create-bottle.sh` |

---

## 3. Project Structure & Architecture

### 3.1 Directory Tree

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                      # Python CI/CD and automation scripts
│   │   ├── post-bluesky-thread.py
│   │   ├── validate-issue-version.py
│   │   ├── generate-wiki.py
│   │   ├── update-issue-version-dropdowns.py
│   │   ├── announce-discord-release.py
│   │   └── generate-release-notes.py
│   └── workflows/                    # GitHub Actions CI/CD
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/                          # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/                 # Novel Rosetta 2 signal-handling fixes
│   ├── stage2-dwproton/              # dw-proton ACE anti-cheat port
│   │   └── ace-core/                 # ACE-CORE regression fixes
│   └── README.md                     # Patch inventory + licensing
├── scripts/                          # Build, deploy, bottle, launch, capture scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── 01-capture-failure.sh
├── tests/                            # Test suite
│   └── test-msync-waitall.py
├── patcher-app/                      # FineWine Patcher.app GUI (SwiftPM)
│   ├── Sources/
│   ├── Tests/
│   └── README.md
├── docs/                             # User and engineering documentation
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── project-information/
├── mod-injection/                    # XXMI / EFMI modding research
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```python

### 3.2 Code Structure by Language

| Language | Files |
|----------|-------|
| **Python** | `.github/scripts/post-bluesky-thread.py`, `.github/scripts/validate-issue-version.py`, `.github/scripts/generate-wiki.py`, `.github/scripts/update-issue-version-dropdowns.py`, `.github/scripts/announce-discord-release.py`, `.github/scripts/generate-release-notes.py`, `tests/test-msync-waitall.py`, `patcher-app/scripts/check-telemetry-privacy.py` |
| **Shell** | `scripts/build-wine.sh`, `scripts/swap-into-crossover.sh`, `scripts/create-bottle.sh`, `scripts/launch-endfield.sh`, `scripts/01-capture-failure.sh` |
| **Swift** | `patcher-app/Sources/FineWinePatcher/` (PatcherEngine.swift, ContentView.swift, ModChain.swift, etc.) |
| **C** | Wine patches in `patches/` (signal_x86_64.c, kernel32/module.c, ntdll/unix/sync.c, ntoskrnl.exe/*) |

### 3.3 Technical Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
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

#### Core Components

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). Build scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

### 3.4 Licensing by Directory

| Directory | License | Notes |
|-----------|---------|-------|
| `scripts/`, `docs/`, `README.md` | MIT | |
| `patches/` | LGPL-2.1-or-later | Modifications to Wine; `stage2-dwproton/` retains upstream dw-proton authors' rights |
| `patcher-app/` payload | LGPL-2.1-or-later (patched Wine modules) + Apache-2.0 (MoltenVK) | See `patcher-app/README.md` for source offer |

---

## 4. Build Process

### 4.1 One-Shot Build

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)
```bash

### 4.2 Step-by-Step Build

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### 4.3 Deploy into CrossOver

**Scripted (recommended):**
```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Manual:** See `docs/installation.md` §2 for the manual swap procedure.

### 4.4 Create Bottle and Install Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into the bottle via CrossOver's GUI or command line.

### 4.5 Run the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_
