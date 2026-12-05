# Endfield_FineWine Development Documentation

> **Endfield_FineWine** – A custom‑patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS.  
> This document covers the full development lifecycle: environment setup, coding standards, project architecture, testing, CI/CD, contributions, debugging, builds, releases, code review, and tooling.

---

## Table of Contents

1. [Development Environment Setup](#1-development-environment-setup)  
2. [Coding Standards and Guidelines](#2-coding-standards-and-guidelines)  
3. [Project Structure and Architecture](#3-project-structure-and-architecture)  
3.1. [Core Modules](#31-core-modules)  
3.2. [Architecture Diagram](#32-architecture-diagram)  
3.3. [Key Components](#33-key-components)  
3.4. [Dependency Graph](#35-dependency-graph)  
4. [Testing Procedures](#4-testing-procedures)  
5. [CI/CD Pipeline](#5-ci-cd-pipeline)  
7. [Contribution Guidelines](#6-contribution-guidelines)  
7. [Debugging and Troubleshooting](#7-debugging-and-troubleshooting)  
8. [Build and Release Processes](#8-build-and-release-processes)  
9. [Code Review Procedures](#9-code-review-procedures)  
10. [Links to Development Tools](#10-links-to-development-tools)  

---

## 1. Development Environment Setup

### 1.1 Prerequisites

| Tool | Minimum Version | Install Command |
|------|---------------|-----------------|
| **macOS** | 13.6 (Ventura) or later | – |
| **Xcode Command Line Tools** | 15.0+ | `xcode-select --install` |
| **Homebrew** | 4.0+ | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Git** | 2.40+ | `brew install git` |
| **Python 3.11** | 3.11+ | `brew install python@3.11` |
| **Homebrew Packages** | – | `brew install clang clang-format clang-tidy lldb libtool libtoolize pkg-config bison meson ninja ninja` |
| **CrossOver** | 26.3+ (or 27.0 Preview) | Download from <https://www.codeweavers.com/crossover> |
| **FEX (FEX‑Emu)** | 2.2+ | `brew install fex-emu` |
| **Wine (x86_64)** | 11.0+ (built with `--enable-archs=arm64ec,aarch64,i386`) | Built via `scripts/build-wine.sh` (see §4) |
| **FEX (ARM64EC)** | 2.2+ | Built via `scripts/build-fex.sh` |
| **FineWine Patcher.app** | 2.0+ | Built from source (see §4) |
| **FineWine Runtime** | 11.21+ | Built via `scripts/build-finewine-runtime.sh` |
| **FineWine Patcher.app** | 2.0+ | Built from source (see §4) |
| **FineWine Runtime** | 11.21+ | Built via `scripts/build-finewine-runtime.sh` |
| **FineWine Patcher.app** | 2.0+ | Built from source (see §4) |

> **Note:** The project uses **Rosetta 2** for x86_64 binaries and **FEX** for ARM64EC emulation. The build scripts handle the necessary environment variables (`FEX_COMPACTBLOCKRECORDS`, `FEX_HIDEHYPERVISORBIT`, etc.).

### 1.2 Repository Setup

```bash

# Clone the repository (including submodules)

git clone --recursive https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify submodules are up‑to‑date

git submodule update --init --recursive
```bash

### 1.3 Build the Patched Wine

The project ships a script that builds a custom Wine version matching the CrossOver base.

```bash

# Build Wine (x86_64 under Rosetta 2)

./scripts/build-wine.sh

# Build FEX (ARM64EC) for ARM64 binaries

./scripts/build-fex.sh
```bash

**Key steps in `build-wine.sh`:**
1. Install required Homebrew packages (`bison`, `mingw-w64`, `meson`, `pkg-config`).
2. Clone the Wine source (tagged `wine-11.0`).
3. Apply the `patches/x64/stage1-macos/` and `patches/x64/stage2-dwproton/` patch series.
4. Configure with `--enable-archs=arm64ec,aarch64,i386` (for ARM64EC support).
5. Build with `make -j$(sysctl -n hw.ncpu)`.
6. Install into a staging directory (`build/wine-build`).

### 1.4 Build the FineWine Patcher.app

```bash

# Build the Patcher.app (SwiftUI + Swift)

./scripts/build-patcher.sh
```bash

The script:
1. Compiles Swift sources (`PatcherEngine.swift`, `ContentView.swift`, etc.).
2. Packages the binary into a signed `.app` bundle.
3. Verifies the bundle signature with `codesign --verify --deep --strict`.

### 1.5 Build the FineWine Runtime

```bash

# Build the runtime (includes MoltenVK, KosmicKrisp, etc.)

./scripts/build-finewine-runtime.sh
```javascript

The runtime is a self‑contained bundle that contains:
- `runtime.json` (runtime configuration)
- `lib/kosmickrisp` (Vulkan driver)
- `lib/vkd3d-proton` (Direct3D 12 backend)
- `lib/dxmt` (DXMT D3D11 translation)
- `lib/mtld3d` (Direct3D 9 translation)
- `lib/dxvk` (Vulkan translation)
- `lib/wine` (Wine binaries and libraries)

---

## 2. Coding Standards and Guidelines

### 2.1 Language & Tooling

| Language | Purpose | Tooling |
|----------|---------|---------|
| **Swift** | UI, PatcherEngine, RuntimeIntegration | `swiftformat`, `swiftlint`, `swiftlint` |
| **C / C++** | Wine patches, DXMT, DXVK, MoltenVK | `clang-format`, `clang-tidy`, `clang-tidy` |
| **SwiftUI / SwiftUI** | UI components (PatcherEngine, ContentView) | `swiftformat`, `swiftlint` |
| **Shell scripts** | Build & packaging (`build-wine.sh`, `build-finewine-runtime.sh`) | `shellcheck`, `shfmt` |

### 2.2 Naming Conventions

| Element | Convention |
|---------|------------|
| **Classes / Structs** | `PascalCase` (e.g., `PatcherEngine`, `RuntimeIntegration`) |
| **Functions / Functions** | `snake_case` (e.g., `apply_mod_chain`, `build_runtime`) |
| **Constants** | `UPPER_SNAKE_CASE` (e.g., `FINEWINE_MAC_CONTROLS`) |
| **Enums** | `PascalCase` (e.g., `ChainBackend`) |
| **Constants / Config Keys** | `UPPER_SNAKE_CASE` (e.g., `FINEWINE_MAC_CONTROLS`) |
| **Variables** | `camelCase` (e.g., `progressBarValue`) |
| **Constants used in scripts** | `UPPER_SNAKE_CASE` (e.g., `MOD_CHAIN`) |

### 2.3 Documentation

- **Inline docs**: Use SwiftDoc (`///`) and Doxygen‑style comments for C/C++.
- **Markdown**: All design docs, READMEs, and architecture docs are written in Markdown.
- **API docs**: Generated automatically via `jazzy` (Swift) and `doxygen` (C/C++).

### 2.4 Commit Guidelines

- **Atomic commits**: One logical change per commit.
- **Commit message format**:  
```html
  <type>(<scope>): <short summary>

  <blank line>

  <detailed description>
  <footer>
```html
- **Types**: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `build`.
- **Scopes**: `core`, `patcher`, `runtime`, `ui`, `scripts`, `tests`, `docs`.
- **Example**: `feat(core): add support for FINEWINE_VULKAN environment variable`.

### 2.5 Branching Model

- **GitFlow** is used:
  - `main` – production, stable releases.
  - `develop` – integration branch.
  - `feature/*` – new feature branches.
  - `release/*` – release candidates.
  - `hotfix/*` – emergency fixes.

### 2.5 Linting & Formatting

- **Swift**: `swiftformat` + `swiftlint` (run via pre‑commit hook).
- **C/C++**: `clang-format` (`.clang-format` file) + `clang-tidy`.
- **Shell scripts**: `shellcheck` + `shfmt`.

### 2.5 Commit Message Checklist

- ✅ Short summary (≤50 characters)  
- ✅ Blank line after summary  
- ✅ Detailed description (wrapped at 72 chars)  
- ✅ Reference issue/PR number (if applicable)  
- ✅ No trailing whitespace  

---

## 3. Project Structure and Architecture

### 3.1 Core Modules

| Module | Responsibility |
|--------|----------------|
| **PatcherEngine** | Handles the chain‑load configuration, applies patches to CrossOver, and manages the `d3dx.ini` file. |
| **RuntimeIntegration** | Manages the Wine runtime, sets environment variables, and ensures the correct backend is selected per process. |
| **GameLoader** | Starts the game process with the correct arguments (`-force-d3d11` or Vulkan) and handles the launcher vs. direct launch. |
| **Runtime** | Core runtime logic: prefix management, patch application, and runtime configuration. |
| **UI** | PatcherEngine.app (SwiftUI) – UI for configuring prefixes, backends, and settings. |
| **Core** | Core utilities: logging, error handling, configuration parsing, and utilities shared across modules. |

### 3.2 Architecture Diagram (ASCII)

```yaml
+-------------------+       +-------------------+       +-------------------+
|   PatcherEngine   |<----->|   RuntimeIntegration|<----->|    GameLoader      |
+-------------------+       +-------------------+       +-------------------+
        ^                         ^                         ^
        |                         |                         |
        v                         v                         v
+-------------------+   +-------------------+   +-------------------+
|      UI (Patcher  |   |   Core Utilities   |   |   Core Utilities   |
|   Patcher.app   |   |   (logging, config) |   |   (logging, config) |
+-------------------+   +-------------------+   +-------------------+
        |
        v
+-------------------+
|   Patcher.app    |
|   (SwiftUI UI)   |
+-------------------+
```bash

### 3.3 Key Components

- **PatcherEngine.swift** – Parses `d3dx.ini`, applies patches, and ensures the correct backend is selected.
- **RuntimeIntegration.swift** – Sets `WINE_GRAPHICS_BACKEND`, `WINEMSYNC`, and other environment variables.
- **GameLoader.swift** – Handles the launch command (`-force-d3d11` or Vulkan) and manages the prefix.
- **Core/** – Core utilities (logging, error handling, config parsing).
- **UI/** – SwiftUI views (`PatcherEngine`, `ContentView`, `SettingsView`) and supporting view models.

### 3.4 Dependency Graph

```yaml
+-------------------+        +-------------------+        +-------------------+
|   PatcherEngine   |<------>| RuntimeIntegration |<----->|   GameLoader      |
+-------------------+        +-------------------+        +-------------------+
        ^                         ^                         ^
        |                         |                         |
        v                         v                         v
+-------------------+   +-------------------+   +-------------------+
|      UI (Patcher  |   |   Core Utilities   |   |   Core Utilities   |
|   Patcher.app    |   |   (logging, config) |   |   (logging, config) |
+-------------------+   +-------------------+   +-------------------+
        |
        v
+-------------------+
|   Patcher.app    |
|   (SwiftUI UI)   |
+-------------------+
```yaml

### 3.5 Dependency Graph (textual)

```yaml
PatcherEngine
   └─> RuntimeIntegration
          ├─> Core
          │   ├─ Logging
          │   ├─ Config
          │   └─ Utils
          └─> UI (Patcher.app)
                └─> SwiftUI Views (ContentView, SettingsView, etc
