# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build System & Release Process](#build-system--release-process)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Debugging & Troubleshooting](#debugging--troubleshooting)
9. [Contribution Guidelines](#contribution-guidelines)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools & Resources](#development-tools--resources)

---

## Project Overview

**Endfield_FineWine** enables running *Arknights: Endfield* (and other Windows games) on Apple Silicon Macs through two complementary approaches:

| Component | Description | Requirements |
|-----------|-------------|--------------|
| **FineWine (standalone)** | Menu bar app with native ARM64 Wine, FEX for x86_64/32-bit, DXMT for D3D11→Metal, MoltenVK for Vulkan/D3D12 | macOS 26+, no CrossOver, no Rosetta 2 |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 to run Endfield with ACE anti-cheat support | CrossOver 26.3 (licensed), Rosetta 2, macOS 15+ |

### Key Technical Achievements

- **Two novel Rosetta 2 fixes** in `ntdll` signal handling (multi-byte NOP skip + privileged instruction classification)
- **ACE anti-cheat compatibility** via dw-proton patch port (17 ntoskrnl.exe backports, int3 dispatcher spoof, QPC timing)
- **Surgical module swap** architecture (only 3 core modules replaced in CrossOver)
- **Graphics pipeline**: DXMT + `-force-d3d11` for optimal performance (120 FPS on M4 Pro)

---

## Development Environment Setup

### Prerequisites

```bash

# macOS version

macOS 15 (Sequoia) or newer (tested on 26.5, 27.0)

# Hardware

Apple Silicon (M1/M2/M3/M4 series)
16 GB+ unified memory recommended

# Required tools

xcode-select --install                    # Xcode Command Line Tools
brew install git                          # Git
brew install bison mingw-w64 meson pkg-config  # Build dependencies

# Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# CrossOver 26.3 (licensed) - for patcher development

# Download from: https://www.codeweavers.com/crossover

```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```bash

### Build Environment Verification

```bash

# Verify toolchain

clang --version
bison --version  # Must be >= 3.0 (Homebrew bison, not system /usr/bin/bison)
meson --version
x86_64-w64-mingw32-gcc --version

# Verify CrossOver installation

ls /Applications/CrossOver.app
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Should output: 26.3.0

```bash

### Environment Variables

```bash

# Add to ~/.zshrc or ~/.bash_profile

export PATH="/opt/homebrew/bin:/opt/homebrew/opt/bison/bin:$PATH"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BISON="$(brew --prefix bison)/bin/bison"
```bash

---

## Project Structure & Architecture

### Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── workflows/           # CI/CD pipelines
│   │   ├── build.yml        # Main build workflow
│   │   ├── nightly.yml      # Nightly builds
│   │   └── update-wiki.yml  # Wiki documentation generator
│   └── scripts/             # GitHub Actions helper scripts
│
├── docs/                    # User & developer documentation
│   ├── installation.md      # Installation guide
│   ├── troubleshooting.md   # Common issues & fixes
│   ├── technical.md         # Technical architecture
│   ├── performance.md       # Performance benchmarks
│   ├── graphics-performance.md
│   ├── finewine-runtime-format.md
│   ├── notproton.md         # Steam/NotProton integration
│   └── project-information/ # Engineering write-ups (00-35)
│
├── finewine-app/            # FineWine standalone app (Swift/SwiftUI)
│   ├── Sources/
│   │   ├── FineWineCore/    # Core logic
│   │   ├── FineWineUI/      # SwiftUI views
│   │   └── FineWineRuntime/ # Runtime integration
│   ├── Resources/
│   ├── Tests/
│   ├── Package.swift
│   └── README.md
│
├── patcher-app/             # FineWine Patcher app (Swift/SwiftUI)
│   ├── Sources/
│   │   ├── FineWinePatcher/
│   │   │   ├── PatcherEngine.swift
│   │   │   ├── ContentView.swift
│   │   │   ├── ModChain.swift
│   │   │   └── ...
│   ├── Resources/
│   ├── Tests/
│   ├── Package.swift
│   └── README.md
│
├── patches/                 # Wine patches (organized by target)
│   ├── x64/
│   │   ├── stage1-macos/    # Rosetta 2 fixes (2 patches)
│   │   ├── stage2-dwproton/ # dw-proton ACE patches
│   │   │   ├── em-backports/    # 17 ntoskrnl.exe functions
│   │   │   ├── misc/            # int3 hack, NtDelayExecution QPC
│   │   │   └── ace-core/        # ACE-CORE regression fixes
│   │   └── moltenvk/        # MoltenVK patches
│   ├── ARM/                 # CrossOver ARM patches
│   ├── dxvk/                # DXVK patches
│   ├── dxmt/                # DXMT patches
│   ├── fex/                 # FEX patches
│   ├── runtime/             # FineWine runtime patches
│   ├── moltenvk/            # MoltenVK patches (ray tracing, DLSS)
│   └── README.md            # Patch inventory & licensing
│
├── scripts/                 # Build, deploy, and utility scripts
│   ├── build-wine.sh        # Main Wine build script
│   ├── build-wine-arm.sh    # ARM Wine build
│   ├── build-finewine-runtime.sh
│   ├── build-fex.sh
│   ├── build-dxmt.sh
│   ├── build-moltenvk.sh
│   ├── swap-into-crossover.sh    # Deploy patched modules to CrossOver
│   ├── create-bottle.sh     # Create & configure game bottle
│   ├── launch-endfield.sh   # Launch game with debug options
│   ├── notproton-register.sh # NotProton integration
│   ├── 01-capture-failure.sh # Debug log capture
│   ├── lib/                 # Shared libraries
│   │   ├── fex-pkg_resources.py
│   │   ├── glib-pyshim/
│   │   ├── make-game-loader.sh
│   │   ├── build-steam-helper.sh
│   │   └── menu-helper.sh
│   └── README.md
│
├── runtime-extras/          # Additional runtime components
│   ├── steam-bridge/        # Steam client bridge
│   └── steam-helper/        # steam.exe stand-in
│
├── tests/                   # Test suite
│   ├── runtime/             # Runtime tests (C programs)
│   │   ├── compat-switches.c
│   │   ├── game-cases.c
│   │   ├── media.c
│   │   ├── scan-memory.c
│   │   ├── code-rewrite.c
│   │   └── ...
│   └── test-msync-waitall.py
│
├── CONTRIBUTING.md          # Contribution guidelines
├── LICENSE                  # License information
└── README.md                # Project overview
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                        Endfield_FineWine                        │
├─────────────────────────────────────────────────────────────────┤
│  FineWine (Standalone)          │  FineWine Patcher             │
│  ─────────────────────────      │  ─────────────────────        │
│  • Native ARM64 Wine            │  • Patches CrossOver 26.3     │
│  • FEX (x86_64/32-bit emu)      │  • Surgical module swap       │
│  • DXMT (D3D11→Metal)           │  • 3 modules: ntdll.so,       │
│  • MoltenVK (Vulkan→Metal)      │    kernel32.dll, ntoskrnl.exe │
│  • MSync (Mach semaphores)      │  • GPTK4/D3DMetal 4 optional  │
│  • MetalFX upscaling            │  • Creates game bottle        │
│  • Game Mode integration        │  • Manages launch options     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Shared Components                            │
├─────────────────────────────────────────────────────────────────┤
│  • Wine patches (patches/)           • Build scripts (scripts/) │
│  • Runtime format (finewine-runtime-format.md)                  │
│  • Documentation (docs/)                                        │
│  • Test suite (tests/)                                          │
└─────────────────────────────────────────────────────────────────┘
```text

### Core Module Swap Architecture

The patcher replaces only **3 critical modules** in CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

**LC_RPATH Fix**: `ntdll.so` must have `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal chain.

---

## Coding Standards & Guidelines

### General Principles

1. **Minimal, surgical changes** - Only modify what's necessary for compatibility
2. **Upstream-first** - Prefer upstream Wine/Proton patches over custom hacks
3. **Preserve signatures** - Keep CodeWeavers/Apple signatures intact where possible
4. **Document everything** - Every patch needs a clear rationale and source reference
5. **Test on real hardware** - CI builds verify compilation; hardware tests verify functionality

### Swift Code Style (FineWine Apps)

```swift
// File: FineWineCore/PrefixService.swift
// ✅ Good: Clear naming, documentation, error handling

/// Manages Wine prefixes for FineWine.
/// Handles creation, configuration, and lifecycle of prefixes.
final class PrefixService {
    
    /// Creates a new prefix with the specified profile.
    /// - Parameters:
    ///   - name: User-visible prefix name
    ///   - profile: Configuration profile (standard, endfield, etc.)
    ///   - runtime: Wine runtime to use
    /// - Returns: The created prefix or throws an error
    func createPrefix(
        named name: String,
        profile: PrefixProfile,
        runtime: WineRuntime
    ) async throws -> Prefix {
        // Implementation...
    }
    
    /// Applies configuration settings to a prefix.
    /// Stops the prefix's wineserver before applying changes.
    func applySettings(_ settings: PrefixSettings, to prefix: Prefix) async throws {
        try await stopPrefix(prefix)
        // Apply registry, environment, etc.
        try await startPrefix(prefix)
    }
}

// ❌ Avoid: Force unwrapping, unclear names, missing documentation
func makePrefix(_ n: String) -> Prefix { ... }
```bash

### Shell Script Standards

```bash

# !/usr/bin/env bash

# File: scripts/build-wine.sh

# ✅ Good: Strict mode, clear functions, error handling

set -euo pipefail
IFS=$'\n\t'

# Colors for output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

log_info() { echo -e "${GREEN}[INFO]${NC} $*"; }
log_warn() { echo -e "${YELLOW}[WARN]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*"; }

# Each major step is a function

build_wine64() {
    log_info "Building 64-bit Wine..."

# Implementation with proper error checking

}

# Main entry point

main() {
    case "${1:-all}" in
        deps) install_deps ;;
        fetch) fetch_source ;;
        apply) apply_patches ;;
        configure) configure_build ;;
        build) build_wine64 ;;
        all)
            install_deps
            fetch_source
            apply_patches
            configure_build
            build_wine64
            ;;
        *) log_error "Unknown command: $1"; exit 1 ;;
    esac
}

main "$@"
```bash

### C Code Standards (Wine Patches)

```c
/* File: dlls/ntdll/unix/signal_x86_64.c */
/* ✅ Good: Clear comments, matches Wine style, minimal changes */

/* Rosetta 2 fix: skip multi-byte 0F 1F NOPs that Rosetta faults on.
- VMProtect/TenProtect emits these pervasively (100k+ per launch).
- CrossOver's handle_cet_nop already handles 0F 1E (CET); add 0F 1F case. */
static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context, EXCEPTION_RECORD *record)
{
    /* ... existing 0F 1E handling ... */
    
    /* NEW: Handle 0F 1F multi-byte NOPs */
    if (opcode[0] == 0x0F && opcode[1] == 0x1F) {
        unsigned int len = decode_nop_length(opcode);
        context->Rip += len;
        return TRUE;
    }
    return FALSE;
}

/* Rosetta 2 fix: deliver EXCEPTION_PRIV_INSTRUCTION for privileged instructions.
- ACE-BASE.sys probes CR3 (mov rbx, cr3) as anti-VM check.
- On Linux this raises #GP → EXCEPTION_PRIV_INSTRUCTION.
- Rosetta raises invalid opcode → was EXCEPTION_ILLEGAL_INSTRUCTION.
- Fix: check is_privileged_instr() and deliver correct exception. */
LONG segv_handler(EXCEPTION_POINTERS *pep)
{
    if (is_privileged_instr(pep->ExceptionRecord->ExceptionAddress)) {
        pep->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
    }
    /* ... rest of handler ... */
}
```html

### Patch Documentation Standards

Every patch in `patches/` must include:

```markdown

# patches/x64/stage1-macos/0001-ntdll-Handle-0F-1F-NOPs.patch

#

# Subject: [PATCH] ntdll: Handle 0F 1F multi-byte NOPs in Rosetta 2 signal handler

#

# VMProtect/T
