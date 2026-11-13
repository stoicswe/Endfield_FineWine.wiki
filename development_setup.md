# Endfield_FineWine — Development Documentation

Endfield_FineWine is a compatibility project that patches CrossOver's Wine to run *Arknights: Endfield* on Apple Silicon macOS. This repository contains **patches** (modifications to Wine), **build/deploy scripts** (shell), a **GUI patcher app** (Swift/SwiftUI), and **automation** (Python). It does not redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.

This guide is for contributors and maintainers. For end-user setup, see [`docs/installation.md`](docs/installation.md).

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)
3. [Project Structure and Architecture](#3-project-structure-and-architecture)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Contribution Guidelines](#6-contribution-guidelines)
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)
8. [Build and Release Processes](#8-build-and-release-processes)
9. [Code Review Procedures](#9-code-review-procedures)
10. [Development Tools](#10-development-tools)

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Requirement | Notes |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0. |
| **Rosetta 2** | Required for the x86_64 Wine build: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI). Licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Full Xcode** | Required only for building MoltenVK (`scripts/build-moltenvk.sh`). |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`). |
| **Swift toolchain** | Ships with Xcode; used for the patcher app (`swift build`, `swift test`). |
| **Python 3** | For the automation and test scripts. |

### 1.2 Clone and bootstrap

```bash
git clone https://github.com/<your-fork>/Endfield_FineWine.git
cd Endfield_FineWine

# Install build dependencies (bison, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps
```bash

### 1.3 Build the patched Wine (local)

```bash

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step (useful when a stage needs attention):

./scripts/build-wine.sh deps       # Homebrew toolchain
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

> **Build dashboard:** the scripts render a live terminal dashboard (step checklist, progress bars, log tail). Full logs land in `build/<step>.log`. Set `NO_UI=1` to force plain output (used by CI).

### 1.4 Build the patcher app (Swift)

```bash
cd patcher-app
swift build          # compile the FineWine Patcher
swift test           # run the Swift test suite (see §4)
```bash

To bundle a runnable `FineWine Patcher.app`:

```bash
./patcher-app/build-app.sh
```bash

### 1.5 ARM (experimental) build

CrossOver ARM support is experimental and targets a specific Wine base per preview. See [`docs/project-information/19-arm-wine-11.21.md`](docs/project-information/19-arm-wine-11.21.md).

```bash
ARM_WINE_TAG=wine-11.21 ./scripts/build-wine-arm.sh all
```python

---

## 2. Coding Standards and Guidelines

### 2.1 General principles

- **Match the surrounding style.** Each language area (shell, Swift, Python) has an established idiom; follow it.
- **Preserve licensing boundaries.** Patches under `patches/` are modifications to Wine and remain **LGPL-2.1-or-later**. Project tooling, scripts, and docs are **GPL-3.0-or-later**. Never relicense, and never bundle CrossOver/Wine/GPTK/game binaries.
- **Fail cleanly with actionable messages.** Tools should explain what went wrong and how to fix it, not abort mid-operation. This is an explicit convention in `patcher-app/README.md` and the swap scripts.
- **Idempotency.** Steps that edit user or bottle state (e.g. the mod-chain `d3dx.ini` edit) must be safe to re-run and revertible.

### 2.2 Shell scripts

- Start scripts with `set -euo pipefail` and a clear usage block.
- Back up before mutating, verify after. The module swap uses `mv`+`cp` (never in-place overwrite of a signed Mach-O) and re-seals the bundle before first launch.
- Provide both a **flag** and an **env var** for optional behavior (a flag wins), following the `swap-into-crossover.sh` convention (`--mod-chain` / `MOD_CHAIN`).
- Quote all path expansions; guard destructive operations.

```bash

# Good: guarded, backed up, verified

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
```python

### 2.3 Swift (patcher app)

- The app **mirrors the script's steps** — implement a step in `swap-into-crossover.sh` first, then port it to `PatcherEngine.swift`. This keeps the two implementations in lockstep.
- Use typed errors (`PatchError`) with actionable messages.
- Verify file operations by **size and a real hash** (`CryptoKit.SHA256`), not size alone, when the target is not a file the tool produced.
- Keep signing helpers (`run("/usr/bin/codesign", …)`) app-side only.

### 2.4 Python (automation and tests)

- Python is used for CI/reporting helpers (`.github/scripts/`) and tests (`tests/`, `patcher-app/scripts/`). Follow PEP 8; keep scripts single-purpose and dependency-light (the project declares no third-party runtime dependencies).
- Privacy-sensitive automation (e.g. `check-telemetry-privacy.py`) must fail loudly if telemetry/PII is detected.

### 2.5 Patches

- Each patch is a numbered, self-contained `.patch` file under `patches/`, grouped by target (`stage1-macos/`, `stage2-dwproton/`, `ace-core/`, `ARM/`).
- Document provenance: dw-proton patches retain upstream authorship and rights. See [`patches/README.md`](patches/README.md).
- Patches must apply cleanly (`git apply`) in series and compile. Note any that are x86_64-only (`#ifdef __x86_64__`) or arch-fragile.

### 2.6 Documentation conventions

The `docs/` tree tags confidence inline (`[confidence: high/medium/low]`), marks corrections with **⚠️ VERIFIER CAUTION**, and calls out macOS-specific unknowns explicitly. Follow these conventions when adding research or results docs.

---

## 3. Project Structure and Architecture

### 3.1 Repository layout

```text
Endfield_FineWine/
├── README.md                     # Quick start (user-facing)
├── LICENSE                       # GPL-3.0-or-later (tooling)
├── CONTRIBUTING.md               # Contribution guide
├── docs/                         # User guides + engineering write-up
│   ├── installation.md
│   ├── technical.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── notproton.md
│   └── project-information/      # Numbered research/results docs (00–19)
├── mod-injection/                # XXMI/EFMI mod-loading research
├── patches/                      # Wine patches (LGPL-2.1-or-later)
│   ├── x64/
│   │   ├── stage1-macos/         # Rosetta signal fixes
│   │   ├── stage2-dwproton/      # dw-proton ACE port + ace-core/
│   │   └── moltenvk/             # Patched MoltenVK
│   ├── ARM/                      # CrossOver ARM patches
│   └── README.md
├── scripts/                      # Build / swap / bottle / launch / capture
│   ├── build-wine.sh
│   ├── build-wine-arm.sh
│   ├── build-moltenvk.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── package.sh
│   ├── apply-modules.sh
│   ├── notproton-register.sh
│   ├── 01-capture-failure.sh
│   └── lib/
├── patcher-app/                  # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   ├── Tests/FineWinePatcherTests/
│   ├── scripts/                  # verify-app-payload.py, check-telemetry-privacy.py
│   ├── build-app.sh
│   └── README.md
├── tests/                        # test-msync-waitall.py
└── .github/
    ├── workflows/                # build.yml, nightly.yml, update-wiki.yml
    └── scripts/                  # CI automation (Python)
```python

### 3.2 How the compatibility layer works

The game was rated *"Installs, Will Not Run"* because three independent layers blocked it:

1. **VMProtect / TenProtect ("tpshell")** protector (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** anti-cheat (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / newer `ACE-CORE*.sys`)
3. **Graphics translation** (Unity IL2CPP via D3DMetal / DX11)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### 3.3 The surgical module swap

Rather than rebuilding all of CrossOver (which bundles proprietary components), the project builds a **minimal 64-bit-only Wine** and swaps **only the patched modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Backported NT kernel functions |

The `ace-core/` patch set additionally ships `lsass.exe` and a patched `wineboot.exe`, and (for token/directory kernel objects) a patched `wineserver`. All other libraries remain stock CodeWeavers binaries.

> **Critical `LC_RPATH` detail:** `ntdll.so` must carry `@loader_path/../../../lib64` (added via `install_name_tool`) so `cxcompatdb.so` can load `libgnutls.30.dylib` and apply the graphics backend. Without it, D3DMetal silently fails and DX11 device creation returns `80004005`. This is automated in `swap-into-crossover.sh`.

### 3.4 The two novel Rosetta fixes

Both live in `dlls/ntdll/unix/signal_x86_64.c`:

- **Bug 1 — multi-byte NOP (`0F 1F`):** Rosetta raises an illegal-instruction fault on valid multi-byte NOPs that VMProtect emits by the hundred-thousand. The fix decodes the instruction length and advances `RIP` past it.
- **Bug 2 — privileged instruction (`mov reg, cr3`):** ACE reads `CR3` as an anti-VM probe. Rosetta delivers an invalid-opcode fault where Linux delivers `#GP`; the fix inspects the opcode with `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` to match Linux.

Both are general CrossOver-on-Apple-Silicon bugs and are candidates for upstreaming to CodeWeavers (ref. WineHQ Bug 45083).

Full architecture: [`docs/technical.md`](docs/technical.md).

---

## 4. Testing Procedures

The project has automated tests at two levels: **Python** (payload verification, privacy, behavior) and **Swift** (patcher engine and mod-chain logic).

### 4.1 Python tests

```bash

# From the repo root

python3 -m pytest tests/                       # if pytest is available
python3 tests/test-msync-waitall.py            # run a test module directly
```python

Payload and privacy verification scripts double as CI gates:

```bash
python3 patcher-app/scripts/verify-app-payload.py <path-to-payload>
python3 patcher-app/scripts/check-telemetry-privacy.py
```python

### 4.2 Swift tests (patcher app)

```bash
cd patcher-app
swift test
```bash

The `ModChainTests` suite (9 tests) covers the mod-chain `d3dx.ini` edit: apply/re-apply idempotence, preservation of commented examples, user-chain replacement and restoration, missing-`[System]` error handling, **byte-identical revert** (LF and CRLF), and backend parsing.

### 4.3 Hardware / integration testing

Because the product is a Wine patch set, unit tests cannot prove the game runs. Integration testing is manual and hardware-bound:

1. Build and swap the patched Wine (§8).
2. Create a bottle and install the game via the Gryphline launcher.
3. Launch with **Launch with DirectX 11** and confirm the login screen renders.

Capture a failure log with the helper:

```bash
./scripts/01-capture-failure.sh

# or, for a specific channel set:

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```python

> **Note:** CrossOver's `bin/wine` is a Perl wrapper that overwrites an exported `WINEDEBUG`. Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), and use `CX_LOG` to capture the full log. See [`docs/project-information/10-milestone-1-results.md`](docs/project-information/10-milestone-1-results.md).

### 4.4 Writing tests for new automation

- Prefer pure, dependency-free Python for testable logic.
- For patcher features, add a Swift test that exercises apply → re-apply → revert and asserts byte-identical restoration.
- Record hardware test results (chip, macOS version, CrossOver build, outcome) in the relevant `docs/project-information/` file.

---

## 5. CI/CD Pipeline

Automation lives in `.github/workflows/` (with Python helpers in `.github/scripts/`). Three badges in the README map to the primary workflows.

### 5.1 Workflows

| Workflow | Purpose |
|---|---|
| **build.yml** | Builds the patched Wine (cold build ~1.5–2.5 h on the 3-vCPU CI runner) and validates the patch set applies and compiles. |
| **nightly.yml** | Scheduled nightly build to catch drift against upstream CrossOver/Wine and regressions. |
| **update-wiki.yml** | Generates the project wiki from the `docs/` tree (`generate-wiki.py`). |

### 5.2 CI automation scripts (`.github/scripts/`)

| Script | Role |
|---|---|
| `generate-release-notes.py` | Compose release notes from merged changes. |
| `generate-wiki.py` | Render `docs/` into wiki pages. |
| `announce-disc
