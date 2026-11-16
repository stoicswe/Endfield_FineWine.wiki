# Endfield_FineWine Development Documentation

This document describes the development environment, coding standards, project architecture, testing, CI/CD, contribution guidelines, debugging, build/release processes, code review, and tools for the **Endfield_FineWine** project – a set of patches and tools that enable *Arknights: Endfield* to run on Apple Silicon Macs via a custom‑patched CrossOver Wine.

---

## 1. Development Environment Setup

### 1.1 Hardware & OS Requirements

| Component | Requirement |
|-----------|-------------|
| Mac | Apple Silicon (M‑series); **Intel not supported** |
| macOS | 15 (Sequoia) or newer – tested on 27.0 and 26.5 |
| Rosetta 2 | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| Disk space | ~5 GB for the build tree |
| CrossOver | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |

### 1.2 Toolchain & Dependencies

Install the following with Homebrew (or the Mac App Store where noted):

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew packages

brew install bison mingw-w64 meson pkg-config flex molten-vk

# Ensure bison is new enough (≥3.0) – Homebrew’s bison must precede /usr/bin/bison

which bison   # should not be /usr/bin/bison
```bash

### 1.3 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```yaml

The build scripts render a live dashboard in the terminal; set `NO_UI=1` for plain output (suitable for CI). Full logs are written to `build/*.log`.

---

## 2. Coding Standards and Guidelines

### 2.1 Language‑Specific Rules

| Language | Standards |
|----------|-----------|
| **Swift** (patcher‑app) | Swift 5.9+, use `swift-format` or `SwiftLint` for style; prefer `let` over `var`; document public APIs with Swift comments. |
| **Python** (scripts) | Python 3.10+; follow PEP 8; use `black` and `flake8` for formatting/linting; wrap lines at 79 characters. |
| **C / Objective‑C** (Wine patches) | Follow the existing Wine/CrossOver code style: K&R braces, 4‑space indentation, `/* */` comments for block, `//` for line. |

### 2.2 Commit Messages

Use the **Imperative mood**, a short summary (≤50 chars), and an optional body:

```html
<type>(<scope>): <subject>

<body explaining the "why", not the "what>
```javascript

Types: `fix`, `feat`, `docs`, `chore`, `test`, `refactor`.

### 2.3 Documentation

- Public functions and complex logic must carry concise comments.
- User‑facing documentation lives in `docs/`; developer documentation in `docs/project-information/` and `docs/mod-injection/`.
- Use `[confidence: high/medium/low]` tags for claims that rely on external evidence.

---

## 3. Project Structure and Architecture

### 3.1 Repository Layout

```python
Endfield_FineWine/
├── .github/                 # CI workflows & helper scripts
├── docs/                    # User guides & technical architecture
├── mod-injection/           # XXMI/EFMI mod‑loading research
├── patches/                 # Wine patches (LGPL)
├── patcher-app/             # FineWine Patcher.app (Swift)
├── scripts/                 # Build, swap, bottle, launch scripts
├── tests/                   # Python integration tests
├── build/                   # Build artefacts (git‑ignored)
├── LICENSE                  # GPL‑3.0 for tooling, LGPL‑2.1 for Wine patches
├── README.md                # Quick start
└── CONTRIBUTING.md          # Contribution guide
```python

### 3.2 High‑Level Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    CrossOver_Endfield_Patch.app             │
│  ┌───────────────┐  ┌─────────────────────────────────────┐  │
│  │ Patched Wine  │  │ Stock CrossOver (D3DMetal, fonts…) │  │
│  │ ntdll.so      │  │                                     │  │
│  │ kernel32.dll  │  │                                     │  │
│  │ ntoskrnl.exe  │  │                                     │  │
│  └───────────────┘  └─────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│                    Bottle "Arknights Endfield"               │
│  Win11 64‑bit, D3DMetal/DXMT, MSync, DLSS (MetalFX)        │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
   Gryphline Launcher → Endfield.exe (Unity IL2CPP, DX11)
        │
        ▼
   D3DMetal / DXMT → Metal → Apple Silicon GPU
```text

**Key design decisions:**
- Only **three Wine modules** are swapped into a stock CrossOver copy, keeping all proprietary graphics/TLS/font libraries intact.
- The patched `ntdll.so` carries an extra `LC_RPATH` (`@loader_path/../../../lib64`) so CrossOver’s `cxcompatdb.so` can load and apply the graphics backend.
- The Rosetta 2 signal fixes and dw‑proton anti‑cheat ports are delivered entirely in those three modules.

---

## 4. Testing Procedures

### 4.1 Automated Tests

- **Swift tests** – `patcher-app/Tests/` (unit tests for the mod‑chain logic, bottle settings, etc.). Run with:
  ```bash
  cd patcher-app && swift test
```python
- **Python tests** – `tests/test-msync-waitall.py` and any future integration tests. Run with:
  ```bash
  python -m pytest tests/
```python

### 4.2 Manual / Integration Tests

1. **Build verification** – `./scripts/build-wine.sh all` must complete without errors.
2. **Swap verification** – `./scripts/swap-into-crossover.sh` must produce a valid `/Applications/CrossOver_Endfield_Patch.app` that passes `codesign --verify --deep --strict`.
3. **Bottle creation** – `./scripts/create-bottle.sh` must create a Windows 11 64‑bit bottle with the correct backend and MSync settings.
4. **Game launch** – Start the Gryphline launcher from the patched app and select **Launch with DirectX 11**. The game must reach the login screen without ACE errors.

### 4.3 Test Coverage

All new Wine patches must be applied to a clean build tree and verified with `git apply --check`. The `patcher-app` must include tests for any new UI logic or state machine changes.

---

## 5. CI/CD Pipeline

### 5.1 Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push / PR | Build the patched Wine, run unit tests, and upload artefacts |
| `nightly.yml` | Schedule (daily) | Nightly build + smoke test against the latest CrossOver source |
| `update-wiki.yml` | Push to `docs/` | Generate and publish the project wiki from `docs/` |

### 5.2 Pipeline Steps (typical)

1. **Checkout** – shallow clone of the repository.
2. **Dependencies** – install Homebrew packages and Xcode CLT.
3. **Build Wine** – `./scripts/build-wine.sh all` with `NO_UI=1`.
4. **Swap** – `./scripts/swap-into-crossover.sh` (if applicable).
5. **Test** – run `swift test` and any Python tests.
6. **Package** – create a `.zip` or `.dmg` artefact (nightly only).
7. **Deploy** – upload artefacts to the GitHub releases page (nightly only).

### 5.3 Release Channels

- **Stable** – tagged releases (e.g., `v1.2.3`) published from the `main` branch after manual verification.
- **Nightly** – automatically generated from the `develop` branch; installable from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

---

## 6. Contribution Guidelines

### 6.1 Fork & Branch Strategy

1. Fork the repository and clone your fork.
2. Create a feature branch from `develop`:
   ```bash
   git checkout -b feature/my-feature develop
```bash
3. Commit changes following the commit message convention.
4. Push the branch and open a **Pull Request** targeting `develop`.

### 6.2 Pull Request Requirements

- **Description** – explain the change, link any related issues, and note confidence levels if applicable.
- **Tests** – all new logic must be covered by unit or integration tests.
- **Documentation** – update `docs/` if the change affects users or the build process.
- **CI must pass** – the PR will be blocked until all checks are green.

### 6.3 Licensing & Attribution

- Tooling, scripts, and documentation are **GPL‑3.0**; Wine patches remain **LGPL‑2.1**.
- By contributing, you agree that your contributions are licensed under the same terms.
- Upstreaming Wine/CrossOver fixes should be done through the appropriate upstream project (CodeWeavers, WineHQ), not this repository.

---

## 7. Debugging and Troubleshooting

### 7.1 Logging

| Variable | Effect |
|----------|--------|
| `CX_LOG=<path>` | Full CrossOver log with timestamp, PID, SEH, etc. |
| `--debugmsg <channels>` | Select Wine debug channels (e.g., `err+all`, `+ntoskrnl,+loaddll`). |
| `WINEDEBUG` | **Overwritten by CrossOver** – use `--debugmsg` instead. |
| `DEBUG=1` / `DEBUG=light` | Enable debug logging in `launch-endfield.sh`. |

### 7.2 Common Issues

See `docs/troubleshooting.md` for a full list. Highlights:

- **“CrossOver_Endfield_Patch is damaged”** – the bundle seal is broken; re‑run `./scripts/swap-into-crossover.sh` (which re‑seals the app).
- **White screen / DirectX 12** – the game reset its renderer; launch with **Launch with DirectX 11**.
- **Error 1114 (unityplayer.dll)** – do not overwrite D3D DLLs manually; use the launcher.
- **ACE driver error 13** – verify you are running the *patched* CrossOver and that the three modules are present.
- **Launcher crashes (QtWebEngine)** – start `Launcher.exe` directly via `wine --cx-app` (see `docs/project-information/15-launcher-qtwebengine-crash.md`).

### 7.3 Diagnostic Commands

```bash

# Capture a full failure log

./scripts/01-capture-failure.sh

# Check bottle backend

grep CX_GRAPHICS_BACKEND ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Kill leftover Wine processes

pkill -9 wineserver; pkill -9 Endfield.exe
```bash

---

## 8. Build and Release Processes

### 8.1 Building the Patched Wine

```bash

# One‑shot build

./scripts/build-wine.sh all

# Step‑by‑step

./scripts/build-wine.sh deps         # Install Homebrew dependencies
./scripts/build-wine.sh fetch        # Download CrossOver 26.3 source
./scripts/build-wine.sh apply        # Apply all 24+ patches
./scripts/build-wine.sh configure    # 64‑bit‑only, under arch -x86_64
./scripts/build-wine.sh build        # make -j
```bash

### 8.2 Swapping into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# With optional GPTK4

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script copies the three patched modules into a copy of `CrossOver.app`, adds the required rpath, re‑seals the bundle ad‑hoc, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

### 8.3 Creating the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Win11 64‑bit, D3DMetal + DLSS + MSync
```bash

### 8.4 Packaging a Release

```bash

# Inside the repository

./scripts/package.sh          # Creates a .zip with the patched modules + scripts

# For the patcher app

cd patcher-app && swift build -c release
```text

### 8.5 Release Checklist

- [ ] `./scripts/build-wine.sh all` succeeds.
- [ ] `./scripts/swap
