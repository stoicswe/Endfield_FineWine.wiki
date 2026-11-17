# Endfield_FineWine Development Documentation

This document describes the development environment, coding standards, project architecture, testing, CI/CD, contribution guidelines, debugging, build/release processes, code review, and tools for **Endfield_FineWine** — a set of patches and tooling that allows *Arknights: Endfield* to run on Apple Silicon macOS via a custom‑patched CrossOver Wine.

---

## 1. Development Environment Setup

### 1.1 Hardware & OS

- **Mac**: Apple Silicon (M1/M2/M3/M4/M5 series). Intel Macs are **not** supported.
- **macOS**: 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0.
- **Rosetta 2**: Must be installed (`softwareupdate --install-rosetta --agree-to-license`).

### 1.2 Required Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Xcode Command Line Tools** | C compiler, linker, other build tools | `xcode-select --install` |
| **Homebrew** | Package manager for macOS | [brew.sh](https://brew.sh) |
| **Git** | Version control | Included with Xcode CLT or Homebrew |
| **Python 3** | Build/release scripts | System Python or `brew install python@3` |
| **Swift toolchain** (optional) | Build the FineWine Patcher app | Xcode or `swift` from Apple |
| **CrossOver 26.3** | Licensed copy from [CodeWeavers](https://www.codeweavers.com/crossover) | Purchase/download |

### 1.3 Homebrew Dependencies

```bash
brew install bison mingw-w64 meson pkg-config flex

# Graphics & runtime

brew install freetype gnutls molten-vk sdl2

# Additional tools

brew install git python@3
```python

> **Note:** `bison` must be version 3.0 or newer and ahead of the system `bison` (2.3) on the PATH.

### 1.4 Repository Setup

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Optionally install pre‑commit hooks (if provided)

```python

---

## 2. Coding Standards and Guidelines

### 2.1 Python

- Follow **PEP 8** (style guide) and use **type hints** for public functions.
- Document functions with **docstrings** (Google or NumPy style).
- Keep scripts **idempotent** where possible; use `set -e` and `set -u` in shell scripts.
- Example:
  ```python
  def verify_app_payload(app_path: Path) -> bool:
      """Check that the patched CrossOver app contains all required modules."""
      ...
```python

### 2.2 Swift (Patcher App)

- Follow **Swift API Design Guidelines**.
- Use `let`/`var` consistently; favour value types.
- Mark private implementation with `private` or `fileprivate`.
- Unit tests should cover all public APIs.

### 2.3 Shell Scripts

- Use **bash** (shebang `#!/usr/bin/env bash`).
- Quote all variable expansions.
- Use `readonly` for constants, `local` for function‑local variables.
- Provide `--help` output for long‑living scripts.

### 2.4 Commit Messages

Use **Conventional Commits**:
```html
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```html
- `type`: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
- `scope`: `patches`, `scripts`, `patcher-app`, `docs`, `ci`

### 2.5 Licensing

- Original tooling, scripts, documentation: **GPL‑3.0‑or‑later**.
- Wine patches (`patches/`): remain **LGPL‑2.1‑or‑later** (Wine’s license).
- dw‑proton stage‑2 patches retain upstream authors’ rights.
- Do **not** bundle CrossOver, GPTK, or the game; see `LICENSE` for details.

---

## 3. Project Structure and Architecture

### 3.1 Directory Layout

```text
Endfield_FineWine/
├── patches/                 # Wine patch series (LGPL)
│   ├── x64/
│   │   ├── stage1-macos/    # Rosetta 2 bug fixes
│   │   └── stage2-dwproton/ # ACE anti‑cheat ports
│   └── ARM/                 # CrossOver ARM (experimental)
├── scripts/                 # Build, swap, bottle, launch scripts
│   ├── build-wine.sh        # Build patched Wine
│   ├── swap-into-crossover.sh # Deploy modules into CrossOver
│   ├── create-bottle.sh     # Create the game bottle
│   ├── launch-endfield.sh   # Direct game launch (unsupported)
│   ├── package.sh           # Package the patcher app
│   └── lib/                 # Shared shell library functions
├── patcher-app/             # FineWine Patcher (Swift)
│   ├── Sources/             # App code
│   ├── Tests/               # Swift unit tests
│   └── Resources/           # Payload (patched modules)
├── tests/                   # Python tests
├── docs/                    # User‑facing documentation
├── .github/                 # CI/CD workflows & helper scripts
│   ├── workflows/           # build.yml, nightly.yml, update-wiki.yml
│   └── scripts/             # Issue version dropdowns, release notes, etc.
└── README.md
```yaml

### 3.2 High‑Level Architecture

```text
[Apple Silicon Mac]
   │
   ├── CrossOver 26.3 (stock)
   │
   └── CrossOver_Endfield_Patch.app (patched copy)
         │
         ├── lib/wine/x86_64-unix/ntdll.so      # Rosetta fixes + QPC timing
         ├── lib/wine/x86_64-windows/kernel32.dll # KiUser*Dispatcher int3 spoof
         └── lib/wine/x86_64-windows/ntoskrnl.exe # 17+ ntoskrnl backports
         │
         └── Bottle "Arknights Endfield"
               └── Gryphline Launcher → Endfield.exe
                     │
                     └── DX11 (force-d3d11) → D3DMetal / DXMT → Metal
```python

---

## 4. Testing Procedures

### 4.1 Unit Tests

- **Python**: `tests/test-msync-waitall.py` (and any additional tests) can be run with:
  ```bash
  python -m pytest tests/
```python
- **Swift** (patcher app):
  ```bash
  cd patcher-app
  swift test
```bash

### 4.2 Integration Tests

The build scripts include verification steps:
- `scripts/build-wine.sh all` runs **deps → fetch → apply → configure → build** and logs to `build/*.log`.
- `scripts/swap-into-crossover.sh` verifies the patched app with `codesign --verify --deep --strict`.
- `scripts/create-bottle.sh` creates a bottle and applies the correct graphics settings.

### 4.3 Manual Testing

1. Build the patched Wine.
2. Deploy into a copy of CrossOver.
3. Create the bottle and install the Gryphline launcher.
4. Launch the game with **Launch with DirectX 11**.
5. Verify the game reaches the login screen.

### 4.4 Test Scripts

- `scripts/01-capture-failure.sh` – captures a full debug log for bug reports.
- `scripts/test-finewine-runtime.sh` – runs the runtime test suite (for the standalone FineWine runtime).

---

## 5. CI/CD Pipeline

### 5.1 Workflows (`.github/workflows/`)

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Push / PR | Builds the patched Wine, runs unit tests, and packages the patcher app. |
| `nightly.yml` | Schedule (cron) | Nightly build for bleeding‑edge updates; publishes artifacts. |
| `update-wiki.yml` | Push to `docs/` | Generates the project wiki from the markdown documentation. |

### 5.2 Typical Build Job

1. Set up macOS runner (Apple Silicon).
2. Install Homebrew dependencies.
3. Clone the repository and submodules.
4. Run `./scripts/build-wine.sh all`.
5. Run `swift test` (if patcher app is included).
6. Upload artifacts (patched modules, patcher app).

### 5.3 Release Automation

`.github/scripts/` contains:
- `generate-release-notes.py` – creates release notes from commit history.
- `announce-discord-release.py` – posts to a Discord webhook.
- `post-bluesky-thread.py` – posts a thread on Bluesky.
- `update-issue-version-dropdowns.py` – updates issue templates with version numbers.
- `validate-issue-version.py` – validates version references in issues.

---

## 6. Contribution Guidelines

### 6.1 Forking & Branching

- Fork the repository on GitHub.
- Create a feature branch from `main`:
  ```bash
  git checkout -b feature/my-feature
```bash
- Keep commits small and self‑contained.

### 6.2 Pull Request Process

1. Ensure all CI checks pass (build, tests, lint).
2. Reference any related issues.
3. Provide a clear description of the change and the motivation.
4. For patches that affect Wine, indicate whether they can be upstreamed to CodeWeavers or dw‑proton.

### 6.3 Upstreaming

- Rosetta 2 signal fixes and general CrossOver‑on‑Apple‑Silicon bug fixes **should be reported to CodeWeavers** (with WineHQ Bug 45083 as reference).
- dw‑proton ACE patches belong to the dw‑proton project; do **not** upstream Endfield‑specific work to dw‑proton (see their `AGENTS.md`).

### 6.4 Licensing & Ethics

- By contributing, you agree that your contributions are licensed under the project’s licensing terms (GPL‑3.0 / LGPL‑2.1 as appropriate).
- Compatibility work only – no DRM circumvention, no in‑game advantage. See the [README scope note](README.md).

---

## 7. Debugging and Troubleshooting

### 7.1 Logging

- **CrossOver log**: set `CX_LOG=/path/to/cxlog.txt` before launching. This enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and honours `--debugmsg`.
- **Wine debug channels**: use `--debugmsg err+all` for a lightweight log, or `+loaddll,+seh,+ntoskrnl` for specific subsystems.
- **Direct launch** (unsupported): `DEBUG=1 ./scripts/launch-endfield.sh` writes `~/endfield-debug/<ts>/cxlog.txt`.
