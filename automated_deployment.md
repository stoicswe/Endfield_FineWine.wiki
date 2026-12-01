# Endfield_FineWine — Development Documentation

Endfield_FineWine runs **Arknights: Endfield** (and other Windows games) on Apple Silicon macOS. The repository holds two projects that share a Wine-based compatibility stack:

- **FineWine** — a standalone menu-bar app with its own ARM64 Wine runtime (FEX for x64, DXMT for D3D10/11, MoltenVK for Vulkan/D3D12). macOS 26+.
- **FineWine Patcher** — patches a copy of a licensed CrossOver 26.3 so Endfield's protection and the ACE anti-cheat run. macOS 15+.

> Both are provided as-is. Neither bypasses anti-cheat; they change the Wine environment so the game's own anti-cheat services run uninterrupted. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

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

### 1.1 Hardware and OS

| Requirement | Notes |
|---|---|
| Apple Silicon Mac (M-series) | Intel is not supported. |
| macOS 26+ | Required for the FineWine standalone runtime; the patcher runs on macOS 15+. |
| Xcode Command Line Tools | `xcode-select --install` |
| Homebrew (`/opt/homebrew`) | [brew.sh](https://brew.sh) |

### 1.2 Core toolchain

```bash

# Xcode CLT + Homebrew

xcode-select --install

# Build dependencies (bison must be >= 3.0 and ahead of system bison on PATH)

brew install bison mingw-w64 meson pkg-config git make flex
brew install freetype gnutls molten-vk sdl2

# Rosetta 2 (required by the patcher's x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license
```bash

> **bison warning:** Homebrew's `bison` must be first on `PATH` (`which bison` must NOT be `/usr/bin/bison`), or `configure` fails with "Your bison version is too old" — often after a long build.

### 1.3 Clone and bootstrap

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# One-shot dependency + source + patch + configure + build (~20–60 min)

./scripts/build-wine.sh all
```bash

Step-by-step (useful when something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

### 1.4 Application projects

The two apps are Swift Package Manager projects:

```bash

# FineWine Patcher (macOS 15+)

cd patcher-app && swift build && swift test

# FineWine standalone app

cd finewine-app && swift build && swift test
```text

---

## 2. Coding Standards and Guidelines

### 2.1 General principles

- **Compatibility work, not circumvention.** Changes make Wine look enough like Windows for the game's own protection/anti-cheat to proceed. Do not add in-game advantages, modify game logic, or defeat DRM. See the scope note in the README.
- **Minimal, surgical patches.** The build is intentionally minimal (no bundled fonts/TLS/graphics libs); only a few core modules are swapped into CrossOver, which provides everything else.
- **Pin everything.** Source archives and dependencies are pinned by version and checksum in `finewine-sources.lock`. Every new source gets a lock-file entry.
- **Document as you go.** Engineering write-ups live in `docs/project-information/`, in the order the work was done. Confidence is tagged inline (`[confidence: high/medium/low]`).

### 2.2 Patch conventions

- Patches live under `patches/` grouped by target: `x64/`, `ARM/`, `runtime/`, `fex/`, `dxmt/`, `moltenvk/`, `kosmickrisp/`, `vkd3d-proton/`, `mtld3d/`, `gldirect/`, `dxvk/`.
- Each patch carries a header naming its origin and, where applicable, the upstream commit and licence. Third-party patches (e.g. from dw-proton, Siliconium, MacGameFix, Mach9) keep their provenance.
- Number patches in **apply order**. Renumbering shifts every later patch — append new work at the end where possible.
- Every patch must apply cleanly with `git apply` to a fresh pinned tree; verify before committing.
- Do **not** upstream Endfield-specific anti-cheat work to dw-proton (their `AGENTS.md` forbids it). Keep it in `patches/`.

### 2.3 Swift style

- Follow standard Swift API Design Guidelines; prefer clear names over comments.
- Mirror the shell scripts in the patcher app: **specify a step once in the script, then port it to the app** (repository convention in `patcher-app/README.md`).
- Use typed errors (`PatchError`) with actionable messages; verify results with real hashes (`CryptoKit.SHA256`), not size alone.
- Never bundle CrossOver-owned or Apple GPTK files in the app payload or releases (licensing). Read them from the user's own install/DMG at patch time.

### 2.4 Python style

- Helper scripts under `.github/scripts/` and `scripts/lib/` follow PEP 8 with 4-space indentation and type hints where practical.
- Scripts must be idempotent and fail loudly with a clear message; CI depends on them.

### 2.5 Shell style

- Scripts are `set -euo pipefail`, use `arch -x86_64` where the x86_64 Wine build requires it, and expose both flags and environment variables (a flag wins).
- Guard destructive operations (bundle re-sealing, module swaps) with backups and post-conditions (`codesign --verify` before first launch).

---

## 3. Project Structure and Architecture

### 3.1 Repository layout

```python
Endfield_FineWine/
├── finewine-app/            # Standalone menu-bar app (SwiftPM, macOS 26+)
│   ├── Sources/FineWineCore/ # Prefix/runtime/launch logic
│   └── Tests/               # Swift unit + integration tests
├── patcher-app/             # FineWine Patcher.app (SwiftPM, macOS 15+)
│   ├── Sources/FineWinePatcher/
│   └── scripts/             # verify-app-payload.py, check-telemetry-privacy.py
├── scripts/                 # Build / swap / bottle / launch / capture scripts
│   └── lib/                 # Shared shell + python helpers, glib-pyshim
├── patches/                 # All Wine/runtime/graphics patches (see §2.2)
├── tests/                   # Runtime test programs (C) + runners
│   └── runtime/             # make-icons.py, per-feature .c tests
├── docs/                    # User guides + engineering write-ups
│   └── project-information/ # Numbered research/implementation docs
├── runtime-extras/          # steam-bridge, notification-helper, dialog-answerer, gldirect
├── mod-injection/           # XXMI/EFMI mod-loading research
└── .github/
    ├── scripts/             # update-issue-version-dropdowns.py, validate-issue-version.py,
    │                        #   announce-discord-release.py
    └── workflows/           # build.yml, nightly.yml, update-wiki.yml, build-finewine*.yml
```json

### 3.2 The compatibility stack

The patcher's x86_64 Wine runs under Rosetta 2; the standalone runtime is native ARM64 Wine with FEX for x64/32-bit programs.

```json
Windows API  →  Wine  →  (Rosetta 2 | FEX)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK + MoltenVK / KosmicKrisp  →  Metal
                     └─ sync:      MSync (Mach semaphores)
```bash

### 3.3 The three load-bearing layers

Endfield is blocked by three independent layers, each addressed by a specific part of the patch set:

1. **VMProtect / TenProtect ("tpshell") protector** (`EndfieldBase.dll`) — fixed by two novel Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:
  - **NOP skip:** Rosetta faults on multi-byte `0F 1F` NOPs; decode the length and advance `RIP`.
  - **Privileged-instruction classification:** `mov reg, cr3` must deliver `EXCEPTION_PRIV_INSTRUCTION`, not `EXCEPTION_ILLEGAL_INSTRUCTION`.
2. **ACE (Anti-Cheat Expert)** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-CORE*.sys`) — a port of the Linux dw-proton patches:
  - `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
  - 17 backported `ntoskrnl.exe` kernel routines
  - `NtDelayExecution` via QPC timing in `ntdll.so`
  - `lsass.exe` stub + `wineboot.exe` (ACE-CORE fix), plus MDL/section-view and notify-routine work
3. **Graphics translation** — Unity IL2CPP via D3DMetal / DXMT (DirectX 11 is the tested path; Vulkan works through patched MoltenVK).

### 3.4 The surgical module swap

Rather than replacing the whole CrossOver bundle, only these modules are swapped into a copy:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | backported NT kernel functions |
| `lsass.exe` / `wineboot.exe` / `wineserver` | various | ACE-CORE support (added later) |

**Critical detail — the `LC_RPATH` fix.** CrossOver's `ntdll.so` loads `cxcompatdb.so` (which applies the graphics backend), and that depends on `@rpath/libgnutls.30.dylib`. The minimal build lacks the rpath, so `install_name_tool -add_rpath "@loader_path/../../../lib64"` is baked in and the module is ad-hoc re-signed — otherwise D3DMetal silently falls back to wined3d (`80004005`).

### 3.5 FineWine runtime descriptions

The standalone app runs any Wine build described by a `runtime.json` (format v2). See [docs/finewine-runtime-format.md](docs/finewine-runtime-format.md) for the full field reference, capabilities, graphics backends, and placeholders.

---

## 4. Testing Procedures

Tests exist at three levels: **runtime C programs**, **Swift unit/integration tests**, and **native Metal/Vulkan tests**.

### 4.1 Runtime test suite

The main harness is `scripts/test-finewine-runtime.sh`. It builds and runs the C programs in `tests/runtime/` against a throwaway prefix, as ARM64, x64 (under FEX), and 32-bit where applicable.

```bash

# Full runtime suite (all sections)

./scripts/test-finewine-runtime.sh

# Full-screen / display-capture tests are opt-in (they cover the display briefly)

FINEWINE_TEST_FULLSCREEN=1 ./scripts/test-finewine-runtime.sh

# Notifications section is opt-in

FINEWINE_TEST_NOTIFICATIONS=1 ./scripts/test-finewine-runtime.sh
```text

Representative test programs and what they cover:

| Test | Area |
|---|---|
| `suite32.c` | 32-bit programs (72 checks: arithmetic, memory, threads, exceptions, DIB, child process) |
| `code-rewrite-silent.c` / `code-rewrite.c` | Self-modifying / rewritten code on 16K pages |
| `d3d11-clear.c`, `d3d12-clear.c`, `d3d9-draw.c` | Direct3D 10/11/12/9 rendering + present |
| `dlss-metalfx.c`, `dlss-d3d12.c` | DLSS-as-MetalFX at the NGX level |
| `file-dialogs.c`, `native-menus.c`, `mac-look.c`, `mac-shell.c`, `mac-dialogs.c` | Native Mac panels, menus, controls, Dock, dialogs |
| `ime-keys.c` | CJK input-method key handling |
| `media.c`, `media-wm.c`, `media-vp9.c` | Media Foundation / GStreamer / FFmpeg decode paths |
| `x64-stress.c`, `threads.c`, `scan-memory.c` | x64 emulation, thread creation, memory footprint |
| `streamline-gates.c`, `wintrust-finewine-nvngx.c` | NVIDIA Streamline / signed nvngx gate |

### 4.2 Native graphics tests

```bash

# MoltenVK ray tracing + MetalFX (no Wine)

./scripts/test-moltenvk-raytracing.sh

# KosmicKrisp / vkd3d-proton native tests live under build/kk-* (see docs/37)

```bash

### 4.3 Swift tests

```bash
cd patcher-app && swift test        # e.g. ModChainTests, PatcherEngine tests
cd finewine-app && swift test       # PrefixSettings, Runtime, LaunchPlan, tags, snapshots
```bash

The FineWine core also has integration tests that drive the real runtime (create a prefix, apply settings, run a Windows command).

### 4.4 Writing a new test

- Add a C program under `tests/runtime/` that prints a deterministic `ok`/`fail` line and exits non-zero on failure.
- Wire it into `scripts/test-finewine-runtime.sh` as a numbered step, with a time limit so a hang cannot stall the suite.
- Gate display/GPU-heavy tests behind an opt-in env var (see `FINEWINE_TEST_FULLSCREEN`).
- For app logic, add a Swift test alongside the existing `FineWineCoreTests` / `FineWinePatcherTests`.

---

## 5. CI/CD Pipeline

CI is GitHub Actions under `.github/workflows/`.

### 5.1 Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `build.yml` | push / PR | Primary build gate (badge: **build**). |
| `nightly.yml` | schedule | Nightly build (badge: **nightly**). |
| `update-wiki.yml` | push to docs | Generate wiki documentation from `docs/` (badge: **Generate Wiki Documentation**). |
| `build-finewine.yml` | manual / push | App-only build. |
| `build-finewine-full.yml` | release / beta / nightly | Full runtime + app build; takes a `kosmickrisp` input (default `"1"` = required; `"try"`/`"0"` for experiments). |

### 5.2 Release-build requirements

- **KosmicKrisp is required** in release/beta/nightly builds. A runner that cannot build or load the driver must not silently ship a build without it.
- The KosmicKrisp load test has `KK_LOADTEST=full|light|auto` (default `auto`): `full` creates a Vulkan device; `light` only loads the ICD and creates an `VkInstance` (for VMs without Metal 4).
- The **Verify the bundle** step checks, among other things: the shader overlay symbols, both `runtime.json` entries, `metalfx: true` on the KosmicKris
