# FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System](#build-system)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Release Process](#release-process)
12. [Development Tools & Resources](#development-tools--resources)

---

## Project Overview

FineWine is a compatibility layer for running Windows games on Apple Silicon Macs. It consists of two main projects:

| Component | Description | Target |
|-----------|-------------|--------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (ARM64 + FEX) | Many games, macOS 26+, no CrossOver/Rosetta |
| **FineWine Patcher** | Patches CrossOver 26.3 for Arknights: Endfield + ACE anti-cheat | Endfield only, macOS 15+, requires licensed CrossOver |

### Key Technologies

- **Wine 12.0-rc1** (native ARM64) with FineWine patches
- **FEX** — x86_64/32-bit emulation on ARM64 (no Rosetta 2)
- **DXMT** — Direct3D 10/11 → Metal translation
- **KosmicKrisp / MoltenVK** — Vulkan → Metal
- **vkd3d-proton** — Direct3D 12 → Vulkan
- **MSync** — Mach semaphore-based Wine synchronization

### Repository Structure

```bash
Endfield_FineWine/
├── finewine-app/           # Standalone menu bar app (Swift)
├── patcher-app/            # FineWine Patcher GUI (Swift)
├── scripts/                # Build, deploy, test scripts (bash)
├── patches/                # Wine/FEX/DXMT/MoltenVK patches
├── runtime-extras/         # Steam bridge, notification helper, etc.
├── tests/                  # Runtime test programs
├── docs/                   # Documentation (this file + more)
├── project-information/    # Engineering write-ups (00-60)
├── mod-injection/          # XXMI/EFMI mod research
├── research/               # General compatibility research
├── CONTRIBUTING.md         # Contribution guidelines
├── LICENSE                 # GPL-3.0-or-later
└── finewine-sources.lock   # Pinned dependency versions
```text

---

## Development Environment Setup

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **macOS** | 26.0+ (Tahoe) | Host OS for FineWine runtime |
| **Xcode** | 16+ | Swift compilation, codesigning |
| **Xcode Command Line Tools** | Latest | `clang`, `make`, `git` |
| **Homebrew** | Latest (Apple Silicon) | Dependencies |
| **Git** | 2.40+ | Version control |

### Homebrew Dependencies

```bash

# Core build tools

brew install bison mingw-w64 pkgconf ccache meson ninja

# Runtime dependencies

brew install freetype gnutls molten-vk sdl2 ffmpeg gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly

# FEX/DXMT build

brew install llvm@23 spirv-tools spirv-llvm-translator glslang

# Signing/notarization (optional, for releases)

brew install osslsigncode
```bash

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/opt/bison/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=26.0
export CC=clang
export CXX=clang++
export BISON="$(brew --prefix bison)/bin/bison"
```bash

### Clone & Initialize

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules (if any)

git submodule update --init --recursive
```bash

### Verify Setup

```bash

# Check toolchain

clang --version
bison --version  # Must be 3.0+
xcodebuild -version

# Run basic test

./scripts/test-finewine-runtime.sh --help
```text

---

## Project Structure & Architecture

### High-Level Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                        FineWine App                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Prefix Mgmt │  │ Wine Runner │  │  UI/UX      │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
└─────────┼────────────────┼────────────────┼────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     FineWine Runtime                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ Wine 12  │ │   FEX    │ │  DXMT    │ │ KosmicKrisp│         │
│  │ (ARM64)  │ │ (x64→ARM)│ │ (D3D11)  │ │ (Vulkan)   │         │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ MoltenVK │ │ vkd3d-p  │ │  MSync   │ │  GStreamer│          │
│  │ (Vulkan) │ │ (D3D12)  │ │ (Sync)   │ │ (Media)   │          │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
└─────────────────────────────────────────────────────────────────┘
```text

### Key Directories

#### `finewine-app/` — Standalone Menu Bar App

```text
finewine-app/
├── Sources/
│   ├── FineWineCore/       # Core logic (Swift)
│   │   ├── Runtime.swift           # Runtime management
│   │   ├── PrefixService.swift     # Prefix operations
│   │   ├── LaunchPlan.swift        # Process launching
│   │   ├── GameFixes.swift         # Per-game compatibility
│   │   └── SteamPlay.swift         # Steam integration
│   ├── FineWine/           # UI (SwiftUI)
│   │   ├── MainWindow.swift
│   │   ├── ConfigurationTab.swift
│   │   └── GameFilesViews.swift
│   └── FineWineApp.swift   # App entry point
├── Resources/
│   ├── Entitlements/       # Hardened runtime entitlements
│   └── Localizable.strings # i18n (6 languages)
├── Tests/                  # Unit tests
├── scripts/
│   ├── build-app.sh        # App bundling
│   ├── sign-app.sh         # Developer ID signing
│   └── notarize-app.sh     # Notarization
└── Package.swift           # SwiftPM manifest
```text

#### `patcher-app/` — FineWine Patcher

```text
patcher-app/
├── Sources/
│   ├── FineWinePatcher/
│   │   ├── PatcherEngine.swift     # Core patching logic
│   │   ├── ModChain.swift          # EFMI mod support
│   │   └── ContentView.swift       # Main UI
│   └── FineWinePatcherApp.swift
├── Resources/
└── scripts/
    └── build-app.sh
```text

#### `scripts/` — Build & Deploy Automation

```text
scripts/
├── build-wine.sh           # Build patched Wine (x64)
├── build-wine-arm.sh       # Build ARM Wine modules
├── build-finewine-runtime.sh # Package FineWine runtime
├── build-fex.sh            # Build FEX emulator
├── build-dxmt.sh           # Build DXMT
├── build-moltenvk.sh       # Build MoltenVK
├── build-kosmickrisp.sh    # Build KosmicKrisp
├── build-vkd3d-proton.sh   # Build vkd3d-proton
├── build-mtld3d.sh         # Build mtld3d
├── build-dxvk.sh           # Build DXVK
├── build-gldirect.sh       # Build GLDirect
├── build-steam-bridge.sh   # Build Steam bridge
├── swap-into-crossover.sh  # Deploy into CrossOver copy
├── create-bottle.sh        # Create game bottle
├── launch-endfield.sh      # Direct game launch (unsupported)
├── notproton-register.sh   # Steam/NotProton integration
├── capture-hang.sh         # Hang snapshot tool
├── 01-capture-failure.sh   # Failure log capture
└── diagnose-vulkan.sh      # Vulkan diagnostics
```text

#### `patches/` — Source Patches

```text
patches/
├── x64/                    # x86_64 Wine patches (CrossOver 26.3)
│   ├── stage1-macos/       # Rosetta 2 signal fixes (13 patches)
│   └── stage2-dwproton/    # Anti-cheat patches from dw-proton
│       ├── em-backports/   # ntoskrnl.exe exports (17)
│       ├── misc/           # int3 hack, NtDelayExecution (4)
│       └── ace-core/       # ACE-CORE driver support (20)
├── ARM/                    # ARM64 Wine patches (CrossOver ARM preview)
│   ├── stage1-macos/       # ARM-specific fixes
│   └── stage2-dwproton/    # ARM anti-cheat patches
├── runtime/                # FineWine runtime patches (150+)
├── fex/                    # FEX patches (17)
├── dxmt/                   # DXMT patches (19)
├── moltenvk/               # MoltenVK patches (10)
├── kosmickrisp/            # KosmicKrisp patches (48)
├── vkd3d-proton/           # vkd3d-proton patches (14)
├── mtld3d/                 # mtld3d patches (3)
├── dxvk/                   # DXVK patches (3)
└── gldirect/               # GLDirect patches (1)
```text

#### `tests/` — Runtime Test Suite

```text
tests/
├── runtime/
│   ├── suite32.c           # 72-check 32-bit test suite
│   ├── code-rewrite.c      # JIT code rewrite tests
│   ├── hang-target.c       # Hang snapshot target
│   ├── cjk.c               # CJK text rendering
│   ├── dlss-metalfx.c      # DLSS via MetalFX
│   ├── vulkan-device.c     # Vulkan device creation
│   ├── d3d12-caps.c        # D3D12 feature caps
│   ├── mac-look.c          # Native Mac controls
│   ├── native-menus.c      # NSMenu integration
│   ├── shader-overlay.c    # Shader compile overlay
│   └── ...                 # 50+ test programs
├── moltenvk/
│   ├── raytracing.c        # Ray tracing tests
│   └── rtpipeline.c        # Ray tracing pipeline
└── make-icons.py           # Icon generation
```python

---

## Coding Standards & Guidelines

### Swift (finewine-app, patcher-app)

#### Style Guide

- **Swift 5.9+** with Swift 6 language mode where possible
- **SwiftFormat** configuration in `.swiftformat` (run via `swift format`)
- **SwiftLint** configuration in `.swiftlint.yml` (CI enforced)

#### Naming Conventions

```swift
// Types: PascalCase
struct PrefixSettings { }
class LaunchPlan { }
enum SyncMode { case msync, winesync, none }

// Functions/Variables: camelCase
func createPrefix(named name: String) -> Prefix { }
var syncMode: SyncMode = .msync

// Constants: PascalCase with context
let DefaultBottleName = "Arknights Endfield"
let MaxShaderCacheSize = 8 * 1024 * 1024 * 1024

// Private: leading underscore
private var _internalCache: [String: Data] = [:]
```javascript

#### Architecture Patterns

- **Protocol-oriented** design for testability
- **Dependency injection** via initializers
- **Async/await** for all I/O operations
- **Structured concurrency** with `TaskGroup` for parallel work
- **Actor isolation** for shared mutable state

```swift
// Example: Protocol for runtime abstraction
protocol WineRuntime {
    var id: String { get }
    var wineVersion: String { get }
    func createPrefix(at url: URL) async throws -> Prefix
    func launch(program: Program, in prefix: Prefix) async throws -> Process
}

// Actor for thread-safe prefix state
actor PrefixState {
    private var runningProcesses: Set<Int> = []
    func register(_ pid: Int) { runningProcesses.insert(pid) }
    func unregister(_ pid: Int) { runningProcesses.remove(pid) }
    var isRunning: Bool { !runningProcesses.isEmpty }
}
```sql

#### Error Handling

```swift
// Typed errors with context
enum FineWineError: LocalizedError {
    case prefixNotFound(String)
    case runtimeMissing(String)
    case codesignFailed(String, underlying: Error)
    case wineLaunchFailed(String, exitCode: Int32)
    
    var errorDescription: String? {
        switch self {
        case .prefixNotFound(let name):
            return "Prefix '\(name)' not found"
        case .wineLaunchFailed(let program, let code):
            return "Failed to launch \(program): exit code \(code)"
        }
    }
}

// Result builders for async operations
func perform<T>(_ operation: @escaping () async throws -> T) async -> Result<T, FineWineError> {
    do { return .success(try await operation()) }
    catch { return .failure(error as? FineWineError ?? .wineLaunchFailed("unknown", exitCode: -1)) }
}
```python

### Bash (scripts/)

#### Style Guide

- **ShellCheck** clean (run `shellcheck scripts/*.sh`)
- **POSIX-compliant** where possible, bash 5+ features OK
- **set -euo pipefail** at top of every script
- **Functions over inline code**

#### Script Template

```bash

# !/usr/bin/env bash

set -euo pipefail

# === Configuration ===

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly PROJECT_ROOT="$(dirname "$SCRIPT_DIR")"
readonly BUILD_DIR="${BUILD_DIR:-$PROJECT_ROOT/build}"

# === Colors ===

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# === Logging ===

log_info()  { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# === Helpers ===

die() { log_error "$*"; exit 1; }
require_cmd() { command -v "$1" >/dev/null || die "Missing required command: $1"; }
