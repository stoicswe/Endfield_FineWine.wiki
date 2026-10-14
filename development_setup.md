# Endfield_FineWine — Development Documentation

## 1. Introduction

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom‑patched CrossOver Wine. It combines three core areas:

1. **Rosetta 2 bug fixes** (two novel signal‑handling fixes in `ntdll.so`).
2. **ACE anti‑cheat ports** from the Linux `dw-proton` project (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC‑based `NtDelayExecution`).
3. **Graphics translation** (D3DMetal, DXMT, DXVK, MoltenVK) and optional Apple GPTK4 integration.

The repository contains **scripts**, **patches**, and **documentation** to build, deploy, and maintain a patched CrossOver environment. It does **not** include CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself — you must supply your own licensed copies.

> **Note:** This project is **not** a game mod or cheat‑engine. It is a compatibility layer (the same category as Valve’s Proton on Linux) and does **not** bypass anti‑cheat; it merely adjusts the CrossOver environment to allow Endfield’s anti‑cheat services to run uninterrupted.

---

## 2. Development Environment Setup

### 2.1 Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) | Apple Silicon (M‑series) only; Intel is not supported. |
| **Rosetta 2** | Installed (`softwareupdate --install-rosetta --agree-to-license`) | Required for x86_64 Wine builds. |
| **CrossOver** | 26.3 (licensed) | Must match the Wine ABI used in the build. |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | `/opt/homebrew` on Apple Silicon. |
| **Git** | ≥2.3 | For cloning and patch management. |
| **Disk Space** | ~5 GB for the build tree | Builds take ~10–60 min depending on cores. |

### 2.2 Installing Dependencies

```bash

# 1. Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Install required Homebrew packages

brew install bison git make pkg-config mingw-w64 meson

# 3. Ensure bison is ahead of system version (macOS ships with 2.3)

export PATH="/opt/homebrew/opt/bison/bin:$PATH"

# 4. Install Xcode CLT (if missing)

xcode-select --install
```bash

### 2.3 Rosetta 2 Verification

```bash

# Check if Rosetta is installed

sysctl -n sysctl.hw.optional.rosetta

# Should output 1 if installed

```text

### 2.4 CrossOver Installation

Download a licensed CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover). Place it in `/Applications/CrossOver.app`.

---

## 3. Coding Standards and Guidelines

### 3.1 Shell Scripts (`scripts/`)

- **Shebang**: `#!/usr/bin/env bash` (or `#!/usr/bin/env arch -x86_64 bash` when Rosetta‑bound).
- **Error handling**: `set -euo pipefail` at the top of critical scripts.
- **Logging**: Use `echo "..." >&2` for user‑visible messages; redirect debug output to `DEBUG=1` or `DEBUG=light`.
- **Idempotency**: Scripts should be safe to re‑run (e.g., `swap-into-crossover.sh` backs up existing files).
- **Variable naming**: Upper‑case for environment variables (`MOD_CHAIN`, `GPTK_DIR`).

### 3.2 Swift (`patcher-app/`)

- **Swift 5** with **Swift Package Manager**.
- **SwiftLint** and **SwiftFormat** are optional but recommended.
- **Code‑signing**: Use ad‑hoc signing (`codesign --force --sign -`) for distribution.
- **UI conventions**: Follow macOS Human Interface Guidelines; use `NSAlert` for errors.

### 3.3 Patch Files (`patches/`)

- **Git‑apply format** (`git apply --check` must succeed).
- **Clear intent**: Each patch includes a comment describing the purpose (e.g., `/* Rosetta fix: skip multi‑byte 0F 1F NOPs */`).
- **Minimal changes**: Only the lines necessary to achieve the fix.

### 3.4 Documentation (`docs/`)

- **Markdown** with proper heading hierarchy (`#`, `##`, `###`).
- **Confidence tags**: `[confidence: high/medium/low]` for claims.
- **Cross‑references**: Use `[docs/xx.md](docs/xx.md)` for internal links.
- **Code blocks**: Use fenced code blocks with language identifiers.

---

## 4. Project Structure and Architecture

```text
Endfield_FineWine/
├── scripts/               # Build, deployment, and utility scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   └── ... (other helpers)
├── patches/               # Wine patches (LGPL)
│   ├── stage1-macos/      # Rosetta fixes
│   └── stage2-dwproton/   # dw-proton ACE ports
├── docs/                  # Markdown documentation
│   ├── README.md
│   ├── installation.md
│   ├── technical.md
│   └── ... (many sub‑topics)
├── patcher-app/           # FineWine Patcher.app (SwiftUI GUI)
│   ├── Sources/
│   └── README.md
├── .github/
│   └── workflows/         # CI/CD pipelines
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
└── LICENSE, CONTRIBUTING.md, etc.
```python

### 4.1 Technical Architecture (High‑Level)

```bash
Endfield.exe (Unity IL2CPP, DirectX 11 via -force-d3d11)
       │
       ├─ VMProtect/TenProtect (tpshell) → Rosetta fix #1 (0F 1F NOP skip)
       ├─ ACE anti‑cheat → Rosetta fix #2 (mov cr3 privileged instr)
       │                     → dw-proton patches (ntoskrnl.exe, kernel32.dll int3 spoof, NtDelayExecution QPC)
       └─ Graphics → CrossOver backend (D3DMetal/DXMT/DXVK) → Metal
```javascript

- **Rosetta Fixes** – `dlls/ntdll/unix/signal_x86_64.c` handles two bugs:
  - Multi‑byte `0F 1F` NOPs that Rosetta faults on.
  - Privileged `mov rbx, cr3` opcode mis‑classified as illegal‑instruction.
- **ACE Patches** – Ported from `dw-proton` (Linux):
  - `ntoskrnl.exe` backports (17 functions).
  - `kernel32.dll` int3 stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`.
  - `ntdll.so` QPC‑based `NtDelayExecution`.
- **Module Swap** – Only three Wine modules are swapped into CrossOver:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `x86_64-windows/ntoskrnl.exe` (em‑backports)
- **Graphics** – CrossOver’s backend selection (`CX_GRAPHICS_BACKEND`) determines the translation path:
  - **D3DMetal** – DirectX → Metal (native shim, optional GPTK4 upgrade).
  - **DXMT** – DirectX 11 → Metal (full native implementation, recommended for mods).
  - **DXVK** – DirectX → Vulkan → MoltenVK (experimental, slower).
- **GPTK4** – Optional Apple Game Porting Toolkit 4 (D3DMetal 4, MetalFX DLSS). Must be mounted from Apple’s DMG; never bundled.

### 4.2 Build Process Overview

1. **Dependencies** – `scripts/build-wine.sh deps` installs Homebrew packages.
2. **Fetch** – Downloads CrossOver 26.3 Wine source (`scripts/build-wine.sh fetch`).
3. **Apply Patches** – `scripts/build-wine.sh apply` runs `git apply` on all patches.
4. **Configure** – `scripts/build-wine.sh configure` runs `./configure --enable-win64 --with-vulkan …` under `arch -x86_64`.
5. **Build** – `scripts/build-wine.sh build` runs `make -j$(sysctl -n hw.ncpu)`.
6. **Swap** – `scripts/swap-into-crossover.sh` copies the patched modules into a copy of `CrossOver.app`, re‑signs, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.
7. **Bottle** – `scripts/create-bottle.sh` creates a Windows‑11 64‑bit bottle with D3DMetal/DXMT/DLSS/MSync settings.
8. **Install Game** – Use CrossOver’s GUI or `wine --bottle "Arknights Endfield" --wait-children <GRYPHLINK.exe>` to install the Gryphline launcher.
9. **Run** – Launch via the patched app, select the bottle, and use the launcher’s **Launch with DirectX 11** option (or `-force-d3d11`).

---

## 5. Testing Procedures

> **Note:** This repository **does not** contain automated unit or integration tests. Testing is performed manually via the steps in the *Quick Start* and *Troubleshooting* sections.

### 5.1 Manual Test Checklist

| Step | Command / Action | Expected Result |
|------|------------------|-----------------|
| **Build** | `./scripts/build-wine.sh all` | Successful compilation of `wine64` and `wine32on64`. |
| **Swap** | `./scripts/swap-into-crossover.sh` | `/Applications/CrossOver_Endfield_Patch.app` exists and verifies with `codesign`. |
| **Bottle** | `./scripts/create-bottle.sh` | Bottle named `Arknights Endfield` with graphics/DLSS/MSync settings. |
| **Install Launcher** | CrossOver GUI → *Install Application into Bottle* | Gryphlink launcher appears in the bottle. |
| **Launch Game** | `CrossOver_Endfield_Patch.app` → bottle → **Launch with DirectX 11** | Login screen renders; ACE loads without “driver error 13”. |
| **Graphics** | Verify DX11 path (`-force-d3d11`) | No white screen; game renders at ~120 FPS on M4 Pro (DXMT). |
| **Mod Chain** | Apply EFMI chain (see `mod-injection/08-patcher-integration-plan.md`) | `Proxy loading active, Forcing load_library_redirect=0` appears in `EFMI/d3d11_log.txt`. |

### 5.2 Debug Logging

- **Light logging** – `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only).
- **Full logging** – `DEBUG=1 ./scripts/launch-endfield.sh` (full CrossOver log, heavy).
- **Module loads** – `WINEDEBUG=+loaddll` (use `--debugmsg` because CrossOver overwrites `WINEDEBUG`).

---

## 6. CI/CD Pipeline

The repository uses **GitHub Actions** to automate builds, nightly updates, and wiki generation.

### 6.1 `build.yml`

- **Trigger:** `push` to `main` and `pull_request`.
- **Jobs:**
  - `build-wine` – Runs `./scripts/build-wine.sh all` on macOS runners.
  - `swap-and-test` – Executes `swap-into-crossover.sh` and runs a quick launch test (if a bottle already exists).
- **Artifacts:** `build/wine-build64/`, `CrossOver_Endfield_Patch.app`.

### 6.2 `nightly.yml`

- **Trigger:** `schedule: - cron: "0 2 * * *"`.
- **Purpose:** Pull the latest CrossOver source, rebuild Wine, and update the patched app with the newest graphics payload (GPTK4 if available).

### 6.3 `update-wiki.yml`

- **Trigger:** `push` to `docs/` or `README.md`.
- **Action:** Runs `scripts/generate-wiki.py` to sync markdown pages into the GitHub wiki.

---

## 7. Contribution Guidelines

### 7.1 How to Contribute

1. **Fork** the repository.
2. **Create** a feature branch (`git checkout -b feature/xxx`).
3. **Make** changes:
  - **Patches** – Add new patches under `patches/` (follow existing naming conventions).
  - **Scripts** – Update `scripts/` (keep changes minimal and idempotent).
  - **Documentation** – Edit `docs/` (use the existing style).
  - **Patcher App** – Modify Swift files under `patcher-app/` (run `swift test` before submitting).
4. **Test** locally using the steps in *Testing Procedures*.
5. **Commit** with a clear message (`git commit -m "short desc"`). Include Co-authored-by: openhands <openhands@all-hands.dev>.
6. **Push** and **open a Pull Request** against the `main` branch.

### 7.2 Branching Strategy

- **`main`** – Always contains the latest stable release.
- **`dev`** – Integration branch for features under development (optional, not currently used).
- **Feature branches** – Named `feature/<topic>` or `bugfix/<issue>`.

### 7.3 Pull Request Checklist

- [ ] All tests pass (manual verification).
- [ ] Scripts are idempotent and include error handling.
- [ ] Patches apply cleanly (`git apply --check`).
- [ ] Documentation is updated and formatted.
- [ ] Code‑signing is not broken (run `codesign --verify --deep --strict` on the patched app).
- [ ] No unnecessary files are added (e.g., `.DS_Store`, `*.log`).

---

## 8. Debugging and Troubleshooting

### 8.1 Common Issues and Solutions

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Broken signature seal after manual edits. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals) or run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **White / blank screen after a game update** | Endfield reset to Vulkan/DX12; DX12 fails under CrossOver. | Force DirectX 11: use launcher’s **Launch with DirectX 11** or `-force-d3d11`. |
| **ACE “driver error 13”** | Patched modules not loaded (wrong app or bottle). | Verify you launched `CrossOver_Endfield_Patch.app`, not stock `CrossOver`. Ensure
