# Endfield_FineWine – Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and the ACE anti‑cheat) to run on **Apple Silicon macOS** under a **custom‑patched CrossOver Wine**.  

The repository contains:

- **Patches** to the Wine source that solve the anti‑cheat and VMProtect compatibility issues.  
- **Scripts** for building a minimal 64‑bit‑only Wine, swapping the patched modules into a copy of CrossOver, re‑signing the bundle, creating the game bottle, and launching the game.  
- **Full technical documentation** (this file) that explains the development environment, project layout, architecture, CI/CD pipeline, contribution process, debugging tips, and release procedures.  

---  

## 2. Development Environment Setup

### 2.1 System Requirements

| Component | Minimum version | Notes |
|-----------|----------------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 (M4 Pro) and macOS 26.5 (M3). |
| **Apple Silicon** | M‑series (M1/M2/M3/M4) | Intel Macs are **not supported**. |
| **CrossOver** | 26.3 (exact) | Must match the Wine ABI used by the patched build. |
| **Rosetta 2** | Installed | Required because the patched Wine is an **x86_64** build that runs under Rosetta 2 on Apple Silicon. |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` is required for `make`, `gcc`, etc. |
| **Homebrew** | Latest | `/opt/homebrew` on Apple Silicon. |
| **Disk space** | ~5 GB for the build tree | Build time ~10 min on a 10‑core M4, longer on fewer cores. |

### 2.2 Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2.3 Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 2.4 Install Homebrew (if not present)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 2.4 Install Required Homebrew Packages

```bash
brew install \
    bison \
    gcenx/wine/cx-llvm \   # may be unavailable – see issue #51; fallback: compile bundled clang/llvm
    flex \
    mingw-w64 \
    meson \
    pkg-config \
    freetype \
    gnutls \
    molten-vk \
    sdl2 \
    gphoto2 \
    gst-plugins-base \
    krb5 \
    sane-backends
```bash

> **⚠️ Known issue** – `gcenx/wine/cx-llvm` (the pre‑built clang/LLVM bottle) is currently unavailable (GitHub issue #51). If you cannot install it, you must **compile the bundled clang/llvm** from the CrossOver source tarball (see § 4.4).

### 2.4 Verify the Build Toolchain

```bash
which bison          # must point to /opt/homebrew/bin/bison (not /usr/bin/bison)
which clang          # should be the cx‑llvm clang or the bundled clang from the source
clang --version      # e.g. Apple clang version 15.0.0 (clang‑1500.0.40.1)
```bash

### 2.4 Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```python

---  

## 3. Coding Standards and Guidelines

| Area | Guideline |
|------|-----------|
| **File naming** | Python scripts: `snake_case.py`; shell scripts: `lowercase.sh`; C/C++/Wine source: original upstream naming. |
| **Commit messages** | Follow the conventional format: `type(scope): short summary`<br>Example: `feat(wine): add NOP‑skip handling for 0F 1F`<br>Include a concise description, the motivation, and any relevant references (e.g., bug numbers). |
| **Branch naming** | Use feature branches: `feature/<short‑description>` or `bugfix/<issue‑id>`. |
| **Linting** | Python: `flake8` (max line length 88).<br>Shell: `shellcheck`. |
| **Formatting** | Python: `black` (line length 88).<br>Wine C/C++: follow upstream `clang-format` rules (LLVM style). |
| **Documentation** | All public functions must have a docstring/comments. README, installation, and architecture docs must be kept up‑to‑date. |
| **License** | Source files retain the original Wine LGPL‑2.1‑or‑later license. All scripts and documentation are MIT. |
| **Pull‑request checklist** | 1. Pass CI.<br>2. Run `scripts/01-capture-failure.sh` (or equivalent) on a clean bottle and verify no new crashes.<br>3. Ensure the diff applies cleanly to the target CrossOver version.<br>4. Update `CHANGELOG.md` if a public change is made. |

---  

## 4. Project Structure

```yaml
Endfield_FineWine/
│
├─ .github/
│   └─ workflows/
│       ├─ build.yml                # CI: build patched Wine
│       ├─ nightly.yml              # CI: nightly build & test
│       └─ update-wiki.yml          # CI: generate wiki from docs
│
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
│
├─ patches/
│   ├─ stage1-macos/               # Rosetta 2 signal‑handling fixes
│   ├─ stage2-dwproton/            # dw‑proton anti‑cheat patches
│   └─ README.md                   # inventory of each patch
│
├─ scripts/
│   ├─ build-wine.sh               # deps → fetch → configure → build
│   ├─ swap-into-crossover.sh        # copy CrossOver, swap modules, re‑sign
│   ├─ create-bottle.sh            # create the “Arknights Endfield” bottle
│   ├─ launch-endfield.sh          # run with -force-d3d11, debug options
│   ├─ 01-capture-failure.sh       # capture logs for failure analysis
│   └─ README.md                   # usage of each script
│
├─ patcher-app/
│   ├─ README.md
│   └─ (SwiftPM package for the GUI patcher)
│
├─ .github/
│   └─ (CI workflows)
│
└─ (other files – e.g., CHANGELOG.md, LICENSE)
```yaml

### 4.1 Key Scripts

| Script | Purpose | Example invocation |
|--------|---------|--------------------|
| `./scripts/build-wine.sh all` | Full build: dependencies → fetch → configure → compile (x86_64 under Rosetta). | `./scripts/build-wine.sh all` |
| `./scripts/swap-into-crossover.sh` | Deploy the patched Wine into a copy of CrossOver, re‑sign, de‑quarantine. | `./scripts/swap-into-crossover.sh` |
| `./scripts/create-bottle.sh` | Create the “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal, DLSS, MSync). | `./scripts/create-bottle.sh` |
| `./scripts/launch-endfield.sh` | Launch the game with `-force-d3d11` (or `-force-vulkan` for experimental). | `./scripts/launch-endfield.sh` |
| `./scripts/01-capture-failure.sh` | Run a game session with full debug logging, automatically saving `cxlog.txt`. | `./scripts/01-capture-failure.sh` |

All scripts are **POSIX‑compatible** and heavily commented. See each script’s header for detailed usage instructions.

### 4.2 Patches

- **stage1‑macos/** – two Rosetta 2 bug fixes (`handle_cet_nop` for `0F 1F` NOPs and privileged‑instruction detection).  
- **stage2‑dwproton/** – the 17 `ntoskrnl.exe` back‑ports, the `KiUser*Dispatcher` int3 spoof, and the QPC‑based `NtDelayExecution` implementation.  

All patches are applied with `git apply` inside the Wine source tree (see § 4.4).  

---  

## 5. Architecture and Under‑the‑Hood Details

### 5.1 CrossOver Wine Architecture

- **CrossOver.app** → **SharedSupport/CrossOver/** (the “CX_ROOT”).  
- **bin/** – contains `wine64`, `wine32on64-preloader`, `wineserver`, `wineloader`.  
- **lib/wine/** – 32‑bit side libraries (PE + `.so`).  
- **lib64/wine/** – 64‑bit side libraries (PE + `.so`).  
- **apple_gpt/** – GPTK/D3DMetal payload (bundled with CrossOver).  

The **x86_64** Wine binary runs under **Rosetta 2** on Apple Silicon, translating x86_64 instructions to arm64 at runtime.  

### 5.2 win32on64 – 32‑bit guest code inside a 64‑bit process

- Enabled with `./configure --enable-win32on64`.  
- Requires a **custom‑patched clang/LLVM** that emits thunk code for 32/64‑bit boundary marshaling.  
- The patched Wine we build is **x86_64‑only** (no 32‑bit support) – the `win32on64` flag is only needed for compatibility with the original CrossOver build that ships a 32‑bit preloader.  

### 5.3 Module Swap (the core of the solution)

| Patched module | Original location | What it contains |
|----------------|-------------------|------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 NOP‑skip, privileged‑instruction (`mov cr3`) handling, QPC timing (`NtDelayExecution`). |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` int3 stub (defeats tpshell detection). |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 back‑ported NT kernel functions required by ACE (mutexes, process info, token, bug‑check callbacks, memory/thread APIs). |

**Why only three modules?**  
CrossOver already supplies all other Wine components (graphics, audio, window management, fonts, TLS). Swapping just these three lets the patched Wine interoperate with the existing D3DMetal backend without rebuilding the whole bundle.

### 5.4 Graphics Translation Pipeline

```python
Endfield (DirectX 11) ──► CrossOver D3DMetal (GPTK 3.0/4.0) ──► Metal (Apple Silicon GPU)
```python

- **DirectX 11** is the only reliable path on macOS.  
- **DirectX 12** → `vkd3d` → Vulkan → MoltenVK → Metal – fails because the game’s DXIL shaders cannot be compiled.  
- **Vulkan** (experimental) works only with **MoltenVK 1.4.2+** (the patched version).  

The **D3DMetal** backend is selected in CrossOver’s **Advanced Settings → Graphics** (`CX_GRAPHICS_BACKEND=d3dmetal`).  

### 5.5 Anti‑Cheat (ACE) Path

- ACE loads its kernel driver (`ACE-BASE.sys`) and user‑mode components (`ACE-Service64.exe`, `ACE-Setup64.exe`).  
- The **int3 spoof** (`kernel32.dll` → `KiUser*Dispatcher`) prevents ACE from detecting the Wine environment.  
- The **ntoskrnl back‑ports** supply the kernel functions ACE expects (e.g., `PsGetProcessImageFileName`).  
- **Timing‑sensitive** checks are satisfied by the QPC‑based `NtDelayExecution` implementation.  

---  

## 6. Testing Procedures

> **False** – there are **no automated unit or integration tests** in this repository. All verification is manual and relies on log capture.  

### 6.1 Manual Test Flow

1. **Build the patched Wine** (`./scripts/build-wine.sh all`).  
2. **Swap modules** into a copy of CrossOver (`./scripts/swap-into-crossover.sh`).  
3. **Create the bottle** (`./scripts/create-bottle.sh`).  
4. **Launch the game** (`./scripts/launch-endfield.sh`).  
5. **Observe** the login screen; if it appears, the anti‑cheat and protector have passed.  

### 6.2 Capturing Failure Logs

The recommended way to collect a reproducible log is:

```bash
./scripts/01-capture-failure.sh \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  --bottle "Arknights Endfield"
```bash

- The script sets `CX_LOG` and runs the game under `CXBIN/wine` with `--wait-children`.  
- The resulting `cxlog.txt` (≈ 70 k lines) contains the full exception chain, stack traces, and module loads.  

### 6.6 Debugging Tips

| Symptom | Likely cause | Debug command |
|---------|--------------|---------------|
| **White/blank screen** | Game launched in Vulkan/DX12 instead of DirectX 11. | Ensure `-force-d3d11` (or “Launch with DirectX 11” in the launcher). |
| **Black screen after FPS/V‑Sync change** | MoltenVK swapchain recreation bug (bundled 1.2.10). | Upgrade MoltenVK to 1.4.2 (`./scripts/build-moltenvk.sh` → `./scripts/package.sh`). |
| **“driver error 13”** | ACE cannot locate `KiUser*Dispatcher` or `ntoskrnl` symbols. | Verify the int3 spoof is applied (`grep -R "int3_stub" cxlog.txt`). |
| **“missing or corrupt unityplayer.dll (error 1114)”** | Wrong `d3d11/d3d12/dxgi.dll` DLLs were swapped. | Restore the original DLLs from a clean CrossOver copy (`cp -a …/crossover-app/Contents/SharedSupport/CrossOver …`). |
| **Crash with exit 137** | Bundle signature broken (macOS quarantine). | Re‑sign the patched bundle: `codesign --force --deep --sign - CrossOver_Endfield_Patch.app` and remove quarantine (`xattr -drs com.apple.quarantine …`). |

---  

## 7. CI/CD Pipeline

The repository uses **GitHub Actions** with three workflows:

| Workflow | Trigger | Main steps |
|----------|---------|------------|
| **build.yml** | `push` to `main` or tag | 1. Checkout source.<br>2. Install Rosetta 2 and Xcode CLT.<br>3. Run `./scripts/build-wine.sh all` (produces `wine64` and `wine32on64`).<br>4. Run `./scripts/swap-into-crossover.sh` on a test CrossOver copy.<br>5. Verify the patched bundle with `codesign` and `spctl`. |
| **nightly.yml** | `schedule` (daily) | Same as `build.yml` but also runs the **performance benchmark** on an M4 Pro VM and uploads the `cxlog.txt` artifact. |
| **update-wiki.yml** | `push` to `main` | 1. Regenerate the project wiki from the `docs/` markdown files (using a custom MkDocs‑Material pipeline).<br>2. Commit the generated `site/` folder back to the repo. |

All workflows publish **artifacts** (`wine64.tar.gz`, `CrossOver_patched.app.zip`, `cxlog.txt`) for later download.  

---  

## 8. Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feature/<short‑description>`).  
2. **Run the full build** locally to ensure the change does not break the pipeline.  
3. **Add tests** only if you implement a new script or modify an existing one; otherwise, rely on manual verification.  
4. **Commit** using the conventional format (`type(scope): summary`).  
5. **Open a Pull Request** against `main`.  
6. **PR checklist** (automatically enforced by CI):  
  - All CI jobs pass.  
  - `scripts/01-capture-failure.sh` runs without new crashes (or you provide a justified reason).  
  - Documentation (`docs/`) is updated if public behavior changes.  
  - Commit message references the relevant issue or design doc.  

### 8.1 Code Review

- Reviewers must verify:  
  - CI passes.  
  - The change respects the **coding standards** (naming, linting, formatting).  
  - The patch set is **minimal** and **well‑documented** (add comments where the intent is non‑obvious).  
  - The PR does not introduce new runtime dependencies beyond what the existing scripts already use.  

- If a PR touches the **patches** directory, reviewers must confirm that the diff applies cleanly to the **current CrossOver source version** (see § 4.4).  

### 8.2 Licensing

- All source files retain their original **LGPL‑2.1‑or‑later** license (Wine).  
- All scripts, documentation, and the `patcher-app` are **MIT** licensed.  
- When contributing, you agree to re‑license any new source files under the same terms as the surrounding code.  

---  

## 9. Debugging and Troubleshooting

### 9.1 Capturing Logs

- Use `./scripts/01-capture-failure.sh` – it automatically sets `CX_LOG` and runs the game with the required debug channels.  
- For a quick, lightweight capture:  

```bash
CX_LOG="$HOME/debug.log" \
  ./scripts/launch-endfield.sh \
  --debugmsg "err+all" \
  --wait-children
```bash

- The log contains timestamps, process IDs, SEH frames, and module loads.  

### 9.7 Common Failure Modes

| Symptom | Root cause | Fix |
|---------|------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature broken (quarantine or missing ad‑hoc signature). | Remove quarantine (`xattr -drs com.apple.quarantine …`), re‑sign with `codesign --force --deep --sign - …`, then verify (`codesign --verify`). |
| **White/blank screen** | Game launched in Vulkan/DX12 instead of DirectX 11. | Use the launcher’s “Launch with DirectX 11” dropdown or `-force-d3d11`. |
| **Black screen after FPS/V‑Sync change** | Out‑of‑date MoltenVK (bundled 1.2.10). | Build and install patched MoltenVK (`./scripts/build-moltenvk.sh`). |
| **“driver error 13”** | ACE cannot resolve `KiUser*Dispatcher` or `ntoskrnl` symbols. | Verify the int3 spoof (`grep "int3_stub" cxlog.txt`) and that the patched `kernel32.dll` is loaded. |
| **High CPU usage, freeze** | Memory pressure on 16 GB Macs (swap > 6 GB). | Close background apps, lower texture quality, or use a machine with more RAM. |
| **“unimplemented function … aborting”** | Missing `ntoskrnl` export (stage‑2). | Ensure the `ntoskrnl` back‑ports are present and that the Wine build matches the CrossOver ABI. |

### 9.8 Interpreting `WINEDEBUG`

- `WINEDEBUG=+process` – shows process creation, DLL loads, and unloads.  
- `WINEDEBUG=+seh` – shows SEH exception handling (useful for the protector loop).  
- `WINEDEBUG=+relay` – traces all `GetProcAddress` calls; essential for confirming whether `KiUser*Dispatcher` is being resolved.  

**Tip:** Combine channels for a focused view, e.g.:

```bash
CX_LOG=~/debug.log \
  ./scripts/launch-endfield.sh \
  --debugmsg "+loaddll,+seh,+relay"
```bash

---  

## 10. Build and Release Process

### 10.1 Build the Patched Wine

```bash

# 1. Install dependencies (see § 2.4)

# 2. Clone the repo (if not already)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 3. Build the Wine tree (x86_64 under Rosetta)

./scripts/build-wine.sh all
```bash

*The build produces two binaries:*  

- `wine64` – 64‑bit Wine executable.  
- `wine32on64-preloader` – optional 32‑bit preloader (not needed for Endfield).  

### 10.2 Deploy into CrossOver

```bash

# 1. Make a copy of the installed CrossOver.app (keep the original untouched)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Run the deployment script (it does the copy, module swap, re‑signing)

./scripts/swap-into-crossover.sh
```text

*The script:*  

- Copies the patched `wine64` and `wine32on64` binaries into `…/SharedSupport/CrossOver/bin`.  
- Replaces the three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
- Re‑applies the ad‑hoc code signature to the whole bundle.  
- Removes quarantine attributes.  

### 10.3 Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

*The script creates a bottle named “Arknights Endfield” with the following settings (editable via `cxbottle.conf`):*  

- **Graphics backend:** `d3dmetal` (DirectX 11 → Metal).  
- **DLSS:** enabled (`D3DM_ENABLE_METALFX=1`).  
- **MSync:** enabled (`WINEMSYNC=1`).  

### 10.4 Launch the Game

```bash

# Preferred – use the launcher

./scripts/launch-endfield.sh

# Alternative – direct launch with explicit args

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

*If you need to debug, set `DEBUG=light` or `DEBUG=1` in front of the command.*  

### 10.5 Release Artifacts

The CI pipelines automatically produce:  

- `wine64.tar.gz` – the patched Wine binary.  
- `CrossOver_Endfield_Patch.app.zip` – the fully signed, ready‑to‑run bundle.  
- `cxlog.txt` – a sample log for troubleshooting.  

You can publish these artifacts via GitHub Releases or host them on a private server for downstream users.  

---  

## 11. Code Review Procedures

1. **Automatic checks** – CI must pass all three workflows (`build`, `nightly`, `update-wiki`).  
2. **Manual verification** – the reviewer should:  
  - Run `./scripts/build-wine.sh all` locally.  
  - Execute `./scripts/swap-into-crossover.sh` on a fresh copy of CrossOver.  
  - Launch the game and confirm the login screen appears.  
  - Run `./scripts/01-capture-failure.sh` (or the equivalent) and verify that no new crashes appear.  
3. **Review checklist** (to be added as a PR template):  

  - ✅ CI passes.  
  - ✅ No new crashes in captured logs.  
  - ✅ Patch applies cleanly to the target CrossOver version.  
  - ✅ Documentation (`docs/`) is updated if public behavior changes.  
  - ✅ Commit message follows the conventional format.  

4. **Required approvals** – at least one senior maintainer must approve before merging.  

---  

## 12. Links to Development Tools

| Tool | URL |
|------|-----|
| **GitHub repository** | https://github.com/stoicswe/Endfield_FineWine |
| **CI workflows** | https://github.com/stoicswe/Endfield_FineWine/actions |
| **Issue tracker** | https://github.com/stoicswe/Endfield_FineWine/issues |
| **Pull request template** | `.github/pull_request_template.md` (included in the repo) |
| **Documentation site** | https://github.com/stoicswe/Endfield_FineWine/wiki |
| **CrossOver source tarball** | https://media.codeweavers.com/pub/crossover/source/ (manual download) |
| **Homebrew packages** | https://brew.sh |
| **Xcode Command Line Tools** | https://developer.apple.com/download/all/ |
| **Rosetta 2 installation** | https://support.apple.com/en-us/102149 |
| **GitHub Actions docs** | https://docs.github.com/en/actions |
| **MkDocs (wiki generator)** | https://www.mkdocs.org/ |
| **GitHub Actions documentation** | https://docs.github.com/en/actions |

---  

## 13. Summary

- **Environment** – macOS 15+, Rosetta 2, CrossOver 26.3, Xcode CLT, Homebrew dependencies.  
- **Architecture** – custom 64‑bit‑only Wine built under Rosetta 2, with a surgical swap of three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
- **Anti‑cheat** – dw‑proton patches (int3 spoof, ntoskrnl back‑ports, QPC timing) are applied after the protector loop is resolved.  
- **Graphics** – DirectX 11 → D3DMetal (GPTK 3.0/4.0) is the recommended path; Vulkan is experimental with patched MoltenVK.  
- **CI/CD** – GitHub Actions build, nightly, and wiki‑update workflows automate the entire build‑swap‑sign pipeline.  
- **Testing** – no automated tests; manual verification via log capture (`scripts/01-capture-failure.sh`).  
- **Contribution** – fork, feature branch, PR with CI‑passing changes, documentation updates, and reviewer approval.  

With this documentation in place, new contributors can spin up a development environment, understand the architecture, and safely iterate on the compatibility layer that makes **Arknights: Endfield** run on Apple Silicon macOS.  

---  

*End of documentation.*
