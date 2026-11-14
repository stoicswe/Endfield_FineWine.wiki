# Endfield_FineWine — Development Documentation

This guide is for contributors and maintainers working on the **Endfield_FineWine** codebase. It covers environment setup, architecture, coding standards, testing, CI/CD, debugging, release, and review procedures.

Endfield_FineWine is a set of **patches to CrossOver's (LGPL) Wine**, plus **build/deploy scripts**, a **SwiftUI patcher app**, and **documentation** that together let *Arknights: Endfield* run on Apple Silicon macOS. The repository does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.

> **Scope & ethics:** This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention, and **no anti-cheat bypass**. The patches adjust the CrossOver environment so Endfield's ACE anti-cheat services run uninterrupted.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Building the Project](#4-building-the-project)
5. [Testing Procedures](#5-testing-procedures)
6. [CI/CD Pipeline](#6-cicd-pipeline)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Build & Release Process](#8-build--release-process)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Development Tools & Links](#11-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Requirement | Notes |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 and 27.0. |
| **Rosetta 2** | Required for the x86_64 Wine build: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (swapped modules must match the build's Wine 11.0 ABI). Licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Full Xcode** | Required only for building MoltenVK (`scripts/build-moltenvk.sh`). |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Python 3** | For CI/CD scripts and tests. |
| **Swift toolchain** | Ships with Xcode; the patcher app uses SwiftPM. |

### 1.2 Clone and bootstrap

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install the Wine build toolchain (bison, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps
```yaml

> **Toolchain gotcha:** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or `configure` fails with "Your bison version is too old" — often after a long build. Verify with `which bison` (must **not** be `/usr/bin/bison`).

### 1.3 Disk and time budget

- ~5 GB for the build tree.
- Wine build: ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner.

### 1.4 Environment variables used by the tooling

| Variable | Purpose |
|---|---|
| `NO_UI=1` | Force plain log output from build scripts (default is a live terminal dashboard). |
| `GPTK_DIR` | Path to a mounted GPTK DMG's `redist/lib/external` for optional D3DMetal install. |
| `SKIP_GPTK=1` | Rebuild the patched app with stock D3DMetal 3.0. |
| `MVK_VER` | Pin a MoltenVK release (`swap-into-crossover.sh` defaults to 1.4.2). |
| `MVK_ARCH` | Target arch for `build-moltenvk.sh` (e.g. `aarch64` for ARM). |
| `ARM_WINE_TAG` | Wine tag for the ARM build (`build-wine-arm.sh`, defaults to `wine-11.21`). |
| `ARM_PAYLOAD_DIR` | Override the ARM payload bundled by `build-app.sh`. |
| `MOD_CHAIN`, `MOD_BOTTLE`, `MOD_APP`, … | Mod-chain (EFMI) integration flags for `swap-into-crossover.sh`. |
| `DEBUG`, `GFXARGS`, `MSYNC`, `BACKEND`, `UPDATE`, `METAL_HUD` | Bottle/launch tuning for `create-bottle.sh` / `launch-endfield.sh`. |

---

## 2. Project Structure & Architecture

### 2.1 Repository layout

```text
Endfield_FineWine/
├── patches/                     # Wine source patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/        # Rosetta 2 signal fixes (our novel work)
│   │   ├── stage2-dwproton/     # dw-proton ACE port (misc/, em-backports/, ace-core/)
│   │   └── moltenvk/            # Patched MoltenVK (from mary-ext's fork)
│   ├── ARM/                     # CrossOver ARM patches (stage1-macos/, winemac-shim/)
│   └── README.md                # Patch inventory + licensing
├── scripts/                     # Build / deploy / bottle / launch / capture scripts
│   ├── build-wine.sh            # x86_64 Wine build (deps→fetch→apply→configure→build)
│   ├── build-wine-arm.sh        # ARM64 Wine build
│   ├── build-moltenvk.sh        # MoltenVK build (needs full Xcode)
│   ├── swap-into-crossover.sh   # Deploy modules into a CrossOver copy + re-seal
│   ├── create-bottle.sh         # Create the "Arknights Endfield" bottle
│   ├── launch-endfield.sh       # Direct launch (unsupported; reference only)
│   ├── notproton-register.sh    # Steam/NotProton integration
│   ├── package.sh / apply-modules.sh
│   ├── 01-capture-failure.sh    # Failure-log capture helper
│   └── lib/                     # Shared helpers (e.g. menu-helper.sh)
├── patcher-app/                 # FineWine Patcher.app (SwiftUI, SwiftPM)
│   ├── Sources/FineWinePatcher/ # PatcherEngine.swift, ModChain.swift, ContentView.swift, ...
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/                 # verify-app-payload.py, check-telemetry-privacy.py
│   └── README.md                # Includes LGPL corresponding-source offer
├── tests/                       # Python tests (e.g. test-msync-waitall.py)
├── docs/                        # User guides + engineering write-up (see docs/README.md)
├── mod-injection/               # XXMI/EFMI mod-loading research (docs only)
├── research/                    # Compatibility-layer research notes
└── .github/
    ├── workflows/               # build.yml, nightly.yml, update-wiki.yml
    └── scripts/                 # Python automation (release notes, wiki, Discord/Bluesky)
```python

### 2.2 How it works (solution architecture)

Endfield was rated *"Installs, Will Not Run"* because three independent layers blocked it:

1. **VMProtect / TenProtect ("tpshell") protector** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys`
3. **Graphics translation** — Unity IL2CPP rendering via D3DMetal / DX11

The solution combines **two novel Rosetta 2 signal-handling fixes**, a **port of the Linux dw-proton anti-cheat patches**, **dynamic linker `LC_RPATH` corrections**, and a **surgical module swap** into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 2.3 The surgical module swap

Rather than rebuilding all of CrossOver (which bundles proprietary components), the project builds a **minimal 64-bit-only Wine** and swaps **only the patched modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Backported NT kernel functions |
| `lsass.exe` | *(new file)* | ACE-CORE process-list check (stub) |
| `wineboot.exe` | `lib/wine/...` | Starts the `lsass.exe` stub |
| `wineserver` | `bin/wineserver` + `CrossOver-Hosted Application/wineserver` | Token/directory kernel objects, cross-process notify routing |

> **Critical `LC_RPATH` detail:** CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` (which configures graphics backends). Because our minimal build lacks the custom rpath, `install_name_tool -add_rpath "@loader_path/../../../lib64"` must be applied — otherwise `cxcompatdb.so` silently fails to load and D3DMetal falls back to wined3d (error `80004005`). This is automated in `swap-into-crossover.sh`.

### 2.4 The patcher app

`patcher-app/` is a SwiftUI/SwiftPM app that mirrors the shell scripts' steps for end users (module swap + re-seal, optional GPTK4 install, bottle creation, D3DMetal repair, EFMI mod-chain). The repository convention is: **implement a step in the script first, then port it to the app.**

---

## 3. Coding Standards & Guidelines

### 3.1 General principles

- **Match the surrounding style.** Each language area (Shell, Python, Swift, C patches) has its own established conventions — follow the file you are editing.
- **Preserve licensing boundaries.** Patches under `patches/` are modifications to Wine and remain **LGPL-2.1-or-later**. Do not relicense them. Tooling/scripts/docs are **GPL-3.0-or-later**. Bundled MoltenVK is **Apache-2.0**.
- **Never bundle proprietary artifacts.** CrossOver DLLs, GPTK, and the game must never be committed or shipped in a release. The mod-chain step, for example, copies CrossOver's backend `d3d11.dll` from the user's own install at patch time.
- **Back up before edit, verify after.** Any in-place edit of a user's file (e.g. EFMI's `d3dx.ini`) must be idempotent, keep a `.cxorig` backup, and support byte-identical revert.

### 3.2 Shell scripts

- Start with `#!/usr/bin/env bash` and `set -euo pipefail`.
- Use `NO_UI=1`-aware logging so piped/CI output degrades to plain logs; always write full output to `build/<step>.log`.
- Prefer `mv` + `cp` over in-place overwrites for signed Mach-O files (in-place copies leave a stale kernel signature cache → `Code Signature Invalid`).
- Quote all path expansions; guard optional phases behind env flags so default behavior is unchanged.

### 3.3 Python (CI/CD automation)

- Target Python 3; keep scripts in `.github/scripts/` and `patcher-app/scripts/` self-contained with a `main()` entry point.
- `check-telemetry-privacy.py` is a **privacy gate** — treat any change to telemetry/announcement scripts (`post-bluesky-thread.py`, `announce-discord-release.py`) as sensitive and review carefully.
- Validate all issue-template inputs (`validate-issue-version.py`, `update-issue-version-dropdowns.py`) against the supported-version list.

### 3.4 Swift (patcher app)

- Follow Swift API Design Guidelines; use `PatchError` for clean, actionable failures.
- Verification uses real hashes (`CryptoKit.SHA256`), not size alone, because chain targets are files the project does not produce.
- Keep signing helpers (`run("/usr/bin/codesign", …)`) app-side only.
- The app must **never** edit `d3dx.ini` outside the `[System]` section, auto-change `CX_GRAPHICS_BACKEND`, or bundle CrossOver DLLs.

### 3.5 C (Wine patches)

- Patches must apply cleanly with `git apply` and compile. Number patches in **apply order** within each series.
- Keep Endfield-specific work in FineWine's `patches/` — **do not upstream anti-cheat research to dw-proton** (their `AGENTS.md` forbids it).
- Note architecture guards: the int3 dispatcher spoof is `#ifdef __x86_64__` and does not compile for native ARM64.

### 3.6 Documentation conventions

- Confidence is tagged inline as `[confidence: high/medium/low]` where it matters.
- `⚠️ VERIFIER CAUTION` marks a place where fact-checking downgraded or corrected a claim.
- Numbered docs `00`–`09` are research-phase archives; `10`+ track implementation results.

---

##
