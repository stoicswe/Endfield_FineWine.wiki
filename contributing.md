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

**FineWine** is a compatibility layer for running Windows games on Apple Silicon Macs. It consists of two main projects:

| Component | Description | Target |
|-----------|-------------|--------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (ARM64 + FEX) | Many games; macOS 26+ |
| **FineWine Patcher** | Patches CrossOver 26.3 for Arknights: Endfield + ACE anti-cheat | Endfield only; macOS 15+ |

### Key Technologies

- **Wine 12** (native ARM64) with FineWine patches
- **FEX** — x86_64/32-bit emulation on ARM64 (no Rosetta 2)
- **DXMT** — Direct3D 10/11 → Metal translation
- **KosmicKrisp / MoltenVK** — Vulkan → Metal
- **vkd3d-proton** — Direct3D 12 → Vulkan
- **MSync** — Mach semaphore-based Wine synchronization

### Project Links

- **Repository**: https://github.com/stoicswe/Endfield_FineWine
- **Website**: https://endfield-finewine.web.app
- **Wiki**: Auto-generated via GitHub Actions

---

## Development Environment Setup

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| macOS | 26+ (FineWine), 15+ (Patcher) | Host OS |
| Xcode Command Line Tools | Latest | Compiler, SDK |
| Homebrew | Latest (ARM64, `/opt/homebrew`) | Dependencies |
| Git | Latest | Version control |
| Rust | Latest (via rustup) | mtld3d, KosmicKrisp |
| llvm-mingw | 20261202+ | Windows cross-compilation |

### Required Homebrew Packages

```bash

# Core build tools

brew install bison mingw-w64 pkgconf ccache meson ninja

# Runtime dependencies

brew install freetype gnutls molten-vk sdl2 ffmpeg gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly

# FEX/DXMT/KosmicKrisp dependencies

brew install llvm@23 spirv-tools spirv-llvm-translator glslang vulkan-headers vulkan-loader

# Code signing & notarization (for releases)

brew install osslsigncode
```python

### Python Environment

```bash

# The project uses Python for various scripts

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt  # If exists, otherwise minimal deps
```python

### Repository Clone & Initial Setup

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Initialize submodules if any

git submodule update --init --recursive

# Verify environment

./scripts/build-wine.sh deps  # Installs/checks build dependencies
```python

### IDE Recommendations

| IDE | Configuration |
|-----|---------------|
| **VS Code** | Install: `rust-analyzer`, `C/C++`, `Python`, `Swift` extensions |
| **Xcode** | Required for `patcher-app` (SwiftUI) and `finewine-app` (Swift) |
| **CLion** | Good for C/C++ Wine/FEX/DXMT work |

---

## Project Structure & Architecture

### Top-Level Structure

```text
Endfield_FineWine/
├── .github/                    # GitHub Actions workflows
│   ├── scripts/                # CI helper scripts
│   └── workflows/              # Build, nightly, release, wiki
├── build/                      # Build artifacts (gitignored)
├── docs/                       # Documentation (this file + more)
│   ├── images/                 # Screenshots, diagrams
│   └── project-information/    # Engineering write-ups (00-60)
├── finewine-app/               # FineWine standalone menu bar app (Swift)
│   ├── Sources/                # Swift source code
│   ├── Resources/              # Assets, entitlements, licenses
│   ├── Tests/                  # Swift unit/integration tests
│   ├── scripts/                # App-specific build scripts
│   └── Package.swift           # SwiftPM manifest
├── patcher-app/                # FineWine Patcher app (Swift)
│   ├── Sources/                # Swift source code
│   ├── Resources/              # Assets
│   └── Package.swift           # SwiftPM manifest
├── patches/                    # All Wine/FEX/DXMT/MoltenVK/KosmicKrisp patches
│   ├── x64/                    # x86_64 (Rosetta) patches
│   │   ├── stage1-macos/       # Rosetta signal fixes
│   │   └── stage2-dwproton/    # Anti-cheat patches (em-backports, ace-core, misc)
│   ├── ARM/                    # ARM64 (CrossOver ARM) patches
│   ├── runtime/                # FineWine runtime patches (Wine 12)
│   ├── fex/                    # FEX emulator patches
│   ├── dxmt/                   # DXMT patches
│   ├── moltenvk/               # MoltenVK patches
│   ├── kosmickrisp/            # KosmicKrisp (Mesa) patches
│   ├── vkd3d-proton/           # vkd3d-proton patches
│   ├── mtld3d/                 # mtld3d patches
│   ├── dxvk/                   # DXVK patches
│   └── gldirect/               # GLDirect patches
├── runtime-extras/             # Additional runtime components
│   ├── steam-bridge/           # Steam compatibility layer
│   ├── notification-helper/    # macOS notifications for Wine
│   ├── dialog-answerer/        # Auto-answers game dialogs
│   ├── steam-helper/           # steam.exe stand-in for HoYoverse games
│   └── hang-snapshot/          # Hang diagnosis tool
├── scripts/                    # Main build/deploy/test scripts
│   ├── lib/                    # Shared script libraries
│   ├── build-wine.sh           # Build patched Wine (x64)
│   ├── build-wine-arm.sh       # Build patched Wine (ARM64)
│   ├── build-finewine-runtime.sh  # Build FineWine runtime
│   ├── build-fex.sh            # Build FEX emulator
│   ├── build-dxmt.sh           # Build DXMT
│   ├── build-moltenvk.sh       # Build MoltenVK
│   ├── build-kosmickrisp.sh    # Build KosmicKrisp
│   ├── build-vkd3d-proton.sh   # Build vkd3d-proton
│   ├── build-mtld3d.sh         # Build mtld3d
│   ├── build-dxvk.sh           # Build DXVK
│   ├── build-gldirect.sh       # Build GLDirect
│   ├── build-steam-bridge.sh   # Build Steam bridge
│   ├── swap-into-crossover.sh  # Deploy into CrossOver copy
│   ├── create-bottle.sh        # Create game bottle
│   ├── launch-endfield.sh      # Launch game (unsupported direct)
│   ├── capture-hang.sh         # Capture hang snapshot
│   ├── notproton-register.sh   # Register with NotProton/Steam
│   ├── collect-licenses.py     # Collect license texts
│   └── validate-issue-version.py # GitHub issue validation
├── tests/                      # Runtime test programs
│   └── runtime/                # C test programs for Wine runtime
├── finewine-sources.lock       # Pinned source versions (like Cargo.lock)
├── CONTRIBUTING.md             # Contribution guidelines
├── LICENSE                     # GPL-3.0-or-later
└── README.md                   # Project overview
```text

### Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                        FineWine App                              │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐  │
│  │ Prefix Mgmt │  │ Settings UI  │  │ Runtime Manager        │  │
│  └──────┬──────┘  └──────┬───────┘  └───────────┬────────────┘  │
└─────────┼────────────────┼──────────────────────┼───────────────┘
          │                │                      │
          ▼                ▼                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      FineWine Runtime                            │
│  ┌──────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────────┐  │
│  │ Wine 12  │ │ FEX    │ │ DXMT   │ │ MoltenVK│ │ KosmicKrisp│  │
│  │ (ARM64)  │ │ (x64)  │ │ (D3D11)│ │ (Vulkan)│ │ (Vulkan)   │  │
│  └────┬─────┘ └────┬───┘ └────┬───┘ └────┬───┘ └─────┬──────┘  │
└───────┼─────────────┼─────────┼─────────┼─────────┼───────────┘
        │             │         │         │         │
        ▼             ▼         ▼         ▼         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      macOS System                                │
│  Metal • MetalFX • Game Mode • AppKit • Virtualization          │
└─────────────────────────────────────────────────────────────────┘
```sql

### FineWine Patcher Architecture

```sql
┌─────────────────────────────────────────────────────────────────┐
│                      FineWine Patcher                            │
│  1. Select CrossOver.app  →  2. Build Patched Wine  →  3. Swap  │
│  4. Create Bottle  →  5. Install Game  →  6. Play               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Patched CrossOver Copy                        │
│  /Applications/CrossOver_Endfield_Patch.app                      │
│  • Bundle ID: com.codeweavers.CrossOvEF                          │
│  • Patched modules: ntdll.so, kernel32.dll, ntoskrnl.exe, ...   │
│  • GPTK4/D3DMetal 4 (optional)                                   │
│  • MoltenVK 1.4.2 (patched)                                      │
└─────────────────────────────────────────────────────────────────┘
```text

---

## Coding Standards & Guidelines

### General Principles

1. **Correctness over cleverness** — Wine compatibility is fragile; prefer explicit, readable code
2. **Minimal patches** — Each patch should do one thing; document *why* not just *what*
3. **Upstream first** — Fix in upstream Wine/FEX/DXMT when possible; carry local patches only when necessary
4. **No AI-generated code** — FEX, DXMT, MoltenVK, and upstream Wine reject AI contributions
5. **License compliance** — All bundled code must have compatible licenses (LGPL-2.1, MIT, BSD, Zlib)

### Language-Specific Standards

#### C/C++ (Wine, FEX, DXMT, MoltenVK, vkd3d-proton)

```c
// Formatting: clang-format with project config
// Naming: Wine conventions (Hungarian notation for Win32 APIs)
// Error handling: Check every allocation, use ERR/WARN/TRACE macros

// Example patch style:
/* FineWine: Skip 0F 1F NOPs that Rosetta faults on */
static BOOL handle_cet_nop(THREAD *thread, EXCEPTION_RECORD *rec, CONTEXT *ctx)
{
    if (rec->ExceptionCode == STATUS_ILLEGAL_INSTRUCTION) {
        BYTE *ip = (BYTE *)ctx->Rip;
        if (ip[0] == 0x0F && ip[1] == 0x1F) {  // Multi-byte NOP
            ctx->Rip += decode_nop_length(ip);
            return TRUE;
        }
    }
    return FALSE;
}
```css

#### Swift (finewine-app, patcher-app)

```swift
// Swift 5.9+, SwiftUI, Swift Concurrency
// Formatting: swift-format (Google style)
// Architecture: MVVM with @Observable (iOS 17+/macOS 14+)

// Example:
@Observable
final class PrefixService {
    private let runtimeStore: RuntimeStore
    private let bottleStore: BottleStore
    
    func createPrefix(name: String, settings: PrefixSettings) async throws -> Prefix {
        // Validate, create, apply settings
    }
}
```python

#### Python (Build scripts, tools)

```python

# Python 3.11+, type hints required

# Formatting: black (line-length 100), isort

# Use subprocess.run with check=True, capture_output=True

def run_command(cmd: list[str], cwd: Path | None = None) -> subprocess.CompletedProcess:
    """Run command with proper error handling."""
    return subprocess.run(cmd, cwd=cwd, check=True, text=True, capture_output=True)
```python

#### Rust (mtld3d, KosmicKrisp build scripts)

```rust
// Rust 2021 edition, clippy pedantic
// Cargo.lock committed for reproducible builds

// Example from build-kosmickrisp.sh:
fn build_mesa() -> Result<()> {
    let mut cmd = Command::new("meson");
    cmd.args(["setup", "build", "--buildtype=release", "-Dvulkan-drivers=kosmickrisp"]);
    cmd.status()?;
    Ok(())
}
```javascript

### Patch Writing Guidelines

1. **One logical change per patch file**
2. **Patch header format**:
   ```patch
   Subject: [FINEWINE] Short description (max 72 chars)
   
   Long description explaining the problem, why it occurs on macOS,
   and how this patch fixes it. Reference issues, bug numbers.
   
   Signed-off-by: Name <email>
   ---
    dlls/ntdll/unix/signal_x86_64.c | 45 ++++++++++++++++++++++++++++
    1 file changed, 45 insertions(+)
```sql
3. **Test before submitting** — Run `scripts/test-finewine-runtime.sh`
4. **No whitespace errors** — `git apply --check patch.patch`

### Documentation Standards

- **Markdown** with proper heading hierarchy (`#`, `##`, `###`)
- **Code blocks** with language annotations
- **Tables** for structured data
- **Admonitions** for warnings/notes (`> [!NOTE]`, `> [!WARNING]`)
- **Cross-references** using relative links

---

## Build System

### Main Build Scripts

| Script | Purpose | Key Options |
|--------|---------|-------------|
| `scripts/build-wine.sh` | Build patched Wine (x86_64) | `deps`, `fetch`, `apply`, `configure`, `build`, `all` |
| `scripts/build-wine-arm.sh` | Build patched Wine (ARM64) | Same as above |
| `scripts
