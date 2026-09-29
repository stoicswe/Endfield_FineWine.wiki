# Endfield_FineWine — Development Documentation

> **Project:** Endfield_FineWine  
> **Purpose:** Patched CrossOver Wine for running *Arknights: Endfield* on Apple Silicon macOS  
> **Status:** ✅ Working (verified 2026-09 on M4 Pro / macOS 27.0 / CrossOver 26.3)  
> **Tests:** None (no automated test suite)  
> **CI/CD:** Enabled (GitHub Actions)

---

## 1. Development Environment Setup

### Hardware & OS Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (licensed from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) |
| **Disk / Time** | ~5 GB build tree; ~20–60 min local build; 1.5–2.5 h on 3-vCPU CI runner |

### Software Dependencies

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libs

brew install freetype gnutls molten-vk sdl2
```python

> ⚠️ **Critical:** Homebrew `bison` must be ≥ 3.0 and ahead of macOS system bison (2.3) on PATH, or `configure` dies with "Your bison version is too old."

### Python Environment

The project's automation scripts (`.github/scripts/`) are written in Python. No pinned dependencies are listed in `requirements.txt` (the `Dependencies: []` field), but the CI environment provides the standard GitHub Actions Python runtime.

---

## 2. Coding Standards and Guidelines

### Scripting

- **Shell scripts** (`scripts/`): Bash, with `set -euo pipefail` implied by defensive patterns. Use `arch -x86_64` for Wine builds.
- **Python scripts** (`.github/scripts/`): Follow PEP 8; type hints where practical.

### Documentation Conventions

All docs in `docs/` follow the project's adversarial-verification style:

- **Confidence tags:** `[confidence: high | medium | low]` on every factual claim.
- **VERIFIER CAUTION:** Marks where an adversarial review downgraded or corrected a finding. **Do not skip these.**
- **macOS-specific unknowns:** Called out explicitly, because primary evidence is largely Linux/Proton.
- **Supersession:** Historical docs (`00-09`) are preserved as records; implementation results live in `10-14`.

### Patch Licensing

- **Scripts & docs:** MIT ([LICENSE](LICENSE)).
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license). The `stage2-dwproton/` patches retain upstream authors' rights.
- **Built artifacts:** The `FineWine Patcher.app` bundles patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0). See [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

---

## 3. Project Structure and Architecture

```text
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/                   # CI/CD (build, nightly, wiki update)
├── docs/                            # Technical docs & user guides
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md                 # Architecture overview
│   └── 00-14-*.md                   # Research & implementation logs
├── patches/
│   ├── stage1-macos/                # Rosetta 2 fixes (NOP skip, privileged mov cr3)
│   └── stage2-dwproton/             # dw-proton ACE port (int3 spoof, ntoskrnl backports)
├── scripts/
│   ├── build-wine.sh                # deps → fetch → patch → configure → build
│   ├── swap-into-crossover.sh       # Deploy patched modules + re-seal
│   ├── create-bottle.sh             # "Arknights Endfield" bottle (Win11, D3DMetal, DLSS, MSync)
│   ├── launch-endfield.sh           # Game launcher with -force-d3d11 & debug logging
│   └── 01-capture-failure.sh        # Failure log capture helper
├── patcher-app/                     # FineWine Patcher.app (SwiftPM GUI)
└── README.md
```bash

### Architecture Summary

The solution is a **surgical module swap** into a copy of CrossOver:

1. **Build a minimal 64-bit-only Wine** under Rosetta 2 (`arch -x86_64`).
2. **Swap three patched modules** into `CrossOver_Endfield_Patch.app`:
  - `ntdll.so` — Rosetta 2 signal fixes + `NtDelayExecution` QPC timing
  - `kernel32.dll` — `KiUser*Dispatcher` int3 spoof (tpshell workaround)
  - `ntoskrnl.exe` — 17 `ntoskrnl.exe` em-backports for ACE kernel calls
3. **Re-seal the bundle** ad-hoc (`codesign --force --sign - --preserve-metadata=entitlements`).
4. **Create the bottle** with D3DMetal + DLSS + MSync via `create-bottle.sh`.
5. **Launch via Gryphline launcher** with "Launch with DirectX 11" (DX11 → D3DMetal → Metal).

---

## 4. Testing Procedures

**Has Tests: False** — this project does not include an automated test suite.

Verification is performed manually through the following procedures:

- **Adversarial verification:** Each research doc is reviewed by a second party who attempts to refute claims (see `VERIFIER CAUTION` tags).
- **Build verification:** `./scripts/build-wine.sh all` must complete cleanly; `codesign --verify --deep --strict` must pass on the patched app.
- **Runtime verification:** The game must reach the login screen. Specific failure signatures are captured via `scripts/01-capture-failure.sh` and compared against baselines in `docs/10-milestone-1-results.md`.
- **Graphics validation:** Confirm `set_graphics_backend using d3dmetal as the graphics backend` appears in logs for every process.

---

## 5. CI/CD Pipeline

**Has CI/CD: True** — three GitHub Actions workflows:

| Workflow | Purpose | Badge |
|---|---|---|
| `build.yml` | Builds the patched Wine | [![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) |
| `nightly.yml` | Nightly builds / updates | [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) |
| `update-wiki.yml` | Regenerates wiki documentation | [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) |

### Build Workflow (`build.yml`)

Runs on macOS runners; executes `scripts/build-wine.sh all` under `arch -x86_64`. The CI runner is a 3-vCPU machine, so cold builds take ~1.5–2.5 hours.

### Wiki Generation

`scripts/generate-wiki.py` and `scripts/generate-release-notes.py` automate documentation and release notes from the source tree.

---

## 6. Contribution Guidelines

See [CONTRIBUTING.md](CONTRIBUTING.md) for the canonical guide. Summary:

- **Upstreaming:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs. Report them to **CodeWeavers** with WineHQ Bug 45083 as reference.
- **PRs welcome for:**
  - Build/deploy script improvements
  - Packaging (e.g., a CXPatcher-style overlay)
  - Testing on more chips/macOS versions
- **Patch contributions:** Must include corresponding-source offers per LGPL-2.1-or-later. Do not bundle CrossOver, Wine, Apple's GPTK, or the game.

---

## 7. Debugging and Troubleshooting Tips

See [troubleshooting.md](docs/troubleshooting.md) for the full reference. Common issues:

### Setup & Deployment

| Symptom | Cause | Fix |
|---|---|---|
| "CrossOver.app is version X, expected 26.3" | ABI mismatch | Install CrossOver 26.3 |
| "damaged and can't be opened" / exit 137 | Broken bundle seal | Re-run `swap-into-crossover.sh`; if hand-edited, `codesign --force --sign - --preserve-metadata=entitlements` |
| ACE "driver error 13" | Patched modules not loading | Verify swap paths; launch the *patched* app |
| GRYPHLINK not listed in bottle | Shortcuts not registered | `cxmenu --bottle "Arknights Endfield" --install` |

### In-Game Graphics

| Symptom | Cause | Fix |
|---|---|---|
| White/blank screen after update | Renderer reset to Vulkan/DX12 | Launch with **DirectX 11** (`-force-d3d11`) |
| Black screen after FPS/V-Sync change | MoltenVK swapchain bug | Use stock MoltenVK 1.4.2+ or DX11 |
| Stretched polygons / blocky lines | Stale Vulkan pipeline cache | Delete `vulkan_pso_cache.bin` manually |
| `unityplayer.dll` error 1114 | DLL-init failure (wrong D3DMetal DLLs) | Restore stock `d3d11/d3d12/dxgi.dll`; launch via launcher |

### Debug Logging

```bash

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --cx-app ...
```python

> ⚠️ **Important:** CrossOver's `bin/wine` wrapper overwrites `WINEDEBUG`. Use `--debugmsg` or `CX_LOG`, not `WINEDEBUG`.

---

## 8. Build and Release Processes

### Local Build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create bottle

./scripts/create-bottle.sh

# Run

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Step-by-Step Build Stages

```bash
./scripts/build-wine.sh deps       # Homebrew deps
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

### Release Process

1. Build the patched Wine (`build-wine.sh all`).
2. Run `swap-into-crossover.sh` to produce `/Applications/CrossOver_Endfield_Patch.app`.
3. Package the **FineWine Patcher.app** (see [patcher-app/README.md](patcher-app/README.md)) — it bundles the patched modules and MoltenVK.
4. Upload to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). The patcher reads GPTK4 from the user-supplied DMG; it is never bundled.
5. `generate-release-notes.py` automates release notes from the commit history.

---

## 9. Code Review Procedures

This project uses an **adversarial verification** model rather than traditional pull-request reviews:

1. **Research phase:** Each subsystem doc (`01-09`) is written, then reviewed by a verifier who attempts to refute claims. Corrections are applied inline (see `VERIFIER CAUTION` and `VERIFIER CORRECTION` tags).
2. **Implementation phase:** Results are recorded in `10-14` docs with the exact failure signatures and fix mechanisms.
3. **Supersession:** When a historical doc is superseded (e.g., `00-EXECUTIVE-SUMMARY.md`), it is marked as such and points to the current source of truth.

### Review Checklist for Contributors

- [ ] Confidence tags applied to all claims
- [ ] macOS-specific unknowns explicitly called out
- [ ] VERIFIER CAUTION tags added where evidence is weak or corrected
- [ ] No bundled proprietary binaries (CrossOver, GPTK, game)
- [ ] Corresponding-source offer included for LGPL-2.1-or
