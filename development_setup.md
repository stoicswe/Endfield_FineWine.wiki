# Endfield_FineWine — Developer Documentation

> **Project:** Endfield_FineWine  
> **Purpose:** Run *Arknights: Endfield* on Apple Silicon macOS via a custom‑patched CrossOver Wine.  
> **Audience:** Developers, contributors, and advanced users who want to understand, build, modify, or extend the project.

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M1/M2/M3/M4 …). Intel Macs are **not** supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Must be installed: `softwareupdate --install-rosetta --agree-to-license` |
| **Disk space** | ~5 GB for the build tree; ~1–2 GB for CrossOver and the game. |

### 1.2 Required Tools

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon default prefix: /opt/homebrew)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies (via Homebrew)

brew install bison flex pkg-config meson mingw-w64
```bash

> **Note:** The project intentionally builds a **64‑bit‑only** Wine; `win32on64` / `cx-llvm` are **not** needed because *Arknights: Endfield* is a 64‑bit Windows executable.

### 1.3 Runtime Dependencies

| Component | Version | Source |
|-----------|---------|--------|
| **CrossOver** | **26.3** (licensed) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Wine source** | CrossOver 26.3 / Wine 11.0 | Bundled with the release tarball or fetched by `scripts/build-wine.sh` |
| **Game** | Licensed *Arknights: Endfield* | [endfield.gryphline.com](https://endfield.gryphline.com) |
| **GPTK4** (optional) | Apple Game Porting Toolkit 4 | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) (never bundled) |

### 1.4 Environment Variables

| Variable | Purpose |
|----------|---------|
| `CX_ROOT` | Path to the patched CrossOver app (set automatically by scripts). |
| `WINEDEBUG` | Wine debug channels (overridden by `CX_LOG` / `--debugmsg`). |
| `CX_LOG` | Path to a CrossOver log file; when set, CrossOver enables `+timestamp,+pid,+seh,…`. |
| `NO_UI=1` | Disable the live dashboard in build scripts (plain log output). |
| `ROSETTA_ADVERTISE_AVX=1` | Already exported by CrossOver’s `bin/wine` wrapper; do not change. |

---

## 2. Coding Standards & Guidelines

### 2.1 General Style

- **Language:** C (Wine patches), Swift (patcher app), Bash (scripts).
- **Braces:** K&R style (opening brace on the same line).
- **Indentation:** 4 spaces (no tabs).
- **Naming:** Follow the existing Wine / project conventions. Use `snake_case` for C functions, `PascalCase` for Swift types.
- **Comments:** Explain *why*, not *what*. Use `/* */` for C, `//` for Swift.

### 2.2 Patch Development

- Patches must be created with `git format-patch` and applied with `git am` or `git apply`.
- Each patch should:
  - Target a specific file (e.g., `dlls/ntdll/unix/signal_x86_64.c`).
  - Include a clear commit message referencing the upstream fix or the problem it solves.
  - Be rebase‑able onto the current Wine base (CrossOver 26.3 / Wine 11.0).
- **Licensing:** All Wine patches remain **LGPL‑2.1‑or‑later** (Wine’s license). Project‑owned scripts, docs, and the patcher UI are **GPL‑3.0‑or‑later**. See [patches/README.md](patches/README.md) for details.

### 2.3 Upstreaming

- The two Rosetta signal fixes (`0F 1F` NOP‑skip and privileged‑instruction classification) are general CrossOver‑on‑Apple‑Silicon bugs and should be reported to **CodeWeavers** (reference WineHQ bug 45083).
- Do **not** upstream Endfield‑specific work to dw‑proton; keep it in this repository’s `patches/` directory.

---

## 3. Project Structure & Architecture

### 3.1 Directory Layout

```yaml
Endfield_FineWine/
├── .github/                # CI workflows & helper scripts
│   ├── workflows/          # build.yml, nightly.yml, update-wiki.yml
│   └── scripts/            # generate-wiki.py, announce-discord-release.py, …
├── docs/                   # User‑facing & engineering documentation
├── patches/                # Wine patches (LGPL)
│   ├── x64/
│   │   ├── stage1-macos/      # Rosetta NOP + privileged instruction fixes
│   │   ├── stage2-dwproton/   # dw‑proton ACE patches (ntoskrnl, int3, QPC)
│   │   └── …
│   └── README.md
├── patcher-app/            # FineWine Patcher.app (SwiftPM)
│   ├── Sources/
│   └── README.md
├── scripts/                # Build, swap, bottle, launch, capture scripts
│   ├── build-wine.sh       # deps → fetch → apply → configure → build
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── 01-capture-failure.sh
│   └── README.md
├── tests/                  # Unit / integration tests
│   └── test-msync-waitall.py
├── build/                  # Build artefacts & logs (gitignored)
└── README.md
```html

### 3.2 High‑Level Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["VMProtect / TenProtect (EndfieldBase.dll)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hook| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

**Key design decisions:**
- **Surgical module swap:** Only three Wine modules are replaced in CrossOver (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`). All other libraries (graphics, audio, fonts) remain stock CodeWeavers binaries.
- **`LC_RPATH` fix:** The patched `ntdll.so` must carry `@loader_path/../../../lib64` so that `cxcompatdb.so` can load `libgnutls.30.dylib` and apply the graphics backend.
- **Graphics backends:** DXMT (`-force-d3d11`) is the recommended path; D3DMetal (GPTK4) and DXVK are alternatives. See [docs/technical.md](docs/technical.md).

---

## 4. Building & Releasing

### 4.1 Building the Patched Wine

```bash

# One-shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Or step-by-step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, …
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

The build renders a live dashboard (step checklist, progress bars, scrolling tail). Set `NO_UI=1` for plain output. Full logs land in `build/<step>.log`.

### 4.2 Swapping into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps the three patched modules (plus GPTK4’s D3DMetal if `GPTK_DIR` is set).
3. Re‑seals the bundle with an ad‑hoc signature.
4. Verifies the signature and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

### 4.3 Creating the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```bash
Set environment variables to customise:
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh   # disable MSync
METAL_HUD=1 ./scripts/create-bottle.sh                          # enable Metal Performance HUD
```bash

### 4.4 Packaging the Patcher App

```bash
cd patcher-app
swift build -c release
```bash
The resulting `.app` bundle can be codesigned and distributed. The patcher can also install GPTK4 from a user‑supplied DMG.

### 4.5 Release Process

1. **Tag:** `git tag v1.2.3 && git push --tags`.
2. **Build:** CI runs `build.yml` and produces a patched Wine archive.
3. **Patcher:** The `patcher-app` release workflow builds the GUI and attaches it to the GitHub release.
4. **Announce:** `.github/scripts/announce-discord-release.py` posts to the project’s Discord webhook.
5. **Wiki:** `.github/workflows/update-wiki.yml` generates the project wiki from `docs/`.

---

## 5. Testing Procedures

### 5.1 Unit / Integration Tests

The repository includes a test suite:
```bash
cd tests && python3 test-msync-waitall.py
```python
This verifies the MSync (mach semaphore) behaviour under CrossOver.

### 5.2 Manual End‑to‑End Test

1. Build the patched Wine (`./scripts/build-wine.sh all`).
2. Swap into CrossOver (`./scripts/swap-into-crossover.sh`).
3. Create the bottle (`./scripts/create-bottle.sh`).
4. Install the Gryphline launcher into the bottle via CrossOver’s GUI.
5. Launch the game with **Launch with DirectX 11** (dropdown next to Start).
6. Verify: the game reaches the login screen and renders without a white/black screen.

### 5.3 Known Issues & Workarounds

See [docs/troubleshooting.md](docs/troubleshooting.md) for a full list. Common ones:
- **Damaged bundle:** Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the app).
- **White screen:** The game reset its renderer to DirectX 12; re‑select DirectX 11 in the launcher.
- **Error 1114:** Do **not** overwrite `d3d11/d3d12/dxgi.dll` with GPTK copies; restore from a stock CrossOver.
- **ACE driver error 13:** Verify that the patched `ntdll.so`/`ntoskrnl.exe` are loaded and that you launched the *patched* app.

### 5.4 Log Capture

```bash

# Capture a full CrossOver log

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --debugmsg err+all --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or use the helper script

DEBUG=1 ./scripts/launch-endfield.sh
```python

---

## 6. CI/CD Pipeline

### 6.1 Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| **`build.yml`** | Push / Pull Request | Builds the patched Wine, runs unit tests, and uploads arte
