# Endfield_FineWine Development Documentation

## Project Overview

**Endfield_FineWine** is a compatibility layer that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The project provides patches, scripts, and documentation to build and deploy compatibility fixes that allow the game's VMProtect/TenProtect anti-tamper, ACE anti-cheat, and rendering pipeline to function properly on macOS.

- **Status**: ✅ Working - verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3/macOS 26.5, and M4 with 16 GB
- **Goal**: Provide near-native macOS gaming experience without bypassing anti-cheat
- **License**: GNU GPL-3.0-or-later (project tooling/scripts/docs), LGPL-2.1-or-later (Wine patches)
- **Website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

> ⚠️ **Important**: Own the game; this is compatibility work (same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention. Running in unsupported configuration may violate Terms of Service.

---

## 1. Development Environment Setup

### System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk / time** | ~5 GB for build tree; build ~10 min on 10-core M4 |

### Dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libs

brew install freetype gnutls molten-vk sdl2

# Additional (CrossOver < 22)

brew install faudio little-cms2 libpng mpg123

# DXVK (v21+)

brew install meson glslang
```bash

### Environment Verification

```bash

# CrossOver version + Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

### Build Environment Configuration

```bash

# Path setup (from GabLeRoux build_local.sh)

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```python

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags**: `[confidence: high/medium/low]` inline on claims where important
- **VERIFIER CAUTION**: Marks where adversarial fact-check downgraded/corrected original findings
- **macOS-specific unknowns**: Called out explicitly since primary evidence is Linux/Proton
- **Numbering**: Docs `00`-`09` written during research; `10`-`14` track implementation results

### Markdown Formatting Standards

```markdown

## Section Titles

Use `##` for top-level sections, `###` for subsections.

### Confidence Notes

```markdown
⚠️ **VERIFIER CAUTION** marks a place where the adversarial fact-check downgraded,
corrected, or refuted the original research finding.
```bash

### Code Blocks

```bash

# Example command

./scripts/build-wine.sh all
```bash

### Tables

```markdown
| Setting | Value |
|---|---|
| Backend | d3dmetal |
```python

### Callout Boxes

```markdown
> [!IMPORTANT]
> This is critical information users must see.
```python

```markdown
> [!TIP]
> This is helpful advice.
```python

```markdown
> [!WARNING]
> This indicates potential risk.
```python

### Code Examples with Language Specification

```python

# Python example

def example():
    pass
```python

```c
// C example
int main() {
    return 0;
}
```html

### Link Conventions

- Primary sources: `<https://...>`
- GitHub mirrors: `github.com/username/repo`
- Blocked sites (Anubis wall): Note with `⚠️`
- Kagi search snippets: Mentioned as workaround for blocked content

### Inline Code

Use `code` for inline references, e.g., `WINEDEBUG`, `cxbottle.conf`.

### Confidence Annotations

All substantive claims should carry `[confidence: high/medium/low]` tag, especially:
- Cross-platform behavior claims
- Historical assertions
- "First report" statements
- Technical hypotheses

---

## 3. Project Structure and Architecture

### Repository Layout

```sql
Endfield_FineWine/
├── docs/                          # Comprehensive documentation
│   ├── installation.md            # Build, deploy, run instructions
│   ├── graphics-performance.md    # Backend selection, GPTK4, performance
│   ├── troubleshooting.md         # Common failures and fixes
│   ├── 14-performance-on-16gb-macs.md  # Memory-constrained Macs
│   ├── 13-working-solution.md     # The working solution ✅
│   ├── 10-milestone-1-results.md  # Failure signature captured
│   ├── 11-linux-vs-macos-comparison.md  # Linux vs macOS analysis
│   ├── 12-stage1-protector-fault.md   # Stage 1 fault investigation
│   ├── 14-ace-core-regression.md  # ACE-CORE regression (Oct 2026)
│   ├── 08-risks-unknowns-open-questions.md  # Risk register
│   ├── 09-implementation-roadmap.md  # Milestone plan
│   ├── references.md              # Consolidated source list
│   └── ... (many more technical docs)
├── patches/                       # Wine patches (LGPL)
│   ├── x64/stage1-macos/          # Rosetta 2 bug fixes
│   ├── x64/stage2-dwproton/       # dw-proton ACE patches
│   └── README.md                  # Patch licensing
├── scripts/                       # Build/swap/bottle/launch scripts
│   ├── build-wine.sh              # Build patched Wine from source
│   ├── swap-into-crossover.sh   # Deploy patched modules
│   ├── create-bottle.sh           # Create game bottle
│   ├── launch-endfield.sh         # Launch the game
│   └── README.md                  # Script documentation
├── patcher-app/                   # FineWine Patcher.app (SwiftPM)
│   ├── Sources/                   # Swift source code
│   ├── Tests/                     # Swift tests
│   └── README.md                  # Patcher app docs
├── mod-injection/                 # Mod injection research
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── README.md
├── .github/                       # CI/CD workflows
│   ├── workflows/                 # GitHub Actions
│   └── scripts/                   # Automation scripts
└── README.md                      # Project overview & quick start
```text

### Key Architecture Components

#### 1. **Two Novel Rosetta 2 Bug Fixes** (in `dlls/ntdll/unix/signal_x86_64.c`)

- **Fix 1**: Decode and skip multi-byte `0F 1F` NOP instructions that Rosetta erroneously faults on
- **Fix 2**: Classify `mov rbx, cr3` as privileged instruction, delivering `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

#### 2. **dw-proton Anti-Cheat Port** (17 ntoskrnl.exe kernel backports)

- `ntoskrnl.exe` implementations: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsReferencePrimaryToken`, etc.
- `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)
- `NtDelayExecution` via QPC timing loops

#### 3. **Surgical Module Swap Architecture**

Only 3 core modules swapped into CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

#### 4. **Graphics Translation Pipeline**

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11`): D3D11 → Metal, best performance
- **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`): DirectX → Metal, GPTK4 upgrades
- **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`): D3D11 → Vulkan → MoltenVK

#### 5. **LC_RPATH Fix**

`ntdll.so` needs `@loader_path/../../../lib64` rpath for `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal initialization. Script adds this via `install_name_tool`.

### Mermaid Diagram: Architecture Flow

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3
