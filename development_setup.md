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
12. [Development Tools & Links](#development-tools--links)

---

## Project Overview

FineWine is a compatibility layer for running Windows games on Apple Silicon Macs. It consists of two main projects:

| Component | Description | Target |
|-----------|-------------|--------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (ARM64 + FEX) | Many games; macOS 26+ |
| **FineWine Patcher** | Patches CrossOver 26.3 for Arknights: Endfield + ACE anti-cheat | Endfield only; macOS 15+ |

### Key Technologies

- **Wine 12** (native ARM64) - Windows compatibility layer
- **FEX** - x86_64/32-bit emulation on ARM64 (no Rosetta 2)
- **DXMT** - Direct3D 10/11 → Metal translation
- **KosmicKrisp / MoltenVK** - Vulkan → Metal
- **vkd3d-proton** - Direct3D 12 → Vulkan
- **MSync** - Mach semaphore-based synchronization

---

## Development Environment Setup

### Prerequisites

```bash

# macOS 26+ (Tahoe) for FineWine standalone

# macOS 15+ (Sequoia) for FineWine Patcher

# Required tools

xcode-select --install                    # Xcode Command Line Tools
brew install git cmake ninja pkg-config   # Build tools
brew install llvm mingw-w64 bison         # Cross-compilation toolchain
brew install python3                      # For build scripts

# For FineWine Patcher

softwareupdate --install-rosetta --agree-to-license  # Rosetta 2

# CrossOver 26.3 (licensed) from codeweavers.com

```bash

### Repository Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if any

git submodule update --init --recursive

# Set up Python environment for scripts

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # If exists
```python

### Environment Variables

```bash

# Build configuration

export CX_VER="26.3.0"                    # CrossOver version to target
export BUILD_DIR="./build"                # Build output directory
export JOBS=$(sysctl -n hw.ncpu)          # Parallel jobs
export MACOSX_DEPLOYMENT_TARGET=15.0      # Minimum macOS version

# For FineWine runtime

export FINEWINE_UNLOCKED=1                # Allow unlocked source versions (dev only)
export WINE_TAG="wine-12.0-rc1"           # Wine version to build
export FEX_COMMIT="76adaa0f"              # FEX commit (FEX-2612)
```python

### IDE Configuration

**VS Code** (recommended):
```json
// .vscode/settings.json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "files.associations": {
    "*.swift": "swift",
    "*.c": "c",
    "*.h": "c"
  },
  "editor.formatOnSave": true,
  "[swift]": {
    "editor.defaultFormatter": "swiftlang.swift-vscode"
  }
}
```text

**Xcode** for Swift components:
- Open `finewine-app/FineWine.xcodeproj` or `patcher-app/Patcher.xcodeproj`
- Set signing to "Sign to Run Locally" for development

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/                    # GitHub Actions helper scripts
│   └── workflows/                  # CI/CD pipelines
├── docs/                           # Documentation (this file + more)
│   ├── images/
│   ├── project-information/        # Engineering write-ups (00-60)
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   ├── performance.md
│   ├── graphics-performance.md
│   ├── finewine-runtime-format.md
│   └── notproton.md
├── finewine-app/                   # FineWine standalone app (Swift)
│   ├── Sources/
│   │   ├── FineWineCore/           # Core logic (prefixes, runtime, settings)
│   │   ├── FineWine/               # UI (SwiftUI)
│   │   └── FineWineApp.swift
│   ├── Resources/
│   ├── Tests/
│   ├── scripts/                    # Build & packaging scripts
│   ├── Package.swift               # SwiftPM manifest
│   └── README.md
├── patcher-app/                    # FineWine Patcher (Swift)
│   ├── Sources/
│   │   └── FineWinePatcher/
│   ├── Resources/
│   ├── Tests/
│   ├── scripts/
│   ├── Package.swift
│   └── README.md
├── patches/                        # Wine/FEX/DXMT/MoltenVK patches
│   ├── x64/                        # x86_64 (Rosetta) patches
│   │   ├── stage1-macos/           # Rosetta signal fixes
│   │   └── stage2-dwproton/        # Anti-cheat patches (dw-proton port)
│   ├── ARM/                        # ARM64 (CrossOver ARM) patches
│   ├── runtime/                    # FineWine runtime patches
│   ├── fex/                        # FEX emulator patches
│   ├── dxmt/                       # DXMT patches
│   ├── moltenvk/                   # MoltenVK patches
│   ├── kosmickrisp/                # KosmicKrisp (Mesa) patches
│   ├── vkd3d-proton/               # vkd3d-proton patches
│   ├── dxvk/                       # DXVK patches
│   ├── mtld3d/                     # mtld3d patches
│   ├── gldirect/                   # GLDirect patches
│   └── README.md
├── scripts/                        # Build, deploy, test scripts
│   ├── build-wine.sh               # Build patched Wine (x64)
│   ├── build-wine-arm.sh           # Build patched Wine (ARM64)
│   ├── build-finewine-runtime.sh   # Build FineWine runtime
│   ├── build-fex.sh                # Build FEX emulator
│   ├── build-dxmt.sh               # Build DXMT
│   ├── build-moltenvk.sh           # Build MoltenVK
│   ├── build-kosmickrisp.sh        # Build KosmicKrisp
│   ├── build-vkd3d-proton.sh       # Build vkd3d-proton
│   ├── build-dxvk.sh               # Build DXVK
│   ├── build-mtld3d.sh             # Build mtld3d
│   ├── build-gldirect.sh           # Build GLDirect
│   ├── build-steam-bridge.sh       # Build Steam bridge
│   ├── swap-into-crossover.sh      # Deploy into CrossOver copy
│   ├── create-bottle.sh            # Create game bottle
│   ├── launch-endfield.sh          # Launch game (debug)
│   ├── notproton-register.sh       # NotProton integration
│   ├── capture-hang.sh             # Hang snapshot tool
│   ├── 01-capture-failure.sh       # Failure capture
│   ├── diagnose-vulkan.sh          # Vulkan diagnostics
│   ├── collect-licenses.py         # License collection
│   └── lib/                        # Shared script libraries
├── runtime-extras/                 # Additional runtime components
│   ├── steam-bridge/               # Steam compatibility bridge
│   ├── steam-helper/               # steam.exe stand-in
│   ├── notification-helper/        # macOS notifications
│   ├── dialog-answerer/            # CoD dialog auto-answer
│   └── hang-snapshot/              # Hang snapshot tool
├── tests/                          # Test programs
│   ├── runtime/                    # Runtime test suite
│   ├── moltenvk/                   # MoltenVK tests
│   └── winemac/                    # Winemac tests
├── mod-injection/                  # XXMI/EFMI mod research
├── research/                       # General research notes
├── CONTRIBUTING.md                 # Contribution guidelines
├── LICENSE                         # GPL-3.0-or-later
├── finewine-sources.lock           # Pinned source versions
└── README.md                       # Project overview
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                        FineWine App                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Prefix Mgmt │  │ Runtime Mgmt│  │   Settings  │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
└─────────┼────────────────┼────────────────┼────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FineWine Runtime                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ Wine 12  │ │   FEX    │ │  DXMT    │ │ MoltenVK │           │
│  │ (ARM64)  │ │ (x64→ARM)│ │ (D3D11)  │ │ (Vulkan) │           │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │ KosmicK. │ │ vkd3d-p. │ │  DXVK    │ │  mtld3d  │           │
│  │ (Vulkan) │ │ (D3D12)  │ │ (D3D9)   │ │ (D3D9)   │           │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      macOS System                                │
│  Metal • MetalFX • Game Mode • AppKit • Virtualization          │
└─────────────────────────────────────────────────────────────────┘
```text

### FineWine Patcher Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                      FineWine Patcher                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  Patcher    │  │  Automated  │  │   Tools     │             │
│  │  Engine     │  │   Setup     │  │  (Bottle,   │             │
│  │  (Swift)    │  │  (Swift)    │  │   GPTK,     │             │
│  └──────┬──────┘  └──────┬──────┘  │   Metal HUD)│             │
└─────────┼────────────────┼──────────┴──────┬───────┘             │
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Build Pipeline                               │
│  1. build-wine.sh  →  2. swap-into-crossover.sh  →  3. Sign    │
│     (patched Wine)      (module swap + rpath)      (ad-hoc)     │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│              CrossOver_Endfield_Patch.app                        │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐               │
│  │ ntdll.so    │ │ kernel32.dll│ │ ntoskrnl.exe│  (patched)    │
│  │ + Rosetta   │ │ + int3 hack │ │ + em-backpts│               │
│  └─────────────┘ └─────────────┘ └─────────────┘               │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐               │
│  │ lsass.exe   │ │ wineboot.exe│ │ wineserver  │  (ACE-CORE)   │
│  └─────────────┘ └─────────────┘ └─────────────┘               │
│  + D3DMetal/GPTK4 (optional) + MoltenVK 1.4.2                   │
└─────────────────────────────────────────────────────────────────┘
```text

---

## Coding Standards & Guidelines

### Swift (FineWine App & Patcher)

```swift
// File: FineWineCore/PrefixSettings.swift
// ✅ Good: Clear naming, documentation, property wrappers

/// Graphics backend selection for a prefix.
/// - Note: Changing this requires a prefix restart.
@Setting(\.graphicsBackend)
var graphicsBackend: GraphicsBackend = .d3dmetal

/// MetalFX upscaling configuration.
@Setting(\.metalFXUpscaling)
var metalFXUpscaling: MetalFXUpscaling = .auto

// ✅ Good: Computed properties for derived state
var effectiveVulkanDriver: VulkanDriver {
    if #available(macOS 26, *), runtime.hasKosmicKrisp {
        return vulkanDriver
    }
    return .moltenvk
}

// ❌ Avoid: Force unwrapping, implicit optionals
// let url = URL(string: path)!  // Bad

// ✅ Good: Safe unwrapping with context
guard let url = URL(string: path) else {
    throw PrefixError.invalidPath(path)
}
```javascript

**Swift Style Guide:**
- Use SwiftLint (configured in `.swiftlint.yml`)
- 4-space indentation, no tabs
- Trailing commas in multi-line collections
- `// MARK:` for section organization
- Document public APIs with `///`
- Prefer `struct` over `class` for value types
- Use `@MainActor` for UI-related code

### C/C++ (Wine Patches & Runtime)

```c
// File: dlls/ntdll/unix/signal_x86_64.c
// ✅ Good: Clear comments, consistent formatting

/* Handle multi-byte NOP (0F 1F /0) faults from Rosetta 2.
- VMProtect emits these pervasively; Rosetta faults on some forms.
- We decode the instruction length and advance RIP past it. */
static BOOL handle_0f1f_nop(THREAD *thread, EXCEPTION_RECORD *rec, CONTEXT *ctx)
{
    BYTE *rip = (BYTE *)ctx->Rip;
    UINT len = decode_0f1f_length(rip);
    
    if (len)
    {
        ctx->Rip += len;
        return TRUE;
    }
