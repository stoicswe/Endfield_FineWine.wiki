# Endfield_FineWine Development Documentation

**Arknights: Endfield on Apple Silicon macOS via custom-patched CrossOver Wine**

This documentation is intended for developers and maintainers working on the `Endfield_FineWine` project. It covers environment setup, project architecture, coding standards, testing, CI/CD, contribution procedures, debugging, build/release processes, and code review guidelines.

---

## 1. Project Overview

### What This Is

`Endfield_FineWine` is a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It enables **Arknights: Endfield** to run on Apple Silicon Macs by:

- Applying two novel **Rosetta 2 signal-handling fixes** in `dlls/ntdll/unix/signal_x86_64.c`
- Porting Linux **dw-proton** anti-cheat patches (ACE anti-cheat compatibility)
- Surgically swapping three patched Wine modules into a copy of CrossOver
- Providing build, deployment, bottle creation, and launch scripts

### Scope and Ethics

> **What this is:** a set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### License Summary

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | MIT | |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; retain upstream authors' rights |
| `stage2-dwproton/` patches | dw-proton (Dawn Winery) | Upstream authors' rights retained |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later / Apache-2.0 | Bundles patched Wine modules and MoltenVK |

---

## 2. Development Environment Setup

### 2.1 System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### 2.2 Installing Prerequisites

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### 2.3 Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.4 Verifying the Environment

```bash

# Check CrossOver version and bundled Wine

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify Wine architecture (must be x86_64 for Rosetta 2)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Check macOS and hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```text

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── project-information/
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 14-performance-on-16gb-macs.md
│       └── 15-launcher-qtwebengine-crash.md
├── mod-injection/
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/
│   ├── README.md
│   ├── stage1-macos/
│   ├── stage2-dwproton/
│   └── ace-core/
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   ├── 01-capture-failure.sh
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── patcher-app/
│   ├── README.md
│   └── Sources/
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```python

### 3.2 Technical Architecture

The solution combines three independent layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`) — fixed by Rosetta 2 NOP-skip
2. **ACE (Anti-Cheat Expert) Anti-Cheat** — fixed by dw-proton port and `ntoskrnl.exe` backports
3. **Graphics translation pipeline** — DXMT / D3DMetal / DirectX 11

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

### 3.3 Patch Architecture

Instead of replacing the entire CrossOver app, the project builds a **minimal 64-bit-only Wine** and swaps only three core modules:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### LC_RPATH / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). The minimal Wine build must have `@loader_path/../../../lib64` baked into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

### 3.4 Graphics Pipeline

**Recommended configuration (October 2026):**

| Setting | Value |
|---------|-------|
| CrossOver Backend | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| Launch Flag | `-force-d3d11` |
| GPTK Patch | v4 (Game Porting Toolkit 4) — highly recommended |
| Upscaling | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with
