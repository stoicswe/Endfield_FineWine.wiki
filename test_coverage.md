# FineWine Development Documentation

FineWine enables gaming compatibility on Apple Silicon (ARM) Macs. The repository contains two projects:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime. Runs many Windows games without CrossOver or Rosetta 2. Requires macOS 26 or newer.
- **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS. Requires macOS 15 or newer and Rosetta 2.

Project website: [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 1. Project Structure and Architecture

### Repository Layout

```text
FineWine/
├── finewine-app/              # FineWine standalone menu bar app (Swift)
├── patcher-app/               # FineWine Patcher GUI app (Swift)
├── patches/                   # Wine patches (x64, ARM, runtime, DXMT, etc.)
├── scripts/                   # Build, deploy, bottle, launch, and test scripts
├── tests/                     # Test suites
├── docs/                      # User-facing documentation
├── project-information/       # Engineering write-ups (numbered notes 00–60)
├── runtime-extras/            # Steam bridge, dialog answerer, notification helper
├── .github/                   # CI/CD workflows and issue templates
└── README.md                  # Project overview and quick starts
```text

### FineWine Standalone Architecture

FineWine is a menu bar application that manages Wine prefixes and runs Windows programs. Its architecture consists of:

| Component | Responsibility |
|-----------|----------------|
| Wine 12 (native ARM64) | The Windows layer with FineWine's own patches |
| FEX | Runs x64 and 32-bit Windows code on Apple Silicon (no Rosetta 2) |
| DXMT | Direct3D 10/11 on Metal |
| KosmicKrisp or MoltenVK | Vulkan on Metal (KosmicKrisp is default for new prefixes on macOS 26) |
| vkd3d or vkd3d-proton | Direct3D 12 on Vulkan |
| WineD3D, DXVK or mtld3d | Direct3D 9 and older |

Each prefix gets a `runtime.json` manifest describing the Wine build, capabilities, graphics backends, and environment variables. See [FineWine Runtime Format](#finewine-runtime-format) for details.

### FineWine Patcher Architecture

The Patcher builds a minimal 64-bit-only Wine from CrossOver 26.3 source, applies patches, and swaps only the changed modules into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub required by ACE-CORE |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE kernel objects |
| `rundll32.exe` | `lib/wine/x86_64-windows/` | No visible helper window during bottle creation |

All other libraries remain stock CodeWeavers binaries. The patched bundle is re-sealed with an ad-hoc signature and assigned bundle ID `com.codeweavers.CrossOvEF`.

---

## 2. Development Environment Setup

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required for the Patcher path: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed install from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match its Wine ABI. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | About 5 GB for the build tree. Approximately 10 minutes on an M4 with 10 cores. |

### Initial Setup

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Install Homebrew dependencies

brew install bison mingw-w64 pkgconf ccache

# Verify Xcode Command Line Tools

xcode-select --install

# Install Rosetta 2 (required for Patcher path)

softwareupdate --install-rosetta --agree-to-license
```bash

### Building the Patched Wine

```bash

# One-shot build: deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3.0 source (~150 MB), verify SHA-256
./scripts/build-wine.sh apply      # Apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # Build only the modules that get swapped
```yaml

Patch application order: `stage2-dwproton/em-backports` (17) → `misc` (4) → `ace-core` (20) → `stage1-macos` (12). Each step's full output goes to `build/<step>.log`.

**Environment overrides:** `CX_VER` (default `26.3.0`), `BUILD_DIR` (default `./build`), `JOBS` (default: all cores), `CX_SHA256` (checksum for a `CX_VER` with no pinned checksum).

### Deploying into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

The script copies CrossOver, swaps in patched Wine modules, adds the `lib64` rpath to `ntdll.so`, optionally installs GPTK4 and MoltenVK 1.4.2, changes the bundle identifier, re-seals the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

**Manual deployment** is documented in `docs/installation.md` and `project-information/05-swapping-into-crossover.md`.

---

## 3. Coding Standards and Guidelines

### Languages Used

| Language | Usage |
|----------|-------|
| Swift | FineWine app, Patcher app, build scripts |
| Python | Build and utility scripts |
| C | Wine patches, runtime patches |
| Shell | Build, deploy, and test scripts |

### Swift Standards

- Follow Apple's Swift API Design Guidelines
- Use `struct` over `class` where value semantics are appropriate
- Prefer `let` over `var`
- Use `guard` for early returns
- Document public APIs with doc comments (`///`)
- All user-facing strings must be localized in `Localizable.strings` (six languages)

### Python Standards

- Python 3 syntax
- Type hints where practical
- Follow PEP 8
- Docstrings for all public functions
- Scripts must be executable (`chmod +x`)

### C Standards (Wine/Runtime Patches)

- Follow Wine coding style
- ANSI C where possible for portability
- Architecture guards (`#ifdef __x86_64__`, `#ifdef __aarch64__`) where needed
- Comment non-obvious workarounds, especially for Rosetta 2 and anti-cheat compatibility

### Commit Conventions

- Imperative mood: "Add support for…", "Fix crash in…"
- Reference issue numbers when applicable: `Fixes #43`
- Keep commits atomic and focused
- Include a body for non-trivial changes

### Documentation Standards

- All user-facing features require documentation in `docs/`
- Engineering work is recorded in `project-information/` as numbered notes
- Each note starts with a dated `Status (2026-12-10)` box
- Confidence tags: `[confidence: high/medium/low]`
- Verifier cautions marked with `⚠️ VERIFIER CAUTION`

---

## 4. FineWine Runtime Format (`runtime.json`)

FineWine runtimes are described by a `runtime.json` file at version 2 of the format.

### Minimal Example

```json
{
  "formatVersion": 2,
  "id": "example-wine-10",
  "name": "Example Wine 10",
  "wineVersion": "10.0",
  "architecture": "x86_64",
  "root": "/Applications/Example.app/Contents/Resources/wine",
  "loader": "bin/wine64",
  "server": "bin/wineserver",
  "libraryPath": ["lib", "lib/external"],
  "environment": {
    "EXAMPLE_DATA": "${root}/share/example"
  },
  "capabilities": []
}
```bash

### Key Fields

| Field | Type | Meaning |
|-------|------|---------|
| `id` | text | Unique name. Letters, digits, `.`, `-`, `_` only. Used as a folder name. |
| `name` | text | Display name in the app. |
| `version` | text | Your version of this runtime. |
| `wineVersion` | text | The Wine release it is based on. |
| `architecture` | text | Mac-side architecture (`arm64`, `x86_64`). |
| `formatVersion` | number | Format version. Write `2` when using v2 fields. |
| `root` | text | Where the Wine build is (absolute path or `~/…`). |
| `loader` | text | Program that starts Wine, relative to build. |
| `server` | text | Wine server, relative to build. |
| `libraryPath` | list | Folders of Mac libraries, relative to build. |
| `environment` | object | Variables every Wine process gets. |
| `capabilities` | list | FineWine features the build has. |
| `graphics` | object | Direct3D backends and graphics parts. |
| `components` | object | Upstream pieces and their versions. |

### Placeholders

In `environment` values and `prefixSetup` arguments:

| Placeholder | Replaced with |
|-------------|---------------|
| `${root}` | the Wine build |
| `${folder}` | the folder `runtime.json` is in |
| `${prefix}` | the prefix the process runs in |
| `${home}` | the user's home folder |

### Capabilities

A capability is a FineWine feature requiring code inside the runtime. Examples:

| Capability | Setting | Environment Variable |
|------------|---------|---------------------|
| `upscaling` | Automatic MetalFX upscaling | `FINEWINE_METALFX_AUTO`, `FINEWINE_RENDER_SCALE` |
| `dlss` | DLSS through MetalFX | `FINEWINE_DLSS`, `DXMT_ENABLE_NVEXT` |
| `msync` | MSync | `WINEMSYNC` |
| `emulator` | FEX settings | `FEX_HIDEHYPERVISORBIT`, `FEX_COMPACTBLOCKRECORDS` |
| `metalHUD` | Metal Performance HUD | `FINEWINE_METAL_HUD` |
| `gameMode` | Game Mode | `FINEWINE_LOADER`, `FINEWINE_GAME_MARKER` |

### Graphics Backends

```json
"graphics": {
  "dxmt": { "dllPath": "lib/dxmt", "overrides": { "d3d11": "n,b" } }
}
```javascript

Keys: `dxmt`, `dxvk`, `dxvk-d3d9`, `mtld3d-d3d9`, `gldirect`, `vulkan-kosmickrisp`, `vkd3d-proton-d3d12`.

---

## 5. Build and Release Processes

### Building FineWine.app

```bash

# Ad-hoc build (default)

./scripts/build-finewine.sh app

# Signed build (requires Developer ID certificate)

CODESIGN_ID="Developer ID Application" \
NOTARIZE=1 \
NOTARY_PROFILE=finewine-notary \
./scripts/build-finewine.sh app
```yaml

### Release Channels

| Channel | Workflow | Published |
|---------|----------|-----------|
| Release | `release.yml` | FineWine.app zip, patcher, modules, SHA256SUMS.txt, runtime archive |
| Beta | `build-finewine-full.yml` | Signed builds, runtime assets |
| Nightly | `nightly.yml` | Nightly builds |
| Support | `support.yml` | Runtime alone (support lines) |

### Runtime IDs

Runtime IDs are unique per release: `finewine-<wine>-<version>` (e.g., `finewine-12.0-rc1-3.4.0`). `runtime.json` gets a `built` timestamp (UTC) for comparison.

### Release Process

1. Create a `release/<x.y.z>` branch
2. Run `scripts/collect-licenses.py` to gather licence texts
3. Build with `build-finewine-full.yml`
4. The release job checks the runtime archive against its `.sha256`
5. Publish release notes with the "What's inside" table

---

## 6. Testing Procedures
