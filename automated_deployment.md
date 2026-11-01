# Endfield_FineWine Development Documentation

> **Arknights: Endfield on Apple Silicon** — A set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them. This repository enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine, addressing VMProtect/TenProtect protection, the ACE anti-cheat, and graphics translation.

---

## 1. Overview

### Project Description

**Endfield_FineWine** provides compatibility patches for running Arknights: Endfield on Apple Silicon Macs via CrossOver Wine. The project:

- Patches CrossOver's Wine to fix Rosetta 2 signal-handling bugs that block VMProtect/TenProtect and ACE anti-cheat
- Ports Linux dw-proton anti-cheat patches to CrossOver's Wine 11.0
- Surgically swaps only three patched Wine modules into a copy of CrossOver (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Provides build, deploy, bottle creation, and launch scripts
- Includes a GUI patcher application (FineWine Patcher.app)

### Scope & Ethics

> **What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### License Summary

| Component | License | Notes |
|-----------|---------|-------|
| Original tooling, scripts, documentation, patcher UI | GNU GPL-3.0-or-later | See `LICENSE` |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; retain upstream authors' rights |
| `stage2-dwproton/` patches | dw-proton (Dawn Winery) | Retain upstream authors' rights |
| Built artifacts (FineWine Patcher.app) | LGPL-2.1-or-later + Apache-2.0 (MoltenVK) | See `patcher-app/README.md` |

---

## 2. Development Environment Setup

### Hardware Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **RAM** | 16 GB minimum; 24 GB+ recommended |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). MacBook Air is **off-limits** due to no active cooling |

### Software Requirements

| Component | Version | Notes |
|-----------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 | Licensed, from codeweavers.com |
| **Xcode CLT** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh), Apple Silicon (`/opt/homebrew`) |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### Build Dependencies (Homebrew)

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Initial Environment Verification

```bash

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Verify Xcode CLT

xcode-select --install

# Verify Homebrew

brew --version

# Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```text

---

## 3. Project Structure

### Root Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI/CD and automation Python scripts
│   └── workflows/            # GitHub Actions workflows
├── docs/                     # Technical and user documentation
├── mod-injection/            # XXMI/EFMI modding research
├── patcher-app/              # FineWine Patcher.app (SwiftPM GUI)
├── patches/                  # Wine patches (LGPL-2.1-or-later)
├── scripts/                  # Build, deploy, bottle, launch scripts
├── tests/                    # Test suite
├── LICENSE
├── README.md                 # Quick start (user-facing)
└── CONTRIBUTING.md           # Contribution guidelines
```python

### Python Code Structure

| File | Purpose |
|------|---------|
| `tests/test-msync-waitall.py` | MSync wait-all behavior test |
| `.github/scripts/generate-wiki.py` | Wiki documentation generation |
| `.github/scripts/announce-discord-release.py` | Discord release announcements |
| `.github/scripts/validate-issue-version.py` | Issue version validation |
| `.github/scripts/post-bluesky-thread.py` | Bluesky release threads |
| `.github/scripts/update-issue-version-dropdowns.py` | Issue version dropdown updates |
| `.github/scripts/generate-release-notes.py` | Release notes generation |
| `patcher-app/scripts/check-telemetry-privacy.py` | Telemetry privacy check |

### Key Shell Scripts

| Script | Purpose |
|--------|---------|
| `scripts/build-wine.sh` | Build patched Wine (deps → fetch → apply → configure → build) |
| `scripts/swap-into-crossover.sh` | Deploy patched modules into CrossOver copy |
| `scripts/create-bottle.sh` | Create and configure the game bottle |
| `scripts/launch-endfield.sh` | Launch the game with proper graphics args |
| `scripts/notproton-register.sh` | Register FineWine in NotProton/Steam |
| `scripts/01-capture-failure.sh` | Capture failure logs for debugging |

---

## 4. Architecture

### High-Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### Core Components

#### 1. Rosetta 2 Signal-Handling Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

| Bug | Problem | Fix |
|-----|---------|-----|
| **Multi-byte NOP (`0F 1F`)** | Rosetta 2 raises illegal-instruction faults on valid `0F 1F` NOPs emitted by VMProtect, causing infinite SEH recursive fault loops | Decode instruction length and increment `RIP` past the instruction |
| **Privileged instruction (`mov cr3`)** | ACE driver reads CR3 as anti-VM probe; Rosetta generates invalid opcode instead of `#GP`, causing Wine to report wrong exception code | Inspect opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` |

#### 2. Anti-Cheat Port (dw-proton)

Ported from Linux dw-proton (Dawn Winery) to CrossOver's Wine 11.0:

- **17 `ntoskrnl.exe` backports:** Guarded mutex primitives, process/session metadata, token & security functions, bug check callbacks, memory & thread tracking
- **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return `int3` stubs, defeating tpshell hooks
- **`NtDelayExecution` QPC timing (`ntdll.so`):** Replaces relative waits with high-resolution QueryPerformanceCounter spin loops

#### 3. Surgical Module Swap

Only three core modules are swapped into CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### 4. LC_RPATH Correction

CrossOver's `ntdll.so` loads `cxcompatdb.so` which depends on `@rpath/libgnutls.30.dylib`. The minimal Wine build's `ntdll.so` lacks the required rpath, causing DirectX device creation failure (error `80004005`).

**Fix:**
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## 5. Build Process

### One-Shot Build

```bash
./scripts/build-wine.sh all
```bash

### Step-by-Step Build

```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only Wine under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# 5. Build with make -j

./scripts/build-wine.sh build
```bash

### Deploy into CrossOver

**Scripted (recommended):**
```bash
./scripts/swap-into-crossover.sh
```bash

**Manual deployment:**
```bash
APP="/Applications/CrossOver
