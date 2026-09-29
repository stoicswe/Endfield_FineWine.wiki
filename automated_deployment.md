# Endfield_FineWine — Development Documentation

> **Project:** Arknights: Endfield compatibility patches for CrossOver Wine on Apple Silicon  
> **Status:** ✅ Working (verified M4 Pro / M3 / base M4, macOS 26.5–27.0, CrossOver 26.3)  
> **Tests:** None (manual/adversarial verification only — see §4)  
> **CI/CD:** Active (GitHub Actions — see §5)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 / 27.0 |
| **RAM** | 16 GB minimum (24 GB recommended; 16 GB is playable but memory-bound) |
| **Cooling** | Actively cooled Mac required (MacBook Air is off-limits) |
| **Disk** | ~5 GB for the build tree |

### 1.2 Software Dependencies

```bash

# Xcode command-line tools

xcode-select --install

# Homebrew (Apple Silicon prefix /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Runtime libraries

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
brew install freetype gnutls molten-vk sdl2

# Rosetta 2 (required — the patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# CrossOver 26.3 (licensed, from codeweavers.com)

# Must match the build's Wine 11.0 ABI exactly

```bash

### 1.3 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Verify the checkout

git submodule status          # if submodules are used
ls patches/                   # stage1-macos/ stage2-dwproton/
ls scripts/                   # build-wine.sh swap-into-crossover.sh create-bottle.sh launch-endfield.sh 01-capture-failure.sh
ls .github/workflows/         # build.yml nightly.yml update-wiki.yml
```yaml

### 1.4 Environment Variables Used in Development

| Variable | Purpose |
|---|---|
| `GPTK_DIR` | Path to GPTK4 `redist/lib/external` for D3DMetal integration |
| `DEBUG` | `light` (Wine errors) or `1` (full CrossOver log) for launch scripts |
| `GFXARGS` | Override graphics args (e.g. `-force-d3d11`, `-force-vulkan`) |
| `PROTON_ENABLE_INT3_HACK` | Force-enable the int3 dispatcher spoof (env gate) |
| `CX_LOG` | CrossOver log path for failure capture |
| `UPDATE=1` | Re-apply bottle settings to an existing bottle |

---

## 2. Coding Standards & Guidelines

### 2.1 Language Breakdown

| Language | Location | Style Notes |
|---|---|---|
| **Bash** | `scripts/*.sh` | POSIX-compatible where possible; `set -e` implied by CI; quote all paths; use `"$VAR"` form |
| **Python** | `.github/scripts/*.py` | PEP-8; type hints where practical; minimal dependencies (stdlib only preferred) |
| **C (Wine patches)** | `patches/stage1-macos/`, `patches/stage2-dwproton/` | Match Wine coding conventions; `#ifdef __x86_64__` guards for arch-specific code; no trailing whitespace |
| **Swift** | `patcher-app/` | SwiftPM; follow Apple API guidelines |
| **Markdown** | `docs/` | Confidence tags inline (`[confidence: high/medium/low]`); ⚠️ VERIFIER CAUTION for corrections |

### 2.2 Patch Authoring Rules

1. **Always include an `#ifdef __x86_64__` guard** for any x86-specific hack (the int3 stub, NOP skip, privileged-instruction classification). A native arm64 build must compile cleanly without it.
2. **Never modify game logic or DRM** — patches must be compatibility-only (same category as Valve's Proton).
3. **Document the origin** of every patch in `patches/README.md` (upstream commit, author, purpose).
4. **Verify against the current dw-proton tree** — the `patches/wine/` folder was deleted between releases `11.0-1` and `11.0-2`; use the `wine-dwproton` submodule fork on branch `base`.

### 2.3 Script Conventions

```bash

# Good — quoted, explicit paths, error handling

CX_APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$CX_APP/Contents/SharedSupport/CrossOver"
if [ ! -d "$CXR" ]; then
    echo "ERROR: patched app not found at $CX_APP" >&2
    exit 1
fi

# Bad — unquoted, implicit assumptions

cd /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver
```text

- Scripts must be **idempotent** where safe (e.g. `swap-into-crossover.sh` backs up originals as `.cxorig`).
- Use `codesign --verify --deep --strict` after every seal operation and fail the script on verification failure.

---

## 3. Project Structure & Architecture

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki documentation generator
│   │   └── generate-release-notes.py # Release notes generator
│   └── workflows/
│       ├── build.yml                 # CI build for patched Wine
│       ├── nightly.yml               # Nightly build/test
│       └── update-wiki.yml           # Wiki sync
├── patches/
│   ├── README.md                     # Patch inventory + licensing
│   ├── stage1-macos/                 # Our Rosetta 2 fixes (NOP skip, privileged instr)
│   └── stage2-dwproton/              # dw-proton ACE port (int3 spoof, ntoskrnl, QPC)
├── scripts/
│   ├── build-wine.sh                 # deps→fetch→configure→build
│   ├── swap-into-crossover.sh        # Deploy into CrossOver copy + re-seal
│   ├── create-bottle.sh              # "Arknights Endfield" bottle (Win11 64-bit)
│   ├── launch-endfield.sh            # Game launcher with -force-d3d11 + debug
│   └── 01-capture-failure.sh         # Failure log capture helper
├── docs/                             # User guides + engineering write-ups
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   ├── technical.md                  # Architecture overview
│   └── 00–14-*.md                    # Research/implementation archive
├── patcher-app/                      # FineWine Patcher.app (SwiftPM GUI)
└── README.md
```text

### 3.1 Architecture Overview

```bash
Endfield.exe (Unity IL2CPP, x86_64)
    │
    ▼
Patched Wine 11.0 (x86_64, built under arch -x86_64)
    │
    ├── ntdll.so          ← Rosetta fix 1 (0F 1F NOP skip)
    │                       Rosetta fix 2 (privileged mov cr3 → PRIV_INSTRUCTION)
    │                       NtDelayExecution via QPC
    ├── kernel32.dll      ← KiUser*Dispatcher int3 spoof (tpshell workaround)
    └── ntoskrnl.exe      ← 17 em-backports (ACE kernel driver calls)
    │
    ▼
CrossOver_Endfield_Patch.app (re-sealed ad-hoc)
    │
    ├── lib/wine/x86_64-unix/ntdll.so          (patched)
    ├── lib/wine/x86_64-windows/kernel32.dll   (patched)
    ├── lib/wine/x86_64-windows/ntoskrnl.exe   (patched)
    └── lib64/apple_gpt/                       (D3DMetal — stock or GPTK4)
    │
    ▼
macOS: D3DMetal → Metal 3/4 → Apple Silicon GPU
```text

### 3.2 The Two Novel Rosetta 2 Fixes (stage1-macos)

| # | Bug | Location | Fix |
|---|---|---|---|
| 1 | Rosetta faults on `0F 1F` multi-byte NOPs | `dlls/ntdll/unix/signal_x86_64.c` | Decode NOP length, skip it (zero side effects) |
| 2 | Rosetta mis-classifies `mov reg, cr3` as illegal instruction | same file | Call `is_privileged_instr()`, deliver `EXCEPTION_PRIV_INSTRUCTION` |

### 3.3 Surgical Module Swap

Only **3 modules** are swapped into a copy of CrossOver — the rest (graphics, audio, TLS, fonts) stays stock CodeWeavers:

| Module | Responsibility |
|---|---|
| `ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 NT kernel backports |

The `LC_RPATH` `@loader_path/../../../lib64` is injected into `ntdll.so` so `cxcompatdb.so` can find `libgnutls.30.dylib` — without this, D3DMetal silently fails to load and the game falls back to wined3d (error `80004005`).

---

## 4. Testing Procedures

> **Note:** This project has **no automated test suite** (`Has Tests: False`). Verification is manual and adversarial.

### 4.1 Verification Checklist (after each change)

1. **Build cleanly:** `./scripts/build-wine.sh all` completes without errors.
2. **Swap succeeds:** `./scripts/swap-into-crossover.sh` finishes, and `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` passes.
3. **Bottle intact:** `./scripts/create-bottle.sh` applies D3DMetal + DLSS + MSync settings.
4. **Launch:** Game reaches the login screen via `CrossOver_Endfield_Patch.app` → Gryphlink → "Launch with DirectX 11".
5. **No regression:** Run `scripts/01-capture-failure.sh` and confirm no `c0000005` loop at `0x6CD268`.

### 4.2 Adversarial Verification Pattern

The project uses an adversarial review model documented in `docs/`:
- Each research doc is tagged with `[confidence: high/medium/low]`.
- **⚠️ VERIFIER CAUTION** marks where a fact-check downgraded or corrected the original claim.
- Primary sources are cited inline (WineHQ bugs, GitHub commits, Apple docs).

### 4.3 Manual Test Matrix

| Configuration | Status |
|---|---|
| M4 Pro / macOS 27.0 / CrossOver 26.3 | ✅ Working |
| M3 / macOS 26.5 | ✅ Working |
| Base M4 / 16 GB / macOS 27.0 | ✅ Playable (memory-limited) |
| Vulkan (MoltenVK 1.4.2+) | ⚠️ Experimental |
| GPTK4 (D3DMetal 4.0b2) | ✅ Verified 2026-09-23 |

---

## 5. CI/CD Pipeline

The project has CI/CD enabled (`Has CI/CD: True`) with three GitHub Actions workflows:

### 5.1 Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| **build.yml** | Push / PR | Builds the patched Wine, runs smoke tests |
| **nightly.yml** | Schedule (nightly) | Nightly build against latest CrossOver source |
| **update-wiki.yml** | Push to main | Regenerates wiki documentation via `.github/scripts/generate-wiki.py` |

### 5.2 Build Workflow (`build.yml`)

Typical steps (inferred from `scripts/build-wine.sh`):
1. Install Homebrew dependencies (`bison`, `mingw-w64`, `meson`, `pkg-config`, etc.).
2. Fetch CrossOver 26.3 source tarball (~142 MB).
3. Apply 24 patches (`git apply`).
4. Configure 64-bit-only under `arch -x86_64`.
5. Build with `make -j`.
6. Run `swap-into-crossover.sh` and verify the bundle signature.

### 5.3 Nightly Workflow (`nightly.yml`)

Runs the build on a schedule to catch regressions from:
- CrossOver source tarball changes
- dw-proton fork updates
- macOS/Xcode toolchain updates

### 5.4 Wiki Generation (`update-wiki.yml`)

`.github/scripts/generate-wiki.py` converts `docs/*.md` into the project wiki. Triggered on push to `main`.

---

## 6. Contribution Guidelines

### 6.1 What to Contribute

Welcome contributions in these areas:
- **Build/deploy scripts** — improve `scripts/*.sh` reliability and error messages.
- **Packaging** — e.g. a CXPatcher-style overlay for easier deployment.
- **Testing** — reports on more chips (M1/M2/M3/M4/M5) and macOS versions (26.x, 27.x).
- **Upstreaming** — the two Rosetta signal fixes belong in CodeWeavers (reference Bug 45083).

### 6.2 What Not to Contribute

- Do **not** submit DRM circumvention, game logic modifications, or anticheat bypasses.
- Do **not** bundle CrossOver, Wine, GPTK, or the game in releases.

### 6.3 Pull Request Process

1. Fork the repo and branch from `main`.
2. Include a clear description of the change and the problem it solves.
3. If you add/modify patches, update `patches/README.md` with origin and license.
4. If you change documentation, ensure confidence tags and VERIFIER CAUTION markers are preserved.
5. CI must pass (build.yml).
6. At least one reviewer with adversarial-verification experience should approve.
