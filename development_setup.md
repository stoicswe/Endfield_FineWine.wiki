# Endfield_FineWine Development Documentation

## Overview

**Endfield_FineWine** is a compatibility layer project that enables running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation provides comprehensive guidance for developers contributing to or working with this project.

> **Status (2026-09-23):** ✅ Verified working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## 1. Development Environment Setup

### Hardware Requirements

- **Apple Silicon Mac** (M-series chip required; Intel not supported)
- **macOS 15 (Sequoia)** or newer recommended; tested on macOS 27.0 / 26.5
- **Rosetta 2** required: `softwareupdate --install-rosetta --agree-to-license`

### Software Dependencies

| Component | Requirement |
|-----------|-------------|
| **CrossOver** | Version 26.3 specifically (licensed from CodeWeavers) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Build tools** | `bison` (≥3.0), `mingw-w64`, `meson`, `pkg-config`, `flex`, `git`, `make` |
| **Disk space** | ~5 GB for build tree; build takes ~10 min on 10-core M4 |

### Required Homebrew Packages

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
brew install freetype gnutls molten-vk sdl2
```bash

> ⚠️ **Critical:** `bison` must be ≥3.0 and ahead of macOS system bison (2.3) on PATH, or configure dies with "Your bison version is too old."

### Environment Verification

```bash

# Verify CrossOver version and Wine architecture

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Verify macOS and hardware

sw_vers ; uname -m ; sysctl -n machdep.cpu.brand_string

# Verify Rosetta 2 is installed

softwareupdate --list-rosetta --verbose
```text

### Directory Structure

```text
Endfield_FineWine/
├── docs/                  # Technical documentation
├── patches/              # Wine patches (LGPL/dw-proton)
├── scripts/              # Build/swap/bottle/launch scripts
├── patcher-app/          # SwiftUI GUI (FineWine Patcher.app)
├── project-information/  # Research phase documents
├── .github/              # CI/CD workflows
└── README.md            # User-facing quick start
```text

---

## 2. Coding Standards and Guidelines

### General Conventions

- **Confidence tags** inline as `[confidence: high/medium/low]` on claims where they matter
- **⚠️ VERIFIER CAUTION** marks adversarial fact-check downgrades/corrections/refutations
- **macOS-specific unknowns** explicitly called out (primary evidence from Linux/Proton)
- Markdown format with clear hierarchy (ATX style `# ## ###`)

### Shell Script Guidelines (`scripts/`)

- Use `#!/usr/bin/env bash` shebang
- Quote variables consistently: `"$VAR"` not `$VAR`
- Error handling: `set -euo pipefail` at top of scripts
- Comments: Explain *why*, not just *what*
- Exit codes: Return non-zero on failures; use `exit 1` with descriptive messages
- Idempotency: Scripts should be re-runnable without adverse effects

**Example pattern from `scripts/build-wine.sh`:**
```bash

# !/usr/bin/env bash

set -euo pipefail

# Verify prerequisites

if ! command -v bison &>/dev/null; then
    echo "Error: bison is required but not installed" >&2
    exit 1
fi

# ... build logic ...

```python

### Python Script Guidelines (`.github/scripts/`)

- Type hints where practical
- Docstrings for functions > 3 lines
- Error handling with specific exceptions
- Use f-strings for string formatting
- Follow PEP 8 where applicable

**Example from `.github/scripts/generate-wiki.py`:**
```python
def generate_wiki(patches: list[dict]) -> str:
    """Generate wiki markdown from patch metadata.
    
    Args:
        patches: List of patch dicts with name, origin, purpose keys
        
    Returns:
        Markdown string ready for wiki publication
    """
    lines = ["# Patches"]
    for patch in patches:
        lines.append(f"## {patch['name']}")
        lines.append(f"*Origin:* {patch['origin']}")
        lines.append(f"*Purpose:* {patch['purpose']}")
    return "\n".join(lines)
```text

### Documentation Guidelines (`docs/`)

- Use consistent heading hierarchy
- Include `[confidence: high/medium/low]` on claims
- Use `⚠️` for warnings and caveats
- Code blocks with appropriate language syntax highlighting
- Link to primary sources when referencing external information

**Example from `docs/02-dwproton-ace-patches.md`:**
```markdown

## Patch A — the int3-stub hack (verbatim, current `11.0-7`) ⭐

In `dlls/kernel32/module.c`:
```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) { ... }
static void __attribute__((naked)) int3_stub( void ) {
    asm("int3\t\tint3\t\tint3\t\tint3");
}

# endif

```text
```text
---

## 3. Project Structure and Architecture

### High-Level Architecture

Endfield_FineWine operates in three distinct phases:

1. **Build Phase** - Compile a minimal 64-bit-only Wine from CrossOver 26.3 source
2. **Swap Phase** - Deploy patched modules into a CrossOver.app copy
3. **Runtime Phase** - Create a bottle, install the game, and launch

### Module Swap Architecture

Instead of replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

### Key Technical Components

#### Rosetta 2 Bug Fixes (`dlls/ntdll/unix/signal_x86_64.c`)

Two novel fixes discovered during development:

1. **NOP Skip:** VMProtect emits multi-byte `0F 1F` NOPs; Rosetta raises illegal-instruction faults. Fix: decode instruction length and advance `RIP` past it.

2. **Privileged Instruction Classification:** ACE's `mov rbx, cr3` generates `#GP` on Linux but `invalid opcode` under Rosetta. Fix: call Wine's `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`.

#### Anti-Cheat Port (dw-proton)

Ported from Linux Dawn Winery project:
- 17 `ntoskrnl.exe` kernel backports
- `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
- `NtDelayExecution` via QPC timing loops

#### Graphics Translation Pipeline

- **D3DMetal** (recommended): DirectX 11 → Metal, supports DLSS via MetalFX
- **DXMT**: Full native D3D11→Metal implementation (4.7 MB)
- **DXVK**: D3D11→Vulkan→MoltenVK (extra hop, no DLSS)
- Endfield defaults to Vulkan; `-force-d3d11` required for stable rendering

### Code Ownership

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT
- **Patches (`patches/`):** LGPL-2.1-or-later (Wine's license)
- **Patcher-app payload:** Bundles patched Wine modules (LGPL) and MoltenVK (Apache-2.0)

---

## 4. CI/CD Pipeline

### GitHub Actions Workflows

The project has three active workflows:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | Pushes to `main` | Build patched Wine from source |
| `nightly.yml` | Daily at 00:00 UTC | Nightly builds and artifact publishing |
| `update-wiki.yml` | Pushes to `main` | Generate wiki documentation |

### Workflow: `build.yml`

```yaml
name: Build Patched Wine

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build-wine:
    runs-on: macos-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          repository: stoicswe/Endfield_FineWine
          ref: main

      - name: Set up Homebrew
        uses: Homebrew/actions/setup-homebrew@main
        with:
          token: ${{ secrets.HOMEBREW_GITHUB_TOKEN }}

      - name: Install dependencies
        run: |
          brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
          brew install freetype gnutls molten-vk sdl2

      - name: Build Wine
        run: |
          cd Endfield_FineWine
          ./scripts/build-wine.sh all

      - name: Deploy to CrossOver
        run: |
          ./scripts/swap-into-crossover.sh

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: crossover-patched
          path: /Applications/CrossOver_Endfield_Patch.app
```text

### Nightly Workflow

- Triggers daily build
- Publishes updated patcher app
- Generates release notes
- Updates wiki documentation

### Manual Build Process (CI-independent)

```bash

# Full build from scratch

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Step 1: Build patched Wine

./scripts/build-wine.sh all

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 3: Create bottle

./scripts/create-bottle.sh

# Step 4: Launch game

open /Applications/CrossOver_Endfield_Patch.app
```html

> ⚠️ **Note:** CI workflows build on `macos-latest` runners with Apple Silicon. Local builds require Apple Silicon Mac with macOS 27.0+.

---

## 5. Contribution Guidelines

### How to Contribute

1. **Fork the repository** and create a branch from `main`
2. **Follow the coding standards** in Section 2
3. **Run the build pipeline** to verify changes don't break existing functionality
4. **Submit a Pull Request** with clear description of changes

### Branch Naming Conventions

- `feature/<descriptive-name>` for new features
- `bugfix/<issue-description>` for bug fixes
- `docs/update-<topic>` for documentation updates
- `refactor/<description>` for code restructures

### Commit Message Format

```html
<type>(<scope>): <description>

[optional body]

[optional footer(s)]

Types: feat, fix, docs, style, refactor, test, chore
```css

**Example:**
```css
feat(swap): add --mod-chain flag for EFMI chain support

- Add MOD_CHAIN environment variable support to swap-into-crossover.sh
- Implement mod chain detection and d3dx.ini editing
- Add copy/revert modes for backend switching
```text

### Pull Request Process

1. **Fill PR template** with:
  - Description of changes
  - Testing performed (or note if testing not applicable)
  - Screenshots if UI changes
  - Checklist items completed

2. **Required reviews:** At least one maintainer must approve

3. **CI must pass** all checks before merge

4. **Squash and merge** only after all checks pass

### Code of Conduct

- Be respectful and inclusive
- Assume good faith in discussions
- Focus on the project, not personal attacks
- Follow the project's technical decisions

### Deprecation Policy

- Deprecated features receive 3-month notice
- Documentation updated to reflect deprecation
- Removal after 6 months with migration guide

---

## 6. Debugging and Troubleshooting Tips

### Common Failure Modes

#### "
