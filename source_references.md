# Source References

> **Purpose:** This page consolidates all external documentation, code repositories, patch details, and tools required to understand, build, and use the **Endfield_FineWine** project. It serves as a reference guide for developers, contributors, and users who need to locate specific information, read patch implementations, or follow the build and deployment workflow.

---

## 📚 Documentation & Guides

The Endfield_FineWine project relies on several detailed guides that explain the architecture, build process, and deployment steps. All of these are linked below for easy access.

| Document | What It Covers | Link |
|----------|----------------|------|
| **Installation & Setup** | Requirements, building the patched Wine, deploying into CrossOver, creating the bottle, and running the game. | [installation.md](installation.md) |
| **Graphics & Performance** | DirectX‑11 rule, backend selection (D3DMetal, DXMT, DXVK), optional GPTK4 upgrade, and performance tuning for 16 GB Macs. | [graphics-performance.md](graphics-performance.md) |
| **Troubleshooting** | Common failures (damaged bundle, white screen, error 1114, etc.) and step‑by‑step fixes. | [troubleshooting.md](troubleshooting.md) |
| **Implementation Roadmap** | Ordered milestones (0‑13) that de‑risk the project, including the critical Stage 1 protector fault. | [09-implementation-roadmap.md](09-implementation-roadmap.md) |
| **Stage 1 Protector Fault** | Detailed analysis of the `EndfieldBase.dll` exception‑dispatch loop and the Rosetta 2 NOP‑skip fix. | [12-stage1-protector-fault.md](12-stage1-protector-fault.md) |
| **Milestone 1 Results** | The actual failure signature captured on stock CrossOver (the stage‑1 protector loop). | [10-milestone-1-results.md](10-milestone-1-results.md) |
| **Linux vs. macOS Comparison** | Log‑sample comparison showing why the dw‑proton patches are necessary but not sufficient for macOS. | [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) |
| **Patch Inventory** | Full list of dw‑proton ACE patches (files, functions, and code snippets). | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| **Build & Swap Scripts** | Step‑by‑step scripts for building the Wine binary, swapping modules into CrossOver, and creating the bottle. | [scripts/README.md](../scripts/README.md) |

---

## 🛠️ Code Repositories & Patch Details

The project’s source code and patches are hosted in several repositories. Below is a curated list of the most important ones, together with a brief description of what each contains.

| Repository / Path | Description | Link |
|-------------------|-------------|------|
| **dw‑proton patches** | The exact Wine patches that make Endfield launch on Linux (int3‑stub, ntoskrnl em‑backports, QPC timing, etc.). | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| **Patch set** | The full set of patches applied to CrossOver 26.3 (stage 1 Rosetta fixes + stage 2 dw‑proton). Includes `dlls/ntdll/unix/signal_x86_64.c`, `dlls/kernel32/module.c`, and `dlls/ntoskrnl.exe`. | [patches/stage1-macos/](../patches/stage1-macos/) & [patches/stage2-dwproton/](../patches/stage2-dwproton/) |
| **Build scripts** | `scripts/build-wine.sh` (deps → fetch → configure → build), `scripts/swap-into-crossover.sh` (module swap & signing), `scripts/create-bottle.sh` (bottle creation). | [scripts/README.md](../scripts/README.md) |
| **Patcher app** | GUI tool (`FineWine Patcher.app`) that automates the module swap, re‑signing, and bundle preparation. | [patcher-app/README.md](../patcher-app/README.md) |
| **CrossOver source** | Forks and community builds of CrossOver Wine (e.g., `Gcenx/winecx`, `sarimarton` gist). | <https://github.com/Gcenx/winecx> |
| **dw‑proton source** | The upstream fork that contains the ACE patches (branch `base`). | <https://dawn.wine/dawn-winery/wine-dwproton> |
| **Wine source** | Upstream Wine (used as a reference for the patches). | <https://github.com/wine-mirror/wine> |

> **Tip:** When reading a patch, always start with the **diff** (e.g., `git show 0001-int3-stub`) and then examine the surrounding context in the file (`dlls/kernel32/module.c`). The patch comments often explain the *why* behind the change.

---

## 📖 How to Use This Page

1. **Identify the problem** you’re trying to solve (e.g., “the game crashes with a stack overflow”).  
2. **Search the relevant section** in the table above (e.g., “Troubleshooting”).  
3. **Follow the linked guide** (e.g., `troubleshooting.md`) for step‑by‑step instructions.  
4. **If you need to read a patch**, locate the file path in the patch inventory (e.g., `dlls/ntdll/unix/signal_x86_64.c`) and view the diff in the repository.  
5. **For build‑related questions**, read the **Implementation Roadmap** (`09-implementation-roadmap.md`) and the **Build & Swap** scripts (`scripts/README.md`).  

> **Quick reference:**  
> - **Failure analysis** → `10-milestone-1-results.md` + `12-stage1-protector-fault.md`  
> - **Patch details** → `02-dwproton-ace-patches.md`  
> - **Build instructions** → `04-building-crossover-wine.md`  

---

## 📂 Key References Table

| Reference | Description | Link | Confidence |
|-----------|-------------|------|------------|
| **Installation Guide** | Full requirements, build steps, and deployment into CrossOver. | [installation.md](installation.md) | high |
| **Graphics & Performance** | Backend selection, GPTK4 upgrade, and 16 GB Mac tuning. | [graphics-performance.md](graphics-performance.md) | high |
| **Troubleshooting** | Fixes for white screen, error 1114, bundle damage, etc. | [troubleshooting.md](troubleshooting.md) | high |
| **dw‑proton ACE patches** | Exact files, functions, and code for the anti‑cheat fix. | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | high |
| **Stage 1 Protector Fault** | Root cause of the `EndfieldBase.dll` exception loop and the Rosetta 2 NOP fix. | [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | high |
| **Build Scripts** | `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`. | [scripts/README.md](../scripts/README.md) | high |
| **Patcher App** | GUI tool that automates module swapping and re‑signing. | [patcher-app/README.md](../patcher-app/README.md) | high |
| **CrossOver Source** | Community‑maintained Wine builds (x86_64 under Rosetta). | <https://github.com/Gcenx/winecx> | medium |
| **dw‑proton Source** | Upstream fork containing the ACE patches (branch `base`). | <https://dawn.wine/dawn-winery/wine-dwproton> | high |

---

## 🛠️ Practical Examples

### 1. Locating the Rosetta 2 NOP‑skip fix

The fix that makes VMProtect run on macOS is in `dlls/ntdll/unix/signal_x86_64.c`. To view it:

```bash

# Clone the repository (replace <url> with the actual repo URL)

git clone https://github.com/your-fork/Endfield_FineWine.git
cd Endfield_FineWine

# Show the specific function

cat patches/stage1-macos/01-rosetta-nop-skip.patch | grep -A 20 "case 0x1F"
```javascript

The relevant snippet (excerpt) looks like:

```c
case 0x1F: { // 0F 1F NOP
    // Decode the multi‑byte NOP (modrm, optional SIB, displacement)
    // Increment RIP past the instruction so the unwind handler continues.
    break;
}
```bash

2. **Running a debug capture**  
   To capture a full log (including `+loaddll`, `+seh`, `+relay`), use the helper script:

   ```bash
   ./scripts/01-capture-failure.sh \
       --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
       --bottle "Arknights Endfield" \
       --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

   The script will create a timestamped directory under `~/endfield-debug/` containing `cxlog.txt` (the full CrossOver log) and `inventory.txt`.

3. **Re‑signing a patched bundle** (after swapping modules):

   ```bash

# Assuming you have a patched copy at /Applications/CrossOver_Endfield_Patch.app

   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

   If you see “resource fork, Finder information, or similar detritus not allowed”, delete the quarantine xattr first (`xattr -cr …`) before re‑signing.

---

## 🚧 Troubleshooting & Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Broken link** (e.g., 404) | The upstream repo moved or the page was removed. | Use the Wayback Machine, search GitHub for the exact filename, or check the project’s `README` for the latest URL. |
| **Out‑of‑date documentation** | Docs may reference older CrossOver versions (e.g., 25.x) that no longer exist. | Verify the CrossOver version you are using (`/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version`). Then compare with the doc’s “tested on” section. |
| **Confusion about which CrossOver version to use** | Different versions bundle different Wine bases (10 vs 11). | Check `cxbottle.conf` inside your bottle for `CX_GRAPHICS_BACKEND` and `CX_ACTIVE_GRAPHICS_BACKEND`. The required version is usually the one that matches the Wine ABI (e.g., 26.3 → Wine 11.0). |
| **Patch application fails** | The patch may not apply cleanly due to line‑number changes or missing context. | Re‑apply the patch with `git apply --reject <patch-file>` and inspect the conflict. If needed, manually edit the file using the diff as a guide. |
| **Code‑signing errors after swap** | The bundle’s signature is broken because the quarantine xattr is still present. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` before re‑signing. |

---

## 📚 Summary

- **All external resources** (docs, patches, scripts, repos) are listed in this page with clear descriptions and confidence levels.  
- **Follow the hierarchy**: start with the relevant guide (installation, graphics, troubleshooting) and then dive into the specific patch or build step you need.  
- **Use the reference table** to quickly locate a source; the confidence column helps you gauge how reliable the information is.  
- **Leverage the scripts** (`scripts/`) for reproducible builds and swaps; they are the backbone of the workflow.  
- **If a link is broken**, consult the project’s GitHub repository or the wiki’s “References” section for the most recent URL.  

By keeping this page up‑to‑date, future contributors and users can quickly find the exact information they need without wading through scattered documentation.  

---

*Document generated on 2026‑09‑23. For any questions, open an issue in the repository or contact the maintainers via the project’s communication channels.*
