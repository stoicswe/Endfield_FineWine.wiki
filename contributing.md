# Endfield_FineWine – Development Documentation

> **TL;DR** – This repo contains the patches, scripts, and documentation needed to run **Arknights: Endfield** on Apple‑Silicon macOS under a custom‑patched **CrossOver** Wine.  
> The core of the solution is a set of **two Rosetta 2 signal‑handling fixes**, a **dw‑proton anti‑cheat port**, and a **surgical module swap** into a copy of CrossOver.  

---  

## 1. Overview

| Item | Description |
|------|-------------|
| **Goal** | Make Endfield launch, run, and render on macOS Apple Silicon via a patched CrossOver Wine. |
| **Key blockers** | 1️⃣ VMProtect/TenProtect “tpshell” protector (`EndfieldBase.dll`) – exception‑dispatch loop.<br>2️⃣ ACE (Anti‑Cheat Expert) – kernel driver + user‑mode checks.<br>3️⃣ Graphics – DirectX 11 → D3DMetal (the only reliable path). |
| **Solution** | • Two Rosetta 2 fixes in `dlls/ntdll/unix/signal_x86_64.c` (NOP‑skip & privileged‑instruction handling).<br>• dw‑proton patches (int3‑spoof, ntoskrnl back‑ports, QPC timing).<br>• Swap only three core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver, re‑sign the bundle, and keep the original graphics payload (`apple_gpt`). |
| **Status** | ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3). 16 GB Macs are playable with reduced settings. |
| **License** | Scripts & docs – **MIT**. Patches – **LGPL‑2.1‑or‑later** (Wine). No redistribution of CrossOver, Wine, Apple GPTK, or the game. |

---  

## 2. Development Environment Setup

### 2.1 System Requirements

| Component | Minimum | Recommended |
|---------|---------|-------------|
| **Mac** | Apple Silicon (M1‑M4) | M4 Pro (12‑core) |
| **macOS** | 15 (Sequoia) or newer | 27.0 (tested) |
| **Rosetta 2** | Required (x86_64 → arm64) | Installed via `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | 26.3 (or 27‑preview) |
| **Xcode CLT** | `xcode-select --install` | latest |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | latest |
| **Disk space** | ~5 GB for source tree | ~10 GB (build artifacts) |
| **Time** | ~20 min (deps) + 10 min (build) on a 10‑core M4 | 1.5‑2.5 h on a 3‑vCPU CI runner |

### 2.2 Installing the Toolchain

```bash

# 1️⃣ Install Rosetta 2 (once)

softwareupdate --install-rosetta --agree-to-license

# 2️⃣ Install Xcode command‑line tools

xcode-select --install

# 3️⃣ Install Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4️⃣ Install required Homebrew packages

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
    freetype gnutls molten-vk sdl2

# 5️⃣ (Optional) Install additional dev tools

brew install git wget cmake ninja
```python

> **⚠️ Important:** Homebrew’s `bison` must be **≥ 3.0** and **must be first on `$PATH`**. Verify with `which bison`; it should point to `/opt/homebrew/bin/bison`, not `/usr/bin/bison`.

### 2.3 CrossOver & Rosetta

*CrossOver* is a commercial Wine distribution. Its bundled Wine is an **x86_64 build** that runs under **Rosetta 2** on Apple Silicon. The int3‑spoof patch (`#ifdef __x86_64__`) only compiles when the Wine binary is **x86_64**, which is exactly what we need.

```bash

# Verify the architecture of the bundled Wine

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Expected output: Mach-O x86_64

```bash

If the binary is arm64, you will need to use a CrossOver version that still ships an x86_64 Wine (e.g., 26.3).

### 2.4 Verifying the Build Environment

```bash

# 1️⃣ Check CrossOver version

/Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# 2️⃣ Check Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# 3️⃣ Confirm Rosetta is active (x86_64 binary under Rosetta)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Should say “Mach-O x86_64”

```python

---  

## 3. Coding Standards & Guidelines

| Area | Guideline |
|------|-----------|
| **Naming** | `snake_case` for Python scripts, `PascalCase` for Swift files, `SCREAMING_SNAKE_CASE` for constants. |
| **Formatting** | Use `black` (Python) and `swiftformat` (Swift) – both are pre‑installed in the CI environment. |
| **Commit messages** | Follow **Conventional Commits** (`type(scope): subject`). Example: `feat(swap): add int3‑spoof guard for Endfield`. |
| **PR checklist** | 1️⃣ All new files have a corresponding `README.md` entry.<br>2️⃣ No linting errors (`flake8` / `swiftformat`).<br>3️⃣ All external dependencies are listed in `requirements.txt` or `Homebrewfile`.<br>4️⃣ Tests (if any) pass locally. |
| **Documentation** | Every public script must have a usage header (`#!/usr/bin/env bash`) and a `--help` flag. All architectural decisions are recorded in the `docs/` folder. |
| **Security** | Do **not** hard‑code secrets. Use `codesign` with ad‑hoc signatures (`--sign -`) for development bundles. |

---  

## 4. Project Structure & Architecture

```yaml
Endfield_FineWine/
├─ .github/
│   └─ workflows/
│       ├─ build.yml                # CI: build patched Wine
│       ├─ nightly.yml              # CI: nightly build + test
│       └─ update-wiki.yml          # CI: generate wiki from docs
├─ docs/
│   ├─ 00-EXECUTIVE-SUMMARY.md
│   ├─ 01-ace-anticheat-and-endfield.md
│   ├─ 02-dwproton-ace-patches.md
│   ├─ 03-crossover-wine-architecture.md
│   ├─ 04-building-crossover-wine.md
│   ├─ 05-swapping-into-crossover.md
│   ├─ 06-graphics-and-gptk.md
│   ├─ 07-rosetta-and-windows-spoofing.md
│   ├─ 08-risks-unknowns-open-questions.md
│   ├─ 09-implementation-roadmap.md
│   ├─ 10-milestone-1-results.md
│   ├─ 11-linux-vs-macos-comparison.md
│   ├─ 12-stage1-protector-fault.md
│   ├─ 13-working-solution.md
│   ├─ 14-performance-on-16gb-macs.md
│   └─ troubleshooting.md
├─ patches/
│   ├─ stage1-macos/                # Rosetta 2 fixes
│   └─ stage2-dwproton/             # dw‑proton anti‑cheat patches
├─ scripts/
│   ├─ build-wine.sh                # deps → fetch → configure → build
│   ├─ swap-into-crossover.sh       # copy, replace modules, re‑sign
│   ├─ create-bottle.sh             # bottle creation with D3DMetal, DLSS, MSync
│   ├─ launch-endfield.sh           # launch with DirectX 11, debug logging
│   ├─ 01-capture-failure.sh        # capture logs for failure analysis
│   └─ README.md
├─ patcher-app/
│   ├─ README.md
│   └─ (SwiftPM SwiftUI app)
├─ .github/
│   └─ ISSUE_TEMPLATE/
│       └─ bug_report.md
└─ README.md
```javascript

### 4.1 Core Modules

| Module | Path (inside CrossOver) | Purpose |
|--------|------------------------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling (NOP‑skip, privileged‑instruction handling) + QPC timing. |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (defeats ACE tpshell). |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 back‑ported NT kernel functions required by ACE. |
| `apple_gpt` | `lib64/apple_gpt/` | D3DMetal / GPTK payload (bundled with CrossOver). |

All other Wine libraries (`dxvk`, `vkd3d`, fonts, TLS, etc.) stay untouched.

### 4.2 Build Flow

1. **Deps** – `./scripts/build-wine.sh deps` (installs missing Homebrew packages).  
2. **Fetch** – download CrossOver 26.3 source tarball, `git init`.  
3. **Apply** – `git apply` all patches from `patches/`.  
4. **Configure** – `./scripts/build-wine.sh configure` (64‑bit only, under `arch -x86_64`).  
5. **Build** – `./scripts/build-wine.sh build` (parallel `make -j$(sysctl -n hw.ncpu)`).  

The resulting binaries are placed under `build/wine-build64/usr/local/bin/`.

### 4.3 Swapping into CrossOver

`./scripts/swap-into-crossover.sh` automates:

```bash

# 1️⃣ Copy the original CrossOver.app

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Replace the three core modules

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
    cp "$BUILD/wine/$f" "$CXR/lib/wine/$f"
done

# 3️⃣ Add the required rpath so cxcompatdb can find libgnutls

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4️⃣ Re‑sign the bundle (ad‑hoc)

codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app

# 5️⃣ Remove quarantine attributes (SIP)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```text

The script also verifies the bundle with `codesign --verify --deep --strict`.

---  

## 4. Build & Release Process

### 4.1 Building the Patched Wine

```bash

# From the repository root

./scripts/build-wine.sh all

# This runs:

# ./scripts/build-wine.sh deps

# ./scripts/build-wine.sh fetch

# ./scripts/build-wine.sh apply

# ./scripts/build-wine.sh configure

# ./scripts/build-wine.sh build

```bash

**Typical build time:** 20 min on a 10‑core M4, 1.5 h on a 3‑vCPU CI runner.

### 4.2 Deploying the Patched Bundle

```bash

# Run the deployment script (recommended)

./scripts/swap-into-crossover.sh

# Manual alternative (see 05-swapping-into-crossover.md)

# – copy CrossOver, replace modules, re‑sign, de‑quarantine.

```bash

### 4.3 Creating the Bottle

```bash

# Create a Windows 11 64‑bit bottle named “Arknights Endfield”

./scripts/create-bottle.sh

# The script sets:

# CX_GRAPHICS_BACKEND=d3dmetal

# D3DM_ENABLE_METALFX=1

# WINEMSYNC=1

# (other optional toggles)

```bash

### 4.4 Launching the Game

```bash

# Preferred – use the Gryphline launcher and select “Launch with DirectX 11”

open /Applications/CrossOver_Endfield_Patch.app

# Or launch directly:

./scripts/launch-endfield.sh

# The script adds -force-d3d11 and handles wineserver cleanup.

```bash

### 4.5 Debug Logging

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Or use the capture helper:

./scripts/01-capture-failure.sh
```html

Logs are written to `~/endfield-debug/<timestamp>/` and can be inspected with `cat cxlog.txt`.

### 4.6 Release

*No official releases are published yet.*  
When a stable build is ready:

1. Tag the commit (`git tag v1.0.0`).  
2. Push to GitHub (`git push origin v1.0.0`).  
3. CI will automatically build the patched Wine, generate the wiki, and produce release assets (scripts, docs).  

---  

## 5. CI/CD Pipeline

GitHub Actions runs three workflows:

| Workflow | Trigger | Main steps |
|----------|---------|------------|
| **build.yml** | `push` to `main` or PR | 1️⃣ Checkout<br>2️⃣ Set up Rosetta 2 (via `arch -x86_64`)<br>3️⃣ Install Homebrew deps<br>4️⃣ Run `./scripts/build-wine.sh all`<br>5️⃣ Verify signatures (`codesign --verify`)<br>6️⃣ Upload artifact (`wine-patched.tar.gz`) |
| **nightly.yml** | `schedule` (daily at 02:00 UTC) | Same as `build.yml` but also runs performance benchmarks on a 16 GB M4 VM and posts results to the wiki. |
| **update-wiki.yml** | `push` to `main` | 1️⃣ Render all `docs/*.md` to HTML via `markdown-to-html`<br>2️⃣ Commit generated `wiki/` folder back to `gh-pages` branch. |

All workflows cache the Homebrew prefix and the Wine source tree to speed up subsequent runs.

---  

## 6. Testing Procedures

**❌ No automated unit tests** are shipped (`False`).  
Testing is **manual** and relies on:

- **Log capture** (`01-capture-failure.sh`, `DEBUG` env vars).  
- **Visual verification** – the game should reach the login screen and then the main menu.  
- **Performance checks** – frame‑time, memory pressure, and GPU utilization (see `14-performance-on-16gb-macs.md`).  

### 6.1 Manual Test Checklist

| Step | Expected outcome |
|------|------------------|
| 1️⃣ Build the patched Wine (`./scripts/build-wine.sh all`). | Build finishes without errors; `wine64` binary is present. |
| 2️⃣ Deploy into CrossOver (`./scripts/swap-into-crossover.sh`). | `CrossOver_Endfield_Patch.app` verifies (`codesign --verify` succeeds). |
| 3️⃣ Create the bottle (`./scripts/create-bottle.sh`). | Bottle folder appears under `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`. |
| 4️⃣ Launch via the Gryphline launcher → “Launch with DirectX 11”. | Game reaches the login screen, no crash. |
| 5️⃣ Play a short session (≈5 min). | Stable FPS, no white/black screens, memory usage ≤ 8 GB on a 16 GB Mac. |
| 6️⃣ Capture a failure log (`DEBUG=1 ./scripts/launch-endfield.sh`). | Log contains `c0000005` → `collided unwind` → `stack overflow` (if stage 1 still present). |

---  

## 7. Debugging & Troubleshooting

### 7.1 Common Failure Symptoms

| Symptom | Likely cause | Quick fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing ad‑hoc signature). | Re‑run `swap-into-crossover.sh` (it re‑signs) or manually `codesign --force --sign - … && xattr -drs com.apple.quarantine …`. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12. | In the launcher, select **“Launch with DirectX 11”** (or add `-force-d3d11` to the launch command). |
| **Vulkan window goes black after FPS/V‑Sync change** | MoltenVK swap‑chain recreation bug (pre‑1.4.2). | Ensure you are using **MoltenVK 1.4.2** (installed by `swap-into-crossover.sh` by default) or run with `-force-vulkan` and a patched MoltenVK. |
| **“unityplayer.dll missing or corrupt (error 1114)”** | Wrong graphics DLLs (e.g., overwritten with Apple GPTK copies). | Restore the original `d3d11/d3d12/dxgi.dll` from a clean CrossOver install, then re‑launch. |
| **High CPU usage, freeze after teleporting** | Memory‑pressure freeze (swap exhaustion). | Close background apps, free memory, or lower texture quality. |
| **“driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loaded. | Verify the module swap with `ls -l $CXR/lib/wine/…` and re‑run `swap-into-crossover.sh`. |

### 7.2 Capturing Logs

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Capture everything (including wineserver children)

./scripts/01-capture-failure.sh
```text

**Key log sections to inspect**

- `c0000005` – execute‑fault (protector loop).  
- `collided unwind` – indicates the SEH recursion.  
- `stack overflow` – confirms the crash path.  
- `set_graphics_backend using d3dmetal` – shows D3DMetal is active.  

---  

## 8. Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feat/short‑description`).  
2. **Follow the coding standards** (naming, linting, commit messages).  
3. **Add tests** only if you are adding new functionality; otherwise, document the behavior in `docs/`.  
4. **Open a Pull Request** with a clear description, link to any relevant issue, and include:  
  - A short summary of what changed.  
  - Screenshots or log excerpts if the change fixes a visual bug.  
  - Explanation of why the change is needed (link to the relevant doc/milestone).  
5. **Code Review** – at least one reviewer from the core team must approve. The reviewer must verify:  
  - No linting errors.  
  - The change does not break the existing build (run `./scripts/build-wine.sh all` locally).  
  - The change respects the licensing (patches remain LGPL‑2.1‑or‑later).  
6. **Merge** – only after CI passes and the reviewer signs off.  

### 8.1 Code Review Checklist

- [ ] All new scripts have executable permissions and a helpful `--help` output.  
- [ ] No hard‑coded paths; use `$CXR`, `$BUILD`, `$TMPDIR` variables.  
- [ ] `codesign` and `xattr` steps are present for the patched bundle.  
- [ ] The patch set (`patches/`) is updated and the diff is clean (no stray whitespace).  
- [ ] Documentation (`docs/`) is updated to reflect any new steps or flags.  

---  

## 9. Links to Development Tools

| Tool | Purpose | Link |
|------|---------|------|
| **GitHub** | Source control, PRs, Issues | <https://github.com/stoicswe/Endfield_FineWine> |
| **GitHub Actions** | CI/CD pipelines (`build.yml`, `nightly.yml`, `update-wiki.yml`) | <https://github.com/stoicswe/Endfield_FineWine/actions> |
| **Homebrew** | Package manager for macOS dependencies | <https://brew.sh> |
| **Xcode Command‑Line Tools** | Compiler, SDKs, `xcode-select` | <https://developer.apple.com/xcode/> |
| **Rosetta 2** | x86_64 → arm64 translation | <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment> |
| **CrossOver** | Commercial Wine distribution (licensed) | <https://www.codeweavers.com/crossover> |
| **dw‑proton** | Linux anti‑cheat patches (source of ntoskrnl back‑ports) | <https://dawn.wine/dawn-winery/dwproton> |
| **MoltenVK** | Vulkan‑to‑Metal translation layer (used for experimental Vulkan) | <https://github.com/KhronosGroup/MoltenVK> |
| **GPTK4** | Apple’s Game Porting Toolkit 4 (optional graphics upgrade) | <https://developer.apple.com/games/game-porting-toolkit/> |
| **CXPatcher / Procyon** | GUI tools for swapping graphics payloads (optional) | <https://github.com/italomandara/CXPatcher> / <https://github.com/italomandara/Procyon> |
| **Debugging helpers** | `scripts/01-capture-failure.sh`, `DEBUG` env vars, `CX_LOG` | See `scripts/README.md` |

---  

## 10. Summary

- The **development environment** is a macOS Apple Silicon machine with Rosetta 2, CrossOver 26.3, Homebrew, and the required toolchain.  
- **Coding standards** are enforced via `black`, `swiftformat`, and conventional commit messages.  
- The **project architecture** consists of a minimal patched Wine build, a surgical module swap into CrossOver, and a D3DMetal graphics pipeline.  
- **CI/CD** (GitHub Actions) builds the patched Wine, verifies signatures, and generates the wiki automatically.  
- **Testing** is manual; logs are captured with `01-capture-failure.sh` and `DEBUG` environment variables.  
- **Debugging** relies on log inspection, SIP/quarantine handling, and the `swap-into-crossover.sh` script for re‑signing.  
- **Contributions** are welcomed following the PR checklist and code‑review process.  

With these guidelines in place, new contributors can safely extend the project, add support for newer CrossOver versions, or experiment with alternative graphics back‑ends while keeping the core compatibility solution intact.  

---  

*Happy hacking, and enjoy a near‑native Arknights: Endfield experience on your Mac!*
