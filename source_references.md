# Source References

## Project Structure Overview

The Endfield_FineWine repository contains the source code, scripts, and documentation necessary to build and deploy a patched CrossOver Wine capable of running Arknights: Endfield on Apple Silicon macOS. This document provides a comprehensive reference to all source files, their purposes, and their relationships.

### Repository Layout

```text
Endfield_FineWine/
├── docs/                    # User guides and engineering documentation
├── patches/               # Wine patch files (LGPL-2.1-or-later)
├── scripts/               # Build, swap, bottle, and launch scripts
├── patcher-app/           # FineWine Patcher.app (SwiftPM GUI)
├── project-information/   # Engineering write-ups and research docs
├── mod-injection/         # XXMI Launcher / EFMI mod injection research
├── .github/               # CI/CD workflows and automation
├── LICENSE                # GNU GPL-3.0-or-later (project tooling)
├── references.md          # External research source list
└── README.md              # Quick start and project overview
```text

## Source Code Organization

### Patches (`patches/`)

All Wine patches are governed by **LGPL-2.1-or-later** (Wine's license). The project does not relicense these patches.

| Directory | Contents | License |
|-----------|----------|---------|
| `patches/stage1-macos/` | Rosetta 2 signal handling fixes (2 files: `0001-nop-skip.patch`, `0002-priv-instr.patch`) | LGPL-2.1-or-later |
| `patches/stage2-dwproton/` | dw-proton ACE anti-cheat port (31 patches covering ntoskrnl em-backports, int3 spoof, QPC timing) | LGPL-2.1-or-later + dw-proton upstream rights |
| `patches/README.md` | Patch inventory, licensing, and provenance information | — |

**Key patches:**
- `signal_x86_64.c` — Two Rosetta 2 bug fixes: `0F 1F` NOP decoding and privileged `mov cr3` instruction classification
- `kernel32/module.c` — int3-stub `KiUser*Dispatcher` spoof for tpshell workaround
- `ntoskrnl.exe/` — 17 `ntoskrnl.exe` em-backports for ACE kernel driver compatibility
- `sync.c` — `NtDelayExecution` relative-wait via QPC reimplementation

### Scripts (`scripts/`)

All scripts are shell-based and operate on the built Wine tree and CrossOver bundle.

| Script | Purpose | Key Parameters |
|--------|---------|----------------|
| `build-wine.sh` | Build patched Wine from CrossOver 26.3 source | `all`, `deps`, `fetch`, `apply`, `configure`, `build` |
| `swap-into-crossover.sh` | Deploy patched modules into CrossOver app | `GPTK_DIR`, `SKIP_GPTK`, `UPDATE` |
| `create-bottle.sh` | Create Arknights Endfield bottle | `UPDATE`, `BACKEND`, `MSYNC`, `METAL_HUD` |
| `launch-endfield.sh` | Launch the game with proper graphics args | `DEBUG`, `GFXARGS`, `MSYNC` |
| `notproton-register.sh` | Register FineWine in NotProton/Steam | `--app`, `--display-name`, `--steam-root`, `--np-support` |
| `01-capture-failure.sh` | Capture failure logs for debugging | `CX_LOG`, `WINEDEBUG` channels |

**Example: Building Wine from scratch**
```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

### Patch Files (`patches/stage2-dwproton/ace-core/`)

The ACE-CORE regression (Oct 2026) required additional patches beyond the initial dw-proton set. These are ported from `mary-ext/crossover-wine-endfield`:

| Patch | Downstream ID | What it fixes |
|-------|---------------|---------------|
| `ace-core/0003` | `dwproton/0004` | `KeBugCheckEx 0x65636157` — sets bits 48–63 of `DriverInit` return address |
| `ace-core/0007` | `macos/0007` | `lsass.exe` stub + start from `wineboot` |
| `ace-core/0010` | `dwproton/0007` + `upstream/0037–0042` | MDL implementations + section-view fixes |
| `ace-core/0017` | — | Process/thread notify routines (experimental) |

**Build integration:** Applied by `scripts/build-wine.sh` between the `misc` and `stage1-macos` patch sets.

### Configuration Files

| File | Purpose | Location |
|------|---------|----------|
| `cxbottle.conf` | Bottle settings (backend, DLSS, MSync, upscaler) | `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` |
| `CrossOver.conf` | CrossOver environment variables | `Contents/SharedSupport/CrossOver/etc/CrossOver.conf` |
| `d3dx.ini` | EFMI/3DMigoto configuration | EFMI folder (installed by XXMI Launcher) |
| `user.reg` | Windows registry hive for the bottle | Bottle prefix directory |

**Example: cxbottle
