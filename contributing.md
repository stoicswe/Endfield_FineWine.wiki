# Endfield_FineWine Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure & Architecture](#project-structure--architecture)
4. [Coding Standards & Guidelines](#coding-standards--guidelines)
5. [Build & Release Processes](#build--release-processes)
6. [Testing Procedures](#testing-procedures)
7. [CI/CD Pipeline](#cicd-pipeline)
8. [Code Review Procedures](#code-review-procedures)
9. [Debugging & Troubleshooting](#debugging--troubleshooting)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Development Tools & Links](#development-tools--links)

---

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** and other Windows games on Apple Silicon Macs through two complementary projects:

| Component | Description | Target Games |
|-----------|-------------|--------------|
| **FineWine (standalone)** | Menu bar app with native ARM64 Wine, FEX for x64/32-bit, DXMT for D3D11→Metal, MoltenVK for Vulkan/D3D12 | Many: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, etc. |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 to run Endfield's ACE anti-cheat on macOS | Arknights: Endfield only |

**Key Technical Achievements:**
- Two novel Rosetta 2 signal-handling fixes in `ntdll.so`
- Port of Linux `dw-proton` ACE anti-cheat patches to CrossOver Wine
- Surgical module swap architecture (only 3 core modules replaced)
- DXMT + `-force-d3d11` graphics pipeline achieving 120 FPS on M4 Pro

**Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 & 27.0 |
| **Hardware** | Apple Silicon (M1/M2/M3/M4) | Intel not supported |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **CrossOver** | 26.3 (licensed) | For Patcher workflow only |
| **Git** | Latest | For source management |

### Build Dependencies (via Homebrew)

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config git make flex

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional: for DXVK/Vulkan work

brew install meson glslang

# For GPTK4 integration (optional but recommended)

# Download from: https://developer.apple.com/games/game-porting-toolkit/

```bash

### Repository Setup

```bash

# Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Verify submodules (if any)

git submodule update --init --recursive
```bash

### Environment Variables

```bash

# Required for CrossOver Wine build

export MACOSX_DEPLOYMENT_TARGET=15.0
export BISON="$(brew --prefix bison)/bin/bison"

# For FineWine runtime build

export FINEWINE_SOURCES_LOCK="finewine-sources.lock"
```bash

---

## Project Structure & Architecture

### High-Level Architecture

```text
Endfield_FineWine/
├── .github/                    # CI/CD workflows & scripts
│   ├── scripts/                # Automation scripts (release, wiki, discord, etc.)
│   └── workflows/              # GitHub Actions workflows
├── docs/                       # Documentation (this file + user guides)
│   ├── project-information/    # Engineering write-ups (numbered 00-48)
│   ├── images/                 # Screenshots & diagrams
│   ├── installation.md         # User installation guide
│   ├── troubleshooting.md      # Common issues & fixes
│   ├── technical.md            # Technical architecture deep-dive
│   ├── performance.md          # Hardware specs & benchmarks
│   ├── graphics-performance.md # Graphics backends & GPTK4
│   ├── finewine-runtime-format.md # Runtime description format
│   └── notproton.md            # Steam/NotProton integration
├── finewine-app/               # FineWine standalone app (Swift/SwiftUI)
│   ├── Sources/
│   │   ├── FineWineCore/       # Core logic: prefixes, runtime, settings
│   │   └── FineWine/           # UI: menu bar, windows, settings tabs
│   ├── Tests/                  # Unit & integration tests
│   ├── Resources/              # Localizations, assets
│   ├── scripts/                # Build & packaging scripts
│   └── README.md               # App-specific documentation
├── patcher-app/                # FineWine Patcher GUI (Swift/SwiftPM)
│   ├── Sources/
│   │   └── FineWinePatcher/    # Patching engine, UI, CrossOver detection
│   ├── Tests/
│   └── README.md
├── patches/                    # Wine patches (organized by target)
│   ├── x64/                    # x86_64 patches (Rosetta)
│   │   ├── stage1-macos/       # Rosetta 2 signal fixes (NOVEL)
│   │   └── stage2-dwproton/    # dw-proton ACE patches ported
│   ├── ARM/                    # ARM64 patches (CrossOver ARM preview)
│   ├── runtime/                # FineWine runtime patches (macOS integration)
│   ├── dxmt/                   # DXMT patches
│   ├── moltenvk/               # MoltenVK patches
│   ├── fex/                    # FEX emulator patches
│   ├── dxvk/                   # DXVK patches
│   ├── kosmickrisp/            # KosmicKrisp (Mesa Vulkan) patches
│   ├── vkd3d-proton/           # vkd3d-proton patches
│   ├── mtld3d/                 # mtld3d (D3D9→Metal) patches
│   ├── gldirect/               # GLDirect patches
│   └── README.md               # Patch inventory & licensing
├── scripts/                    # Build, deploy, test scripts
│   ├── build-wine.sh           # Main Wine build orchestrator
│   ├── build-finewine-runtime.sh # FineWine runtime builder
│   ├── swap-into-crossover.sh  # Module swap into CrossOver
│   ├── create-bottle.sh        # Bottle creation & configuration
│   ├── launch-endfield.sh      # Game launch helper
│   ├── notproton-register.sh   # NotProton/Steam integration
│   ├── build-dxmt.sh           # DXMT builder
│   ├── build-moltenvk.sh       # MoltenVK builder
│   ├── build-fex.sh            # FEX builder
│   ├── build-kosmickrisp.sh    # KosmicKrisp builder
│   ├── build-vkd3d-proton.sh   # vkd3d-proton builder
│   ├── test-finewine-runtime.sh # Runtime test suite
│   ├── 01-capture-failure.sh   # Debug log capture
│   └── lib/                    # Shared script utilities
├── tests/                      # Test programs & runtime tests
│   ├── runtime/                # C test programs for runtime validation
│   └── test-msync-waitall.py   # MSync test
├── runtime-extras/             # Additional runtime components
│   ├── steam-bridge/           # Steam client bridge (lsteamclient)
│   ├── notification-helper/    # macOS notifications helper
│   ├── dialog-answerer/        # CoD startup dialog auto-responder
│   └── steam-helper/           # Steam stand-in for HoYoverse games
├── mod-injection/              # Research: XXMI/EFMI mod loading (docs only)
├── CONTRIBUTING.md             # Contribution guidelines
├── finewine-sources.lock       # Pinned source versions for reproducibility
└── README.md                   # Project overview & quick start
```text

### Core Technical Architecture

#### FineWine Standalone App

- **Runtime**: Custom Wine build (ARM64 host, ARM64EC/x86_64 Windows via FEX)
- **Graphics**: DXMT (D3D11→Metal), MoltenVK (Vulkan→Metal), optional DXVK/vkd3d-proton
- **Prefix Management**: Isolated Wine prefixes with per-prefix settings
- **macOS Integration**: Native file dialogs, menus, controls, Dock progress, notifications

#### FineWine Patcher

- **Target**: CrossOver 26.3 (licensed, x86_64 under Rosetta 2)
- **Module Swap**: Only 3 core modules replaced:
  - `ntdll.so` — Rosetta signal fixes + QPC timing
  - `kernel32.dll` — KiUser*Dispatcher int3 spoof
  - `ntoskrnl.exe` — 17 ACE kernel function backports
- **Code Signing**: Ad-hoc re-seal of patched bundle preserving CodeWeavers signatures

#### Key Innovations (from `docs/technical.md`)

1. **Rosetta 2 Bug Fix 1**: Multi-byte NOP (`0F 1F`) fault handling
2. **Rosetta 2 Bug Fix 2**: Privileged instruction (`mov cr3`) mis-classification
3. **ACE Anti-Cheat Port**: From Linux `dw-proton` (17 ntoskrnl exports + int3 spoof + QPC timing)
4. **Surgical Module Swap**: Minimal 64-bit Wine, swap only 3 modules into CrossOver
5. **LC_RPATH Fix**: `install_name_tool` to inject CrossOver's `lib64` rpath into `ntdll.so`

---

## Coding Standards & Guidelines

### Swift (FineWine App & Patcher)

```swift
// File: FineWineCore/PrefixSettings.swift
// ✅ Good: Clear naming, documentation, property wrappers
@propertyWrapper
struct UserDefault<T> {
    let key: String
    let defaultValue: T
    
    var wrappedValue: T {
        get { UserDefaults.standard.object(forKey: key) as? T ?? defaultValue }
        set { UserDefaults.standard.set(newValue, forKey: key) }
    }
}

// ✅ Good: Protocol-oriented design for testability
protocol PrefixServiceProtocol {
    func createPrefix(name: String, settings: PrefixSettings) async throws -> Prefix
    func applySettings(_ settings: PrefixSettings, to prefix: Prefix) async throws
}

// ✅ Good: Async/await for I/O operations
func createPrefix(name: String, settings: PrefixSettings) async throws -> Prefix {
    let prefix = Prefix(id: UUID(), name: name, settings: settings)
    try await prefixStorage.save(prefix)
    return prefix
}
```javascript

**Swift Guidelines:**
- Use `async/await` for all I/O (file, process, network)
- Prefer value types (structs) over classes
- Protocol-oriented design for testability
- Comprehensive inline documentation (`///`)
- SwiftLint configuration in `.swiftlint.yml` (if present)
- Minimum deployment target: macOS 15.0

### C (Wine Patches)

```c
// File: dlls/ntdll/unix/signal_x86_64.c
// ✅ Good: Clear comments explaining the Rosetta bug
/* Rosetta 2 incorrectly faults on multi-byte NOP (0F 1F).
- VMProtect emits these pervasively. Decode length and skip. */
static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context, DWORD code)
{
    if (code == 0x1F) {  // 0F 1F = multi-byte NOP
        UINT8 modrm = fetch_byte(thread, context->Rip + 2);
        UINT8 len = 3 + modrm_len(modrm);
        context->Rip += len;
        return TRUE;
    }
    return FALSE;
}

// ✅ Good: Privileged instruction detection
/* Rosetta delivers invalid-opcode for 'mov rbx, cr3' instead of #GP.
- Match Linux behavior: deliver EXCEPTION_PRIV_INSTRUCTION. */
if (is_privileged_instr(fault_addr)) {
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
}
```javascript

**C Guidelines:**
- Follow Wine's existing code style (indentation, naming)
- Comment *why* not *what* — especially for macOS/Rosetta workarounds
- Use Wine's helper functions (`is_privileged_instr`, `RtlVirtualUnwind2`)
- Minimize diff scope — surgical patches preferred
- Include `FIXME` comments for known limitations

### Shell Scripts (Build/Deploy)

```bash

# !/usr/bin/env bash

# File: scripts/build-wine.sh

# ✅ Good: Strict mode, clear functions, error handling

set -euo pipefail

# Colors for output

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly NC='\033[0m'

log_info() { echo -e "${GREEN}[INFO]${NC} $*"; }
log_error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }

# ✅ Good: Modular steps with clear dependencies

build_wine64() {
    local build_dir="$BUILDROOT/wine64"
    mkdir -p "$build_dir"
    cd "$build_dir"
    
# CrossOver 26.3 uses Wine 11.0 - build 64-bit only

    arch -x86_64 "$SRC/configure" \
        --enable-win64 \
        --disable-tests \
        --without-x \
        --with-vulkan \
        CC=clang CXX=clang++
    
    make -j"$(sysctl -n hw.ncpu)"
}
```python

**Shell Guidelines:**
- `set -euo pipefail` at top
- Functions for each logical step
- Descriptive variable names (`readonly` for constants)
- Color-coded logging (info/warn/error)
- Check prerequisites before execution
- Support `--dry-run` where applicable

### Patch Format Standards

```diff

# File: patches/x64/stage1-macos/0001-ntdll-Rosetta-NOP-skip.patch

# ✅ Good: Clear subject, author, description

From: FineWine Team <finewine@example.com>
Subject: [PATCH 1/2] ntdll: Skip multi-byte NOP (0F 1F) on Rosetta 2

Rosetta 2 raises illegal-instruction faults on 0F 1F NOPs.
VMProtect/TenProtect emits these pervasively. Decode the
instruction length and advance RIP past it.

Signed-off-by: FineWine Team <finewine@example.com>
---
 dlls/ntdll/unix/signal_x86_64.c | 25 +++++++++++++++++++++++++
 1 file changed, 25 insertions(+)

diff --git a/dlls/ntdll/unix/signal_x86_64.c b/dlls/ntdll/unix/signal_x86_64.c
index abc123..def456 100644
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -123,6 +123,31 @@ static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context, DWORD code)
- case 0x1F:  /* 0F 1F = multi-byte NOP */
- {
- UINT8 modrm = fetch_byte(thread, context->Rip + 2);
- UINT8 len = 3 + modrm_len(modrm);
- context->Rip += len;
- return TRUE;
- }
```html

**Patch Guidelines:**
- One logical change per patch
- `git format-patch` compatible format
- `Signed
