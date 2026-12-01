# Endfield_FineWine — Development Documentation

> **Arknights: Endfield on Apple Silicon.** This repository holds two projects that share that goal:
> - **FineWine (standalone)** — a menu bar app with its own Wine runtime, no CrossOver required.
> - **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 so Arknights: Endfield's ACE anti-cheat runs on macOS.

> ⚠️ **Scope & ethics:** Both projects are provided as-is. Neither bypasses anti-cheat; they change the Wine environment so the game's own anti-cheat services run uninterrupted. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build Process](#build-process)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#ci-cd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Release Process](#release-process)
12. [Development Tools & Links](#development-tools--links)

---

## Project Overview

### What the Repository Contains

| Component | Description | Location |
|-----------|-------------|----------|
| FineWine (standalone) | Menu bar app managing Wine prefixes, runs Windows programs, makes Mac apps for each prefix | `finewine-app/` |
| FineWine Patcher | App that patches a licensed CrossOver 26.3 copy for Arknights: Endfield | `patcher-app/` |
| Build scripts | Wine build, module swap, bottle creation, launch helpers | `scripts/` |
| Patches | Wine patches (Rosetta fixes, dw-proton ACE ports, runtime patches) | `patches/` |
| Tests | Runtime tests, integration tests, failure capture | `tests/` |
| Documentation | Engineering write-ups, user guides, technical reference | `docs/` |
| CI/CD workflows | Build, nightly, wiki generation | `.github/workflows/` |

### Supported Platforms

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | 26.3 specifically (for the Patcher path). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | Apple Silicon, `/opt/homebrew` |

---

## Development Environment Setup

### 1. Prerequisites

Install the base toolchain:

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### 2. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```python

### 3. Build the Patched Wine (FineWine Patcher Path)

The build produces **x86_64 Wine binaries that run under Rosetta 2** — not native arm64 Wine. This is important because the dw-proton int3 hack is `#ifdef __x86_64__`-guarded and only compiles into an x86_64 build.

```bash

# One-shot build (deps → fetch → apply → configure → build, ~20–60 min)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### 4. Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh
```bash

This copies CrossOver.app, swaps in the patched modules, re-seals the bundle with an ad-hoc signature, verifies it, and places it as `/Applications/CrossOver_Endfield_Patch.app`.

### 5. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh
```bash

Then install the Gryphline launcher into the bottle via CrossOver → **Arknights Endfield** → *Install Application into Bottle*.

---

## Project Structure & Architecture

### Top-Level Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI helper scripts (issue versions, Discord announcements)
│   └── workflows/            # build.yml, nightly.yml, update-wiki.yml
├── docs/                     # User guides and engineering write-ups
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   └── project-information/  # Detailed engineering research (00–44)
├── finewine-app/             # FineWine standalone app (Swift)
├── patcher-app/              # FineWine Patcher.app GUI (SwiftPM)
├── patches/                  # Wine patch inventory
│   ├── x64/
│   │   ├── stage1-macos/     # Rosetta 2 signal fixes
│   │   └── stage2-dwproton/  # dw-proton ACE patches
│   └── ARM/                  # CrossOver ARM patches
├── scripts/                  # Build, swap, bottle, launch, capture scripts
├── tests/                    # Runtime and integration tests
│   ├── test-msync-waitall.py
│   ├── runtime/
│   └── ...
└── README.md                 # Quick start
```bash

### Architecture Overview

```bash
Endfield.exe (Unity IL2CPP, 64-bit)
    │
    ├─► Protector Armor (VMProtect/TenProtect "tpshell")
    │       └─► Rosetta Fix 1: 0F 1F NOP skip (signal_x86_64.c)
    │
    ├─► ACE Anti-Cheat
    │       ├─► Rosetta Fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION
    │       ├─► ntoskrnl.exe: 17 backported kernel routines
    │       ├─► kernel32.dll: KiUser*Dispatcher int3 spoof
    │       └─► ntdll.so: NtDelayExecution QPC timing
    │
    └─► Graphics (DXMT / D3DMetal / DXVK → Metal)
```javascript

### Key Architectural Decisions

1. **Surgical Module Swap:** Instead of replacing the entire CrossOver app, only three core modules are swapped:
  - `lib/wine/x86_64-unix/ntdll.so` — Rosetta signal fixes + QPC timing
  - `lib/wine/x86_64-windows/kernel32.dll` — int3 dispatcher spoof
  - `lib/wine/x86_64-windows/ntoskrnl.exe` — 17 NT kernel function backports

2. **LC_RPATH Fix:** `ntdll.so` needs `@loader_path/../../../lib64` baked in via `install_name_tool` so `cxcompatdb.so` can load `libgnutls.30.dylib` for D3DMetal initialization.

3. **Code Signing:** The outer bundle is re-sealed ad-hoc with `--preserve-metadata=entitlements`. Nested binaries keep CodeWeavers' signatures.

4. **Bundle Identifier:** Changed to `com.codeweavers.CrossOvEF` to isolate the patched environment from stock CrossOver.

---

## Coding Standards & Guidelines

### General Principles

- **No AI-written code in FEX patches:** FEX does not accept AI-written code; none of it goes upstream.
- **Local patches only:** FEX and Wine patches are local to this repository; they are not submitted upstream unless explicitly stated.
- **Minimal surface area:** The Wine build is intentionally minimal (no bundled fonts/TLS/graphics libs). Only three core modules are swapped into CrossOver.
- **Architecture-specific guards:** The int3 hack is `#ifdef __x86_64__`-guarded. It compiles only into x86_64 Wine under Rosetta 2.

### Swift (finewine-app / patcher-app)

- Follow Swift API Design Guidelines.
- Use `finewine-app/Sources/FineWineCore/` for core logic.
- Settings are stored in `finewine.json` per prefix.
- Capabilities are declared in `runtime.json` (format version 2).
- Environment variables use `FINEWINE_*` prefix.

### Python (scripts)

- Python 3 scripts in `patcher-app/scripts/` and `.github/scripts/`.
- Scripts must be executable and include shebangs.
- Error handling with clear exit codes.

### C (Wine patches)

- Follow Wine coding style.
- Plain portable C for `ntoskrnl.exe` backports (no arch guards).
- Architecture guards (`#ifdef __x86_64__`) where required (int3 spoof).
- Document the purpose of each patch in `patches/README.md`.

### Shell Scripts

- POSIX-compatible where possible; bash for CI scripts.
- Use `set -euo pipefail` in CI scripts.
- Provide `--help` for user-facing scripts.

### Documentation

- Markdown with proper heading hierarchy.
- Confidence tags inline: `[confidence: high/medium/low]`.
- `⚠️ VERIFIER CAUTION` marks claims that were downgraded or corrected.
- Link to related docs using relative paths.

---

## Build Process

### Wine Build Scripts

| Script | Purpose |
|--------|---------|
| `scripts/build-wine.sh` | Main Wine build orchestrator (deps, fetch, apply, configure, build) |
| `scripts/build-wine-arm.sh` | CrossOver ARM Wine build (Wine 11.21 target) |
| `scripts/build-finewine-runtime.sh` | Builds the FineWine standalone runtime |
| `scripts/build-fex.sh` | Builds FEX emulator for x64/x86 translation |
| `scripts/build-dxmt.sh` | Builds DXMT (D3D11→Metal) |
| `scripts/build-moltenvk.sh` | Builds MoltenVK |
| `scripts/build-mtld3d.sh` | Builds mtld3d (Direct3D 9→Metal) |
| `scripts/build-vkd3d-proton.sh` | Builds vkd3d-proton (Direct3D 12) |
| `scripts/build-kosmickrisp.sh` | Builds KosmicKrisp Vulkan driver (macOS 26+) |
| `scripts/build-gldirect.sh` | Builds GLDirect (OpenGL 1.x on Direct3D 9) |
| `scripts/build-dialog-answerer.sh` | Builds the dialog answerer helper |
| `scripts/build-steam-helper.sh` | Builds the Steam stand-in helper |
| `scripts/build-notification-helper.sh` | Builds the notification helper app |

### Build Steps

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64-bit-only, under arch -x86_64)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```bash

### Module Swap

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in patched modules (plus GPTK4 D3DMetal if `GPTK_DIR` is set)
3. Re-seals the bundle with ad-hoc signature
4. Verifies the bundle before first launch
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`

### Bottle Creation

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle
```bash

Options:
- `UPDATE=1` — Re-apply settings to an existing bottle
- `MSYNC=0 BACKEND=d3dmetal` — Disable MSync for problematic bottles
- `METAL_HUD=1` — Enable Metal Performance HUD overlay

---

## Testing Procedures

### Test Suite

The project has tests. Run the full runtime test suite:

```bash
scripts/test-finewine-runtime.sh
```bash

### Test Categories

| Test | Location | Purpose |
|------|----------|---------|
| MSync wait-all | `tests/test-msync-waitall.py` | MSync synchronization behavior |
| Icon generation | `tests/runtime/make-icons.py` | Runtime icon creation |
| Fullscreen | `tests/runtime/fullscreen.c` | Full-screen Space behavior |
| Shader activity | `tests/runtime/shader-activity-protocol.c` | Overlay sleep/wake protocol |
| File dialogs | `tests/runtime/file-dialogs.c` | Mac open/save panels |
| Mac look | `tests/runtime/mac-look.c` | Controls drawn as Mac controls |
| Native menus | `tests/runtime/native-menus.c` | Mac menus and combo boxes |
| Mac shell | `tests/runtime/mac-shell.c` | Dock progress and notifications |
| Mac dialogs | `tests/runtime/mac-dialogs.c` | Task dialogs, colour/font panels |
| IME keys | `tests/runtime/ime-keys.c` | Chinese input method key handling |
| Code rewrite | `tests/runtime/code-rewrite-silent.c` | FEX 16K page handling |
| 32-bit suite | `tests/runtime/suite32.c` | 32-bit program support (72 checks) |
| Media | `tests/runtime/media.c` | Media Foundation playback |
| Steam probe | `tests/runtime/steam-probe.c` | Steam stand-in helper |
| Dialog answerer | `tests/runtime/dialog-answerer.c` | Startup question handling |

### Running Specific Tests

```bash

# Full suite

scripts/test-finewine-runtime.sh

# Fullscreen test only

FINEWINE_TEST_FULLSCREEN=1 scripts/test-finewine-runtime.sh

# Notifications test

FINEWINE_TEST_NOTIFICATIONS=1 scripts/test-f
