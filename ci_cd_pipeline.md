# Endfield_FineWine — Developer Documentation

Endfield_FineWine is a compatibility project that patches CodeWeavers CrossOver's Wine to run **Arknights: Endfield** on Apple Silicon macOS. It combines two novel Rosetta 2 signal-handling fixes, a port of the Linux **dw-proton** anti-cheat patches, dynamic-linker rpath corrections, and surgical module replacement into CrossOver.

This guide is for **contributors and maintainers**. For end-user setup, see [`docs/installation.md`](docs/installation.md).

> **Scope & ethics:** This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention, and **no anti-cheat bypass**. The project adjusts the CrossOver environment so Endfield's ACE anti-cheat services run uninterrupted. Running the game in an unsupported configuration may violate its Terms of Service; that risk is the user's.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)
2. [Project Structure & Architecture](#2-project-structure--architecture)
3. [Coding Standards & Guidelines](#3-coding-standards--guidelines)
4. [Testing Procedures](#4-testing-procedures)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Build & Release Process](#6-build--release-process)
7. [Debugging & Troubleshooting](#7-debugging--troubleshooting)
8. [Code Review Procedures](#8-code-review-procedures)
9. [Contribution Guidelines](#9-contribution-guidelines)
10. [Development Tools & Links](#10-development-tools--links)

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Requirement | Notes |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not** supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Rosetta 2** | Required — the patched Wine is x86_64: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (swapped modules must match the build's Wine 11.0 ABI), licensed |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB build tree; ~10 min on a 10-core M4, 1.5–2.5 h cold on the 3-vCPU CI runner |

### 1.2 Clone and bootstrap

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install build dependencies (bison, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps
```bash

> **Toolchain note:** Endfield is 64-bit only, so the build produces a **64-bit-only Wine** using the standard toolchain. The (now-unavailable) patched CrossOver `cx-llvm` / `win32on64` compiler is **not** needed. See [`docs/project-information/04-building-crossover-wine.md`](docs/project-information/04-building-crossover-wine.md).

### 1.3 Full local build

```bash

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step (useful when something needs attention):

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```python

The build scripts render a live terminal dashboard (step checklist, progress bars, log tail). Full logs land in `build/<step>.log`. For piped output / CI, set `NO_UI=1` to force plain logs.

### 1.4 Deploy into a CrossOver copy

```bash
./scripts/swap-into-crossover.sh   # -> /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh         # create the "Arknights Endfield" bottle
```bash

### 1.5 Patcher app (Swift / SwiftPM)

The GUI equivalent lives in `patcher-app/`. It requires full Xcode (not just CLT) for the MoltenVK build path.

```bash
cd patcher-app
swift build          # build the patcher
swift test           # run the Swift test suite (see §4)
```bash

---

## 2. Project Structure & Architecture

### 2.1 Repository layout

```bash
Endfield_FineWine/
├── scripts/                 # Build, swap, bottle, launch, capture shell scripts
│   ├── build-wine.sh        # deps -> fetch -> apply -> configure -> build
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh   # (unsupported direct launch, kept for reference)
│   ├── build-moltenvk.sh
│   ├── notproton-register.sh
│   └── 01-capture-failure.sh
├── patches/                 # Wine patches (LGPL-2.1-or-later; dw-proton provenance)
│   ├── x64/stage1-macos/    # The two novel Rosetta 2 signal fixes
│   ├── x64/stage2-dwproton/ # Ported dw-proton ACE patches + ace-core/
│   ├── x64/moltenvk/
│   └── ARM/                 # CrossOver ARM (experimental) patches
├── patcher-app/             # FineWine Patcher.app (SwiftPM)
│   ├── Sources/FineWinePatcher/
│   ├── Tests/FineWinePatcherTests/
│   └── scripts/             # verify-app-payload.py, check-telemetry-privacy.py
├── tests/                   # Python tests (e.g. test-msync-waitall.py)
├── docs/                    # User guides + engineering write-up
│   └── project-information/ # Numbered research/milestone docs
├── mod-injection/           # XXMI/EFMI mod-loading research
└── .github/
    ├── workflows/           # build.yml, nightly.yml, update-wiki.yml
    └── scripts/             # CI helper scripts (Python)
```python

### 2.2 How the compatibility layer works

Endfield was rated *"Installs, Will Not Run"* because it is blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell")** protector (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys`
3. **Graphics translation** — Unity IL2CPP rendering via D3DMetal / DXMT / Vulkan

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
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
| `wineboot.exe` | `.../x86_64-windows/` | Starts the `lsass.exe` stub |
| `wineserver` | `bin/wineserver` | Token/directory kernel objects for ACE-CORE |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

### 2.4 The `LC_RPATH` requirement

CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at startup to configure graphics backends. That library depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Because the minimal build lacks the custom rpath, the swap scripts inject it:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

Without this, `cxcompatdb.so` silently fails to load and rendering falls back to wined3d (error `80004005`). See [`docs/project-information/13-working-solution.md`](docs/project-information/13-working-solution.md).

### 2.5 The two novel Rosetta 2 fixes

Both live in `dlls/ntdll/unix/signal_x86_64.c`:

- **Bug 1 — multi-byte NOP faults:** VMProtect emits `0F 1F` NOPs by the hundred-thousand; Rosetta erroneously raises `EXC_BAD_INSTRUCTION`. The fix decodes the instruction length (mod/rm, SIB, displacement) and advances `RIP` past it.
- **Bug 2 — privileged instruction mis-classification:** ACE's `mov rbx, cr3` anti-VM probe should raise `#GP` → `EXCEPTION_PRIV_INSTRUCTION`, but Rosetta delivers an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`, causing "driver error 13". The fix inspects the opcode with `is_privileged_instr()` and delivers the correct exception code.

Both are general CrossOver-on-Apple-Silicon bugs and are candidates for upstreaming to CodeWeavers (reference: WineHQ Bug 45083).

---

## 3. Coding Standards & Guidelines

### 3.1 General principles

- **Minimal, surgical changes.** The build is intentionally minimal; patches should be the smallest self-contained change that fixes a specific, evidenced problem.
- **Evidence-tagged claims.** Documentation and code comments use inline confidence tags: `[confidence: high/medium/low]`, `⚠️ VERIFIER CAUTION`, and `⚠️ macOS unknown`. Preserve these when editing docs.
- **Never bundle proprietary artifacts.** CrossOver, Wine, Apple's GPTK, MoltenVK, and the game are never committed or redistributed. The patcher reads GPTK from a DMG the user supplies.
- **Licensing discipline.** Patches under `patches/` are modifications to Wine and remain **LGPL-2.1-or-later** — they cannot be relicensed. Original tooling/scripts/docs are **GPL-3.0-or-later**. Do not mix the two.

### 3.2 Shell scripts (`scripts/`)

- Start with `#!/usr/bin/env bash` and `set -euo pipefail`.
- Honor the `NO_UI=1` convention so output is CI-friendly (plain logs vs. the interactive dashboard).
- Always write full step output to `build/<step>.log`.
- **Back up before mutating, verify after.** Any edit to a signed bundle or a config file (e.g. `d3dx.ini`) must back up first and verify afterward — never rewrite a managed file wholesale.
- Prefer `mv`+`cp` over in-place overwrites for files inside a signed `.app` (in-place edits leave a stale kernel signature cache → `Code Signature Invalid`).

### 3.3 Python (CI scripts, tests, patcher helpers)

- Target the Python version pinned in CI; keep scripts dependency-light (the project declares no runtime Python dependencies).
- CI helper scripts under `.github/scripts/` and `patcher-app/scripts/` should be deterministic and idempotent (safe to re-run).
- The telemetry-privacy check (`check-telemetry-privacy.py`) is a guardrail — treat failures as blocking.

### 3.4 Swift (`patcher-app/`)

- The app **mirrors the shell script's steps** — implement a step in `swap-into-crossover.sh` first, then port it to `PatcherEngine.swift`. This is a documented repository convention.
- Use typed errors (`PatchError`) with actionable messages.
- Verify file operations by **size + a real hash** (`CryptoKit.SHA256`), not size alone, when the target is not a file the tool produces.
- Never bundle CrossOver DLLs in `Resources/payload/`.

### 3.5 Patches (`patches/`)

- One logical change per patch file, named `NNNN-short-description.patch`.
- Patches must apply cleanly (`git apply`) against the pinned CrossOver 26.3 / Wine 11.0 tree and compile.
- Note the provenance and license header; dw-proton-origin patches retain upstream authors' rights.
- Do **not** upstream Endfield-specific work to dw-proton (their `AGENTS.md` forbids it) — keep it in this repo's `patches/`.

### 3.6 Documentation (`docs/`)

- Numbered docs `00`–`09` are the research-phase archive; `10`+ track implementation results. The unnumbered pages (`installation.md`, `graphics-performance.md`, `troubleshooting.md`) are user-facing guides.
- Keep confidence tags and verifier cautions intact — several are load-bearing.
- The wiki is generated from these pages by `.github/scripts/generate-wiki.py`.

---

## 4. Testing Procedures

The project has **two test surfaces**: a Python test suite and a Swift test suite, plus hardware validation (which cannot be automated in CI).

### 4.1 Python tests

```bash

# From the repo root

python -m pytest tests/            # e.g. test-msync-waitall.py
```python

The Python tests cover pure-logic helpers (for example, the `msync` wait-all behavior). Run them before opening a PR that touches `scripts/` or `.github/scripts/`.

### 4.2 Swift tests (patcher app)

```bash
cd patcher-app
swift test
```python

Notable suites:

- `ModChainTests.swift` — 9 tests covering the EFMI mod-chain feature: apply/re-apply idempotence, commented-example preservation, user-chain replacement + restore, missing-`[System]` error, byte-identical revert, CRLF preservation, and backend parsing.

### 4.3 Patcher payload verification

```bash
python patcher-app/scripts/verify-app-payload.py <path-to-patched-app>
python patcher-app/scripts/check-telemetry-privacy.py
```python

`verify-app-payload.py` confirms the patched app carries exactly the expected modules; `check-telemetry-privacy.py` guards against accidental telemetry in the shipped app.

### 4.4 Hardware validation (manual, not in CI)

Because the real target is a Mac running the game, the decisive tests are manual. Use the failure-capture helper to produce logs for a bug report:

```bash

# Capture a full CrossOver log for a failing launch

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/01-capture-failure.sh
```bash

Key manual checks after any change:

1. **Unmodded game still reaches login** — confirms no regression in the ACE path.
2. **No `KeBugCheckEx` in the log** — the ACE-CORE regression checks (`0x65636157` "Wace", `0x65636154` "Tace").
3. **Graphics backend engaged** — log shows `set_graphics_backend using d3dmetal as the graphics backend` (or `dxmt`).
4. **DLSS/upscaler behavior** — with stock DXMT 0.80, use TAAU/FSR3 (DLSS is broken until the NGX fix).

> **CrossOver's `bin/wine` is a Perl wrapper** that overwrites an exported `WINEDEBUG`. Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), or set `CX_LOG` for a full log. See [`docs/project-information/10-milestone-1-results.md`](docs/project-information/10-milestone-1-results.md).

---

## 5. CI/CD Pipeline

CI is defined in `.github/workflows/`. The README surfaces three badges: **build**, **nightly**, and **Generate Wiki Documentation**.

### 5.1 Workflows

| Workflow | File | Purpose |
|---|---|---|
| **build** | `.github/workflows/build.yml` | Build the patched Wine on a macOS runner (cold build ~1.5–2.5 h on the 3-vCPU runner) |
| **nightly** | `.github/workflows/nightly.yml` | Scheduled build to catch upstream/CrossOver drift |
| **update-wiki** | `.github/workflows/update-wiki.yml` | Regenerate the project wiki from `docs/` |

### 5.2 CI helper scripts (`.github/scripts/`)

| Script | Role |
|---|---|
| `generate-release-notes.py` | Compose release notes from merged changes |
|
