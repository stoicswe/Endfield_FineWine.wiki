# Endfield_FineWine — Development Documentation

> **Project:** Patched CrossOver Wine for Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Working (verified M4 Pro / M3 / base M4, macOS 27.0 / 26.5, CrossOver 26.3)  
> **Tests:** None (automated test suite not present)  
> **CI/CD:** Active (build, nightly, wiki-update workflows)

---

## 1. Development Environment Setup

### Hardware & OS

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon M-series (M1/M2/M3/M4). **Intel not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Cooling** | Actively cooled Mac required (MacBook Pro / Mac Studio / Mac mini). **MacBook Air is off-limits** — no fans, thermal throttle → freeze. |
| **RAM** | 24 GB recommended; 16 GB playable with tight memory management |
| **Disk** | ~5 GB for build tree |

### Software Dependencies

```bash

# Rosetta 2 (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license

# Xcode CLT + Homebrew

xcode-select --install
brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# CrossOver 26.3 (licensed) — https://www.codeweavers.com/crossover

# GPTK4 (optional, macOS 27) — downloaded from Apple Developer

```bash

### Environment Variables (for builds)

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"   # if cx-llvm available
export MACOSX_DEPLOYMENT_TARGET=10.14
```python

---

## 2. Coding Standards & Guidelines

### C (Wine patches)

- Follow Wine's coding style (K&R, `/* */` comments, `__attribute__((naked))` for asm stubs).
- Architecture guards: `#ifdef __x86_64__` for Rosetta-specific code (the int3 hack).
- Keep patches minimal — surgical module swaps only (3 modules: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).

### Shell Scripts

- Use `set -euo pipefail` where appropriate.
- Idempotent where possible (e.g., `swap-into-crossover.sh` re-seals the bundle).
- Quote all paths; handle spaces in filenames.

### Python (`.github/scripts/`)

- PEP8 compliant.
- Used for wiki generation (`generate-wiki.py`) and release notes (`generate-release-notes.py`).

### Documentation Conventions

- **Confidence tags:** `[confidence: high/medium/low]` on all claims.
- **VERIFIER CAUTION:** marks where adversarial review corrected the original research.
- **Primary sources:** Every claim must cite a URL or file path.

---

## 3. Project Structure & Architecture

```yaml
Endfield_FineWine/
├── patches/
│   ├── stage1-macos/          # Rosetta 2 fixes (NOP skip, mov cr3 → PRIV_INSTRUCTION)
│   └── stage2-dwproton/       # dw-proton ACE port (int3 spoof, ntoskrnl backports, QPC)
├── scripts/
│   ├── build-wine.sh          # deps → fetch → patch → configure → build
│   ├── swap-into-crossover.sh # module swap + re-seal + verify
│   ├── create-bottle.sh       # "Arknights Endfield" bottle (Win11, D3DMetal, DLSS, MSync)
│   ├── launch-endfield.sh     # wrapper with -force-d3d11 + debug logging
│   └── 01-capture-failure.sh  # CX_LOG + --wait-children failure capture
├── docs/                      # Technical research & user guides
│   ├── 13-working-solution.md # ✅ The final working solution
│   ├── 10-milestone-1-results.md
│   ├── installation.md
│   ├── troubleshooting.md
│   └── graphics-performance.md
├── patcher-app/               # FineWine Patcher.app (SwiftPM GUI)
├── .github/
│   ├── workflows/             # CI/CD (build.yml, nightly.yml, update-wiki.yml)
│   └── scripts/               # generate-wiki.py, generate-release-notes.py
└── README.md
```bash

### Architecture Overview

```javascript
Endfield.exe (Unity IL2CPP, x86_64)
  │
  ├─ Protector (EndfieldBase.dll / tpshell)
  │    └─ Rosetta Fix 1: 0F 1F NOP skip (signal_x86_64.c)
  │
  ├─ ACE Anti-Cheat
  │    ├─ Rosetta Fix 2: mov cr3 → EXCEPTION_PRIV_INSTRUCTION
  │    ├─ ntoskrnl.exe em-backports (17 functions)
  │    └─ NtDelayExecution via QPC
  │
  └─ Graphics: DirectX 11 → D3DMetal → Metal
       └─ LC_RPATH fix: @loader_path/../../../lib64 → cxcompatdb loads
```javascript

---

## 4. Testing Procedures

> **Note:** This project does **not** include an automated test suite (`Has Tests: False`).

Verification is performed manually through:
1. **Adversarial verification** — each research doc is reviewed by a second party who attempts to refute findings (see `VERIFIER CAUTION` markers in `docs/`).
2. **Hardware verification** — tested on M4 Pro (24 GB), M3 (26.5), and base M4 (16 GB).
3. **Build verification** — `./scripts/build-wine.sh all` must complete cleanly; `codesign --verify --deep --strict` must pass on the patched app.
4. **Game verification** — launcher reaches login screen; no white-screen / driver-error-13 / crash loops.

To add tests in the future: the `scripts/` shell functions are the natural unit-test boundary (e.g., test `swap-into-crossover.sh` on a dummy CrossOver copy).

---

## 5. CI/CD Pipeline

Three GitHub Actions workflows (confirmed by README badges):

| Workflow | Trigger | Purpose |
|---|---|---|
| **build.yml** | Push / PR | Builds the patched Wine |
| **nightly.yml** | Schedule | Nightly build / snapshot |
| **update-wiki.yml** | Push / PR | Regenerates wiki documentation via `.github/scripts/generate-wiki.py` |

### Build Artifacts

- `FineWine Patcher.app` — bundles patched Wine modules (LGPL-2.1) + MoltenVK (Apache-2.0).
- Corresponding source offer included per LGPL requirements (see `patcher-app/README.md`).

---

## 6. Contribution Guidelines

### What to Contribute

- **Upstreaming:** The two Rosetta signal fixes belong in CodeWeavers' `handle_cet_nop` (reference WineHQ Bug 45083).
- **Scripts/packaging:** PRs to improve `build-wine.sh`, `swap-into-crossover.sh`, or a CXPatcher-style overlay.
- **Testing:** Test on more chips (M1/M2/M3), macOS versions (14/15/16), or CrossOver point releases.

### How to Contribute

1. Fork the repo.
2. Create a feature branch.
3. Run `./scripts/build-wine.sh all` to verify your changes compile.
4. If you touch docs, run `generate-wiki.py` to regenerate.
5. Open a PR with a clear description and **confidence tags** for any new claims.

### Code of Conduct

- Own the game — this is compatibility work, not DRM circumvention.
- Do not redistribute CrossOver, Wine, GPTK, or the game.
- Keep the LGPL attribution chain intact for Wine patches.

---

## 7. Debugging & Troubleshooting

### Capture a Failure Log

```bash

# Full log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Lightweight (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Or capture a crash for a bug report

./scripts/01-capture-failure.sh
```text

### Common Failures

| Symptom | Cause | Fix |
|---|---|---|
| **White/blank screen** | Game reset to Vulkan/DX12 | Use "Launch with DirectX 11" or `-force-d3d11` |
| **"Damaged and can't open"** | Broken bundle signature | Re-run `swap-into-crossover.sh`; do not move to Trash |
| **Driver error 13** | `ntdll.so`/`ntoskrnl.exe` not loading | Verify swap paths; launch patched app, not stock CrossOver |
| **unityplayer.dll error 1114** | Swapped D3DMetal DLLs in wrong location | Restore stock `d3d11/d3d12/dxgi.dll`; launch via launcher |
| **Freeze on 16 GB Mac** | Memory pressure / swap exhaustion | Quit browsers/Discord; lower texture quality |
| **Two copies running** | Launcher + direct `Endfield.exe` conflict | Quit both; start one |

### Debug Channels

CrossOver's `bin/wine` wrapper overwrites `WINEDEBUG`. Use `--debugmsg` instead:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+process,+module,+seh" ...
```bash

---

## 8. Build & Release Process

### Local Build

```bash
git clone <fork-url> Endfield_FineWine && cd Endfield_FineWine

# Full pipeline

./scripts/build-wine.sh all           # ~20-60 min on M4 Pro
./scripts/swap-into-crossover.sh      # Deploy to /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh            # Create "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app
```bash

### Step-by-Step (auditable)

```bash
./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply          # 24 patches, verified clean
./scripts/build-wine.sh configure      # arch -x86_64
./scripts/build-wine.sh build          # make -j
```yaml

### Release

1. Build the patcher app (`patcher-app/`).
2. Run `generate-release-notes.py` for changelog.
3. Upload to GitHub Releases.
4. The patcher.app bundles the LGPL Wine modules — include corresponding source offer.

---

## 9. Code Review Procedures

### Review Checklist

- [ ] **Confidence tags** present on all new claims.
- [ ] **VERIFIER CAUTION** added if a finding was corrected during review.
- [ ] **Primary source** cited (URL or file path).
- [ ] No unverified "ACE allowlist" or "Steam Deck tolerance" claims.
- [ ] Build still passes (`build-wine.sh all`).
- [ ] Bundle verifies (`codesign --verify --deep --strict`).

### Adversarial Review Pattern

The project uses a research→verify→correct cycle:
1. Author writes draft with confidence tags.
2. Verifier attempts to refute; marks `VERIFIER CAUTION` where wrong.
3. Corrections applied (e.g., "D3DMetal is the only D3D12 path" was **REFUTED**; Endfield is **Unity IL2CPP**, not UE5).
4. Final doc locked when confidence is high.

---

## 10. Development Tools & Links

### Core Tools

- **CrossOver:** https://www.codeweavers.com/crossover
- **WineHQ:** https://www.winehq.org
- **Apple Game Porting Toolkit:** https://developer.apple.com/games/game-porting-toolkit/
- **MoltenVK:** https://github.com/KhronosGroup/MoltenVK (Apache-2.0)
- **DXMT:** https://github.com/3Shain/dxmt

### Community Tools

- **CXPatcher:** https://github.com/italomandara/CXPatcher (graphics payload swap)
- **Procyon:** https://github.com/italomandara/Procyon (CXPatcher successor)
- **dw-proton / Dawn Winery:** https://dawn.wine/

### Bug References

- **WineHQ Bug 45083** — Rosetta VMProtect exception recursion (the prior art)
- **GE-Proton #433** — Endfield on Proton (fix identification)
- **AreWeAntiCheatYet #1
