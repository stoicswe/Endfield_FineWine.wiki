# Endfield_FineWine — Development Documentation

> **Project:** Arknights: Endfield on Apple Silicon via custom-patched CrossOver Wine  
> **Status:** ✅ Working (verified M3/M4, macOS 26.5–27.0, CrossOver 26.2)  
> **Tests:** None (manual adversarial verification)  
> **CI/CD:** Active (build, nightly, wiki-update workflows)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2** specifically (licensed, from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) |
| **Disk / time** | ~5 GB build tree; build ~20–60 min |

### 1.2 Dependency Installation

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libs

brew install freetype gnutls molten-vk sdl2

# Verify critical versions

which bison          # Must NOT be /usr/bin/bison (need ≥3.0)
brew --prefix cx-llvm
```bash

### 1.3 Environment Variables

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

### 1.4 Workspace Layout

```bash
Endfield_FineWine/
├── .github/
│   ├── scripts/generate-wiki.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── stage1-macos/      # Rosetta signal fixes (our patches)
│   └── stage2-dwproton/   # dw-proton ACE patches
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   └── launch-endfield.sh
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── graphics-performance.md
│   └── *.md               # Research/engineering docs
├── patcher-app/           # FineWine Patcher.app (SwiftPM)
└── README.md
```python

---

## 2. Coding Standards & Guidelines

### 2.1 Bash Scripts (`scripts/`)

- Use `set -euo pipefail` for fail-fast behavior.
- Quote all variable expansions (`"$VAR"`).
- Prefer `ditto` over `cp` for preserving macOS metadata.
- Log actions to stdout/stderr; avoid silent failures.
- Use `codesign --verify --deep --strict` after every seal operation.

**Example pattern (from `swap-into-crossover.sh`):**
```bash

# Move originals aside as backups before swapping

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
```python

### 2.2 Wine Patches (`patches/`)

- Patches are **LGPL-2.1-or-later** (Wine's license).
- Stage 1 (Rosetta fixes): `dlls/ntdll/unix/signal_x86_64.c` — NOP-skip + privileged-instruction fix.
- Stage 2 (dw-proton): `kernel32/module.c`, `ntdll/unix/sync.c`, `ntoskrnl.exe/*`.
- Guard architecture-specific code with `#ifdef __x86_64__`.
- Include `FIXME`/`ERR` debug lines only behind optional flags (e.g., `CWC-ILLEGAL-INSTR`).

### 2.3 Documentation Conventions

- **Confidence tags:** `[confidence: high/medium/low]` on every claim.
- **Verifier cautions:** `⚠️ VERIFIER CAUTION` for downgraded/corrected findings.
- **macOS-specific unknowns:** Explicitly call out when evidence is Linux-only.
- Docs numbered `00–09` = research phase; `10–14` = implementation results.

---

## 3. Project Structure & Architecture

### 3.1 Component Overview

| Component | Role | License |
|---|---|---|
| `patches/stage1-macos/` | Rosetta 2 signal-handling fixes (NOP skip, `mov cr3` → PRIV_INSTRUCTION) | LGPL-2.1 (Wine) |
| `patches/stage2-dwproton/` | dw-proton ACE patches (int3 spoof, ntoskrnl em-backports, QPC timing) | Upstream authors |
| `scripts/build-wine.sh` | Build patched Wine (deps→fetch→patch→configure→build) | MIT |
| `scripts/swap-into-crossover.sh` | Deploy modules + re-seal CrossOver bundle | MIT |
| `scripts/create-bottle.sh` | Create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal+DLSS+MSync) | MIT |
| `patcher-app/` | GUI patcher (SwiftPM) — no developer tools needed | MIT |
| `.github/workflows/` | CI/CD (build, nightly, wiki) | MIT |

### 3.2 Data Flow

```text
CrossOver 26.2.app (stock)
        │
        ▼  swap-into-crossover.sh
CrossOver_Endfield_Patch.app
        │  - ntdll.so (Rosetta fixes + QPC)
        │  - kernel32.dll (int3 spoof)
        │  - ntoskrnl.exe (17 em-backports)
        ▼
Bottle "Arknights Endfield" (Win11 64-bit)
        │
        ▼  Gryphline launcher + -force-d3d11
Endfield.exe → D3DMetal → Metal
```text

---

## 4. Testing Procedures

**This project has no automated tests.** Verification is manual and adversarial, following the research methodology documented in the engineering docs.

### 4.1 Verification Approach

1. **Capture the failure signature** before applying any fix (`scripts/01-capture-failure.sh`).
2. **Apply candidate fix** (patch + rebuild + swap).
3. **Compare** failure signature against baseline.
4. **Tag confidence** based on evidence:
  - `high` — confirmed against primary source / runtime observation.
  - `medium` — plausible but unverified.
  - `low` — speculative.
5. **Record verifier corrections** when findings are refuted.

### 4.2 Manual Test Matrix

| Scenario | Steps | Expected |
|---|---|---|
| Clean build + swap | `build-wine.sh all` → `swap-into-crossover.sh` | App verifies, no "damaged" dialog |
| Launcher path | Gryphlink → "Launch with DirectX 11" | Login screen renders |
| Direct launch | `launch-endfield.sh` | Login screen renders |
| White screen recovery | Delete `HKCU\Software\Gryphline\Endfield` registry | Re-login succeeds |
| 16 GB memory pressure | Play with browsers open | Monitor swap; freeze = memory limit |

---

## 5. CI/CD Pipeline

Three GitHub Actions workflows are active (see badges in README):

### 5.1 Workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| **build.yml** | Push/PR | Builds the patched Wine |
| **nightly.yml** | Scheduled | Nightly build validation |
| **update-wiki.yml** | Push/PR | Regenerates wiki docs via `.github/scripts/generate-wiki.py` |

### 5.2 Build Workflow (`build.yml`)

Expected stages:
1. **Deps:** Install Homebrew dependencies (bison, mingw-w64, meson, pkg-config).
2. **Fetch:** Download CrossOver 26.2 source tarball (~142 MB).
3. **Patch:** `git apply` all 24 patches (verified clean).
4. **Configure:** 64-bit-only under `arch -x86_64`.
5. **Build:** `make -j`.

### 5.3 Nightly Workflow (`nightly.yml`)

Runs on a schedule to catch regressions in:
- Patch applicability against upstream Wine.
- Build script idempotency.
- Bundle sealing/verification.

### 5.4 Wiki Update (`update-wiki.yml`)

Executes `.github/scripts/generate-wiki.py` to sync `docs/` → project wiki on push.

---

## 6. Contribution Guidelines

### 6.1 Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs. Report to **CodeWeavers** with WineHQ Bug 45083 as reference.

### 6.2 Pull Requests

Welcome areas:
- Build/deploy script improvements.
- Packaging (e.g., CXPatcher-style overlay).
- Testing on more chips (M1/M2/M3/M4) and macOS versions.
- Documentation corrections (adversarial verify encouraged).

### 6.3 Patch Submission

- Keep patches minimal and scoped.
- Include confidence tags and verifier cautions in commit messages.
- For new dw-proton backports, diff against `dawn-winery/wine-dwproton` branch `base` (not `patches/wine/`, which was deleted).

---

## 7. Debugging & Troubleshooting

### 7.1 Common Failures

| Symptom | Cause | Fix |
|---|---|---|
| "CrossOver.app is version X, expected 26.2" | ABI mismatch | Install CrossOver 26.2 |
| "damaged and can't be opened" / exit 137 | Broken signature seal | Re-run `swap-into-crossover.sh` or `codesign --force --sign - --preserve-metadata=entitlements` |
| ACE "driver error 13" | Patched modules not loading | Verify swap paths; launch patched app |
| White screen | Game reset to Vulkan/DX12 | Use "Launch with DirectX 11" or `-force-d3d11` |
| `unityplayer.dll` error 1114 | Wrong D3DMetal DLLs injected | Restore stock `d3d11/d3d12/dxgi.dll` |
| GRYPHLINK not listed | Shortcuts not registered | `cxmenu --bottle "Arknights Endfield" --install` |
| Two copies running | Launcher + direct launch conflict | Quit both; start one |
| Freeze on 16 GB | Memory pressure | Quit other apps; free memory |

### 7.2 Log Capture

```bash

# Full log (baked into capture script)

CX_LOG="$OUTDIR/cxlog.txt" "$CXR/bin/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight

"$CXR/bin/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```python

**Important:** CrossOver's `bin/wine` is a Perl wrapper that overwrites `WINEDEBUG`. Use `--debugmsg` or `CX_LOG`, not `WINEDEBUG`.

### 7.3 Debugging Tools

- `scripts/01-capture-failure.sh` — automated failure capture.
- `WINEDEBUG=+seh,+virtual,+process,+module,+loaddll` — Wine debug channels.
- `log stream --predicate 'process CONTAINS "wine"'` — macOS system log.
- `codesign -dv --entitlements :-` — inspect signature.
- `spctl -a -vv` — Gatekeeper assessment.

---

## 8. Build & Release Process

### 8.1 Local Build

```text
