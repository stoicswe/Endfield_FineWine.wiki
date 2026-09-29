# Endfield_FineWine — Development Documentation

> **Project:** Patched CrossOver Wine for Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Working (verified M4 Pro / M3 / base M4, macOS 26.5–27.0, CrossOver 26.3)  
> **Tests:** None (adversarial verification replaces automated test suite)  
> **CI/CD:** Active (GitHub Actions — build, nightly, wiki)

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 / 27.0 |
| **RAM** | 16 GB minimum (24 GB recommended; 16 GB is playable but memory-bound) |
| **Cooling** | Actively cooled Mac required — **MacBook Air is off-limits** |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |

### 1.2 Software Dependencies

```bash

# Xcode / Homebrew

xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core toolchain

brew install bison mingw-w64 meson pkg-config flex
brew install freetype gnutls molten-vk sdl2

# CrossOver 26.3 (licensed, from codeweavers.com)

# GPTK4 (optional, evaluation DMG from Apple)

```python

> ⚠️ **Critical:** Homebrew `bison` must be ≥ 3.0 and **ahead** of macOS system bison (2.3) on PATH, or `configure` dies after a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 1.3 Python Environment

The repo's automation is Python-based (`.github/scripts/`). No pinned dependencies file exists — the scripts use only stdlib plus `requests`/`markdown` for wiki generation.

```bash

# Recommended isolated environment

python3 -m venv .venv
source .venv/bin/activate
pip install requests markdown
```python

### 1.4 Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py          # Wiki sync from docs/
│   │   └── generate-release-notes.py # Release notes automation
│   └── workflows/
│       ├── build.yml                 # CI: Wine build
│       ├── nightly.yml               # Nightly builds
│       └── update-wiki.yml           # Wiki publication
├── patches/
│   ├── stage1-macos/                 # Our Rosetta fixes (signal_x86_64.c)
│   └── stage2-dwproton/              # dw-proton ACE port (int3, ntoskrnl, QPC)
├── scripts/
│   ├── build-wine.sh                 # deps→fetch→patch→configure→build
│   ├── swap-into-crossover.sh        # Deploy + re-seal
│   ├── create-bottle.sh              # Bottle with D3DMetal+DLSS+MSync
│   ├── launch-endfield.sh            # Game launcher w/ debug logging
│   └── 01-capture-failure.sh         # Failure log capture
├── docs/                             # User guides + engineering write-ups
├── patcher-app/                      # FineWine Patcher.app (SwiftPM)
└── README.md
```text

---

## 2. Coding Standards & Guidelines

### 2.1 Patch Format

All Wine patches live under `patches/` and must:
- Apply cleanly against the target Wine base (CrossOver 26.3 / Wine 11.0)
- Include a header comment with origin, author, and purpose
- Be arch-guarded where necessary (`#ifdef __x86_64__` for the int3 hack)
- Prefer portable C; assembly only where unavoidable (`asm("int3")`)

### 2.2 Shell Scripts

- Use `#!/bin/bash` with `set -euo pipefail`
- Quote all variable expansions
- Document CrossOver version assumptions in comments
- Provide both "all-in-one" and step-by-step modes

### 2.3 Python Scripts

- Type hints where practical
- Stdlib-only preferred; if third-party is required, document it in README
- `generate-wiki.py` and `generate-release-notes.py` are the CI entry points

### 2.4 Documentation Conventions

- **Confidence tags:** `[confidence: high/medium/low]` on every claim
- **VERIFIER CAUTION:** marks adversarial-correction points — do not skip
- **macOS-specific unknowns** called out explicitly (primary evidence is Linux/Proton)
- Docs `00`–`09` = research phase; `10`–`14` = implementation results

---

## 3. Project Structure & Architecture

### 3.1 High-Level Flow

```text
User's CrossOver.app  →  swap-into-crossover.sh  →  CrossOver_Endfield_Patch.app
       │                                                       │
       └── keeps original intact                               ├── ntdll.so (Rosetta fixes + QPC)
                                                               ├── kernel32.dll (int3 spoof)
                                                               └── ntoskrnl.exe (17 em-backports)
```python

### 3.2 The Two Novel Fixes (stage1-macos)

Both live in `dlls/ntdll/unix/signal_x86_64.c`:

1. **`0F 1F` NOP skip** — VMProtect emits multi-byte NOPs; Rosetta faults on them. Decode length and advance RIP.
2. **Privileged `mov cr3` classification** — Rosetta delivers invalid-opcode fault; Wine must map it to `EXCEPTION_PRIV_INSTRUCTION` to match Linux/ACE expectations.

### 3.3 Graphics Pipeline

```python
Endfield (Unity IL2CPP)
  → DirectX 11 mode (-force-d3d11)
    → D3DMetal (Apple GPTK)
      → Metal 3/4 → Apple Silicon GPU
```text

Vulkan (MoltenVK) is experimental; DX12 via vkd3d fails (DXIL compilation error).

---

## 4. Testing Procedures

**This project has no automated test suite.** Verification is performed through an **adversarial fact-checking process**:

- Each research doc is reviewed by a separate verifier who challenges claims, corrects errors, and downgrades confidence where evidence is weak.
- Every fix is validated on **real hardware** (Apple Silicon Mac) before documentation is updated.
- The `01-capture-failure.sh` script serves as the regression capture tool — re-run it when behavior changes.

To validate a change locally:

```bash

# 1. Build

./scripts/build-wine.sh all

# 2. Deploy

./scripts/swap-into-crossover.sh

# 3. Create bottle

./scripts/create-bottle.sh

# 4. Launch with debug

DEBUG=light ./scripts/launch-endfield.sh

# 5. Capture failure if it regresses

./scripts/01-capture-failure.sh
```python

---

## 5. CI/CD Pipeline

Three GitHub Actions workflows (`.github/workflows/`):

| Workflow | Trigger | Purpose |
|---|---|---|
| **build.yml** | Push / PR | Builds the patched Wine, validates patches apply cleanly |
| **nightly.yml** | Scheduled | Nightly build against latest CrossOver source |
| **update-wiki.yml** | Push to main | Regenerates project wiki via `scripts/generate-wiki.py` |

### 5.1 Build Workflow Details

The CI runner is a **3-vCPU macOS host**; cold builds take 1.5–2.5 h. The build script (`build-wine.sh`) runs:

```yaml
deps → fetch source → apply patches (24, verified clean) → configure (64-bit-only, arch -x86_64) → build (make -j)
```yaml

### 5.2 Wiki Generation

`scripts/generate-wiki.py` converts `docs/*.md` into the GitHub wiki. Triggered by `update-wiki.yml`.

---

## 6. Contribution Guidelines

### 6.1 What to Contribute

- **Upstreaming:** The two Rosetta signal fixes belong in CodeWeavers' CrossOver (reference WineHQ Bug 45083).
- **Scripts/packaging:** PRs to `scripts/`, `patcher-app/`, or `.github/` are welcome.
- **Testing:** Reports on more chips (M1/M2/M3/M4/M5) and macOS versions (26.x–27.x).

### 6.2 What Not To

- Do **not** submit DRM circumvention, in-game advantage patches, or modified game logic.
- Do **not** bundle CrossOver, Wine, GPTK, or the game — this repo distributes patches only.

### 6.3 Pull Request Process

1. Fork → branch → ensure `build-wine.sh all` passes.
2. Include adversarial verification for any new research claims (confidence tags, VERIFIER CAUTION markers).
3. Update `docs/` and `patches/README.md` as needed.
4. CI will run build.yml + wiki generation automatically.

---

## 7. Debugging & Troubleshooting

See **[docs/troubleshooting.md](docs/troubleshooting.md)** for the full reference. Quick reference:

| Symptom | Cause | Fix |
|---|---|---|
| "damaged and can't be opened" | Broken bundle seal | Re-run `swap-into-crossover.sh` |
| White screen after update | Renderer reset to Vulkan/DX12 | Launch with **DirectX 11** |
| Error 1114 (`unityplayer.dll`) | Wrong D3DMetal DLL placement | Restore stock `d3d11/d3d12/dxgi.dll` |
| Black screen after FPS change | Stale MoltenVK pipeline cache | Delete `vulkan_pso_cache.bin` |
| ACE "driver error 13" | Patched modules not loading | Verify swap paths; launch patched app |
| Two copies running | Launcher + direct launch conflict | Quit both; start one |

### 7.1 Capture Failure Logs

```bash
./scripts/01-capture-failure.sh

# Output: ~/endfield-debug/<timestamp>/cxlog.txt

```bash

### 7.2 Debug Logging Levels

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log (heavy)
```bash

---

## 8. Build & Release Process

### 8.1 Local Build

```bash
git clone <fork-url> Endfield_FineWine && cd Endfield_FineWine

# Full pipeline

./scripts/build-wine.sh all           # ~20–60 min on M4 Pro
./scripts/swap-into-crossover.sh      # → /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh            # "Arknights Endfield" bottle
```python

### 8.2 Release Packaging

The **FineWine Patcher.app** (`patcher-app/`) provides a GUI equivalent of the swap + re-seal. It:
- Copies CrossOver 26.3 to a staging folder
- Swaps the 3 patched modules
- Installs GPTK4 D3DMetal if the Evaluation DMG is mounted
- Re-seals with ad-hoc signature and verifies

### 8.3 Release Notes

`scripts/generate-release-notes.py` auto-generates release notes from commit history and patch inventory. Run manually:

```bash
python3 .github/scripts/generate-release-notes.py > RELEASE.md
```python

---

## 9. Code Review Procedures

Given the absence of an automated test suite, code review is the primary quality gate:

1. **Patch review:** Every patch in `patches/` must be reviewed against the upstream source it targets (dw-proton `11.0-7`, CrossOver 26.3 Wine tree). Verify line numbers, arch guards, and conflict markers.
2. **Script review:** Check `scripts/*.sh` for:
  - Correct CrossOver version pinning (26.3)
  - Proper code-signing and quarantine handling
  - Idempotency (re-run safety)
3. **Doc review:** Verify confidence tags, VERIFIER CAUTION markers, and that no Linux-only claim is presented as macOS-proven.
4. **Adversarial check:** A second reviewer must challenge each claim in research docs (this is the project's "test" methodology).

---

## 10. Development Tools & Links

### 10.1 Essential Tools

| Tool | URL |
|---|---|
| CrossOver | <https://www.codeweavers.com/crossover> |
| CrossOver Source | <https://www.codeweavers.com/crossover/source> |
| Apple GPTK | <https://developer.apple.com/games/game-porting-toolkit/> |
| Homebrew | <https://brew.sh> |
| WineHQ Bugzilla | <https://bugs.winehq.org> (Bug 45083 reference) |

### 10.2 Upstream Repositories

| Project | URL |
|---|---|
| dw-proton mirror | <https://github.com/dawn-winery/dwproton-mirror> |
| dw-proton Wine fork | <https://github.com/NelloKudo/wine-dwproton> |
| `wine-ntoskrnl` | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> |
| wine-staging HideWineExports | <https://github.com/wine-staging/wine-staging> |
| CXPatcher | <https://github.com/italomandara/CXPatcher> |
| MoltenVK | <https://github.com/KhronosGroup/MoltenVK> |
| DXMT | <https://github.com/3Shain/dxmt> |

### 10.3 Community & Reference

| Resource | URL |
|---|---|
| AreWeAntiCheatYet #1905 | <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905> |
| GE-Proton #433 | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| PCGamingWiki — ACE | <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert> |
| PCGamingWiki — Endfield | <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield> |
| CodeWeavers compatibility | <https://www.codeweavers.com/compatibility/crossover/arknights-endfield> |

### 10.4 Internal Docs Index

| Doc | Purpose |
|---|---|
| [installation.md](docs/installation.md) | Full setup guide |
| [graphics-performance.md](docs/graphics-performance.md) | Backend selection + GPTK4 |
| [troubleshooting.md](docs/troubleshooting.md) | Failure modes + fixes |
| [13-working-solution.md](docs/13-working-solution.md) | ✅ The working solution |
| [10-m
