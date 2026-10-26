# Source References

> **Purpose** – This page documents the primary sources used to develop the Endfield_FineWine project, explains how to locate and use each source, and provides practical guidance for capturing logs, verifying patches, and navigating the extensive documentation ecosystem.

---

## Table of Contents

1. [Overview of Source Types](#overview-of-source-types)  
2. [Documentation & Guides](#documentation--guides)  
3. [Code & Repository Contents](#code--repository-contents)  
4. [Issue Trackers & Bug Reports](#issue-trackers--bug-reports)  
5. [Community & Communication Channels](#community--communication-channels)  
5.1. [Discord & Forums](#discord--forums)  
5.2. [Reddit & Other Communities](#reddit--other-communities)  
5.3. [GitHub & Pull Requests](#github--pull-requests)  
5.4. [Wiki & Documentation Index](#wiki--documentation-index)  
5.5. [External References](#external-references)  
6. [How to Use Source References](#how-to-use-source-references)  
6.1. [Capturing Failure Logs](#capturing-failure-logs)  
6.2. [Verifying Patch Application](#verifying-patch-application)  
6.3. [Finding Documentation & API Details](#finding-documentation--api-details)  
6.4. [Community Support & Troubleshooting](#community-support--troubleshooting)  
7. [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)  

---

## Overview of Source Types

| Category | What it contains | Typical use case |
|----------|------------------|------------------|
| **Documentation & Guides** | Installation guides, architecture overviews, performance notes, troubleshooting manuals | Understanding how to set up, build, and run the game |
| **Code & Repository Contents** | Source code, scripts, build tools, patch files | Inspecting implementation details, modifying scripts, building custom Wine |
| **Issue Trackers & Bug Reports** | GitHub issues, bug reports, feature requests | Understanding failure modes, locating root causes |
| **Community & Communication Channels** | Discord, Reddit, mailing lists, wikis | Real‑time help, sharing results, coordinating patches |
| **External References** | Academic papers, external blogs, related projects | Contextual background, proven techniques from other communities |

---

## Documentation & Guides

The Endfield_FineWine project maintains a comprehensive set of markdown documents that serve as the primary reference material. Below is a curated list of the most important guides, with direct links to their locations.

| Document | What it covers | Link |
|----------|----------------|------|
| **installation.md** | Full requirements, building the patched Wine, deploying into CrossOver, bottle creation, game installation, launch commands, and debug logging | [installation.md](installation.md) |
| **graphics-performance.md** | Graphics back‑ends (D3DMetal, DXMT, DXVK), optional GPTK4 upgrade, performance tuning tips | [graphics-performance.md](graphics-performance.md) |
| **troubleshooting.md** | Common failure symptoms, step‑by‑step fixes (e.g., damaged bundle, white screen, error 1114) | [troubleshooting.md](troubleshooting.md) |
| **14-performance-on-16gb-macs.md** | Measured performance on 16 GB Macs, memory‑pressure freeze, recommended settings | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **13-working-solution.md** | The complete “working solution” – patch set, swap steps, code‑signing, and final verification | [13-working-solution.md](13-working-solution.md) |
| **12-stage1-protector-fault.md** | Detailed analysis of the stage‑1 `EndfieldBase.dll` protector fault, root cause, and fix | [12-stage1-protector-fault.md](12-stage1-protector-fault.md) |
| **14-ace-core-regression.md** | The Oct‑2026 ACE‑CORE regression, driver bugcheck analysis, and the downstream fix | [14-ace-core-regression.md](14-ace-core-regression.md) |
| **09-implementation-roadmap.md** | The ordered, de‑risking milestone plan (the roadmap) | [09-implementation-roadmap.md](09-implementation-roadmap.md) |
| **08-risks-unknowns-open-questions.md** | Risk register, open questions, and contradictions between sources | [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) |

> **Tip:** All of these documents are linked from the wiki’s navigation bar and are also referenced in the “See also” sections of related pages.

---

## Code & Repository Contents

The project’s source code lives in the main GitHub repository. The following directories are the most relevant for developers:

| Directory | Description | Key Files |
|-----------|-------------|-----------|
| `scripts/` | Build, swap, bottle creation, launch, and failure‑capture scripts | `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `launch-endfield.sh`, `01-capture-failure.sh` |
| `patches/` | All patch files (Wine, dw‑proton, ACE‑CORE) | `stage1-macos/`, `stage2-dwproton/`, `ace-core/` |
| `patcher-app/` | GUI application (SwiftUI) that wraps the patching workflow | `PatcherEngine.swift`, `ContentView.swift`, `ModChain.swift` |
| `docs/` | All wiki‑style markdown files (the source of this page) | `source_references.md`, `01-ace-anticheat-and-endfield.md`, etc. |
| `mod-injection/` | Research notes on how XXMI/​EFMI loads mods, including experiment plans | `01-xxmi-efmi-mod-loading.md`, `06-experiment-plan.md`, `07-load-ordering-and-chaining.md` |

### How to explore the code

```bash

# Clone the repository (replace <your-fork-url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# List the top‑level directories

ls -1
```html

You can also browse the repository directly on GitHub:  
<https://github.com/stoicswe/Endfield_FineWine>

---

## Issue Trackers & Bug Reports

The project uses GitHub Issues for all bug reports, feature requests, and discussion. The following issues are especially relevant:

| Issue | Description | Link |
|---------|-------------|------|
| **#43** | ACE‑CORE regression (Oct 2026) – driver bugcheck `0x65636157` | <https://github.com/stoicswe/Endfield_FineWine/issues/43> |
| **#51** | `cx-llvm` bottle unavailability (May 2025) | <https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues/51> |
| **#76** | Launcher crashes with Wine 9.21 and below | <https://github.com/SpectrumQT/XXMI-Launcher/issues/76> |
| **#304** | `d3d11.dll` missing entry point (closed duplicate) | <https://github.com/SpectrumQT/XXMI-Launcher/issues/304> |
| **#343** | Endfield crash on injection (ACE detection) | <https://github.com/stoicswe/Endfield_FineWine/issues/343> |
| **#433** | GE‑Proton abort due to `msimg32.dll.AlphaBlend` | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |

> **How to use these issues:**  
> 1. Search the issue list for keywords like “protector”, “ACE”, “ntoskrnl”, “d3d11”.  
> 2. Open the issue to read the full discussion, view attached logs, and see which patches were applied.  
> 3. Use the “Related” section (if present) to find earlier or later issues that may provide context.

---

## Community & Communication Channels

### Discord & Forums

- **Official Discord** – the primary real‑time chat for developers and testers.  
  Invite link: <https://discord.gg/EndfieldFineWine> (check the project wiki for the latest invite).  
- **#general** – announcements, roadmap updates.  
- **#help** – ask questions, request assistance.  
- **#logs** – share `CX_LOG` captures and `WINEDEBUG` output.  
- **#patches** – discuss patch implementation, review pull requests.

### Reddit & Other Communities

- **r/macgaming** – occasional posts about CrossOver performance and modding.  
  <https://www.reddit.com/r/macgaming/>  
- **r/linux_gaming** – Linux/Proton baseline for Endfield.  
  <https://www.reddit.com/r/linux_gaming/>

### GitHub & Pull Requests

- **Repository:** <https://github.com/stoicswe/Endfield_FineWine>  
- **Pull Requests** – all changes are submitted as PRs; reviewers look for:  
  - correct patch application,  
  - adherence to licensing (LGPL‑2.1 for Wine patches),  
  - proper testing (unit tests, manual verification).  

> **Tip:** When opening a new issue, reference the relevant issue number(s) to keep the discussion threaded.

### Wiki & Documentation Index

The wiki is generated from the `docs/` directory. To view the full index:

<https://github.com/stoicswe/Endfield_FineWine/wiki>

The wiki contains a **searchable table of contents** that mirrors the markdown hierarchy, making it easy to locate any section.

### External References

| Source | Why it matters |
|----------|----------------|
| **WineHQ Bug 59411** | Shows the upstream “native vs builtin” DLL load order problem that the `d3d11=n,b` override solves. |
| **dw-proton commit b816be489** | The exact patch set that makes Endfield launch on Linux; includes the int3 `KiUser*Dispatcher` hack and em‑backports. |
| **Etaash‑mathamsetty/wine-ntoskrnl** | Reference implementation of the `ntoskrnl.exe` em‑backports used in the project. |
| **Apple GamingWiki – Game Porting Toolkit** | Explains GPTK4/D3DMetal integration and why it is optional for Endfield. |
| **CodeWeavers support forums** | Official support notes on bottle configuration, graphics back‑ends, and code‑signing. |

---

## How to Use Source References

### 1. Capturing Failure Logs

When a game fails to launch, the most valuable artifact is a **debug log**. Follow these steps:

1. **Enable detailed logging** in the bottle configuration:

   ```bash

# In cxbottle.conf (or via command line)

   CX_GRAPHICS_BACKEND=dxmt
   CX_DEBUG=1
```bash

2. **Run the game with the capture script** (recommended):

   ```bash
   ./scripts/01-capture-failure.sh \
       --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
       --wait-children \
       "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

   This creates a timestamped directory under `~/endfield-debug/` containing:
  - `cxlog.txt` – full CrossOver log (includes process tree, module loads, and exception details)
  - `macos-log.txt` – system‑wide logs (useful for macOS‑specific issues)

3. **If you need only the Wine side**, use the wrapper directly:

   ```bash
   CX_LOG=~/endfield-debug/20260714-152216/cxlog.txt \
   ./scripts/launch-endfield.sh \
       --debugmsg "err+all" \
       --wait-children
```bash

4. **Parse the log** for key patterns:

   ```bash

# Look for the protector fault

   grep -i "collided unwind" cxlog.txt

# Look for ACE‑related errors

   grep -i "ACE" cxlog.txt
```text

5. **Save the log** for future reference or to open an issue on GitHub.

---

### 2. Verifying Patch Application

After applying a patch (e.g., the int3 `KiUser*Dispatcher` hack), verify that it is actually present in the patched Wine binary:

```bash

# Verify the patched ntdll.so contains the expected symbol

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i "int3_stub"
```bash

If the string appears, the patch is applied. For more rigorous verification, compare the binary hash before and after patching:

```bash

# Compute SHA‑256 of the original and patched binaries

sha256sum /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so.original
sha256sum /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```javascript

If the hashes differ, the patch was applied successfully.

---

### 3. Finding Documentation & API Details

- **API reference** for Wine’s loader (`loader.c`, `loadorder.c`) is in the Wine source tree. Use `git grep` to locate relevant functions.
- **CrossOver’s bottle configuration** is documented in `cxbottle.conf`; the file format is simple `key = value` pairs.
- **CrossOver’s internal logging** can be inspected via `CX_LOG` environment variable; see the **logging** section of `installation.md` for details.

---

## Community Support & Troubleshooting

### Common Failure Patterns

| Symptom | Likely Cause | Quick Check |
|---------|--------------|-------------|
| **“CrossOver.app is damaged and can’t be opened”** | Bundle signature broken after patching | Re‑run `./scripts/swap-into-crossover.sh` and verify the bundle signature with `codesign --verify`. |
| **Black screen after launch** | Wrong graphics backend or missing `-force-d3d11` flag | Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf` and that the launch command includes `-force-d3d11`. |
| **Game crashes immediately after the launcher window appears** | QtWebEngine renderer crash (launcher issue) | Use the direct wine path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **`KeBugCheckEx 0x65636157`** | Missing `ntoskrnl` kernel exports or ACE‑CORE driver integrity check | Verify that the `ace-core` patches are applied and that `lsass.exe` is running (see [14-ace-core-regression.md](14-ace-core-regression.md)). |
| **Memory‑pressure freeze** (sound continues, picture freezes) | Insufficient free memory / swap pressure | Free RAM, quit background apps, or lower in‑game graphics settings. |

### Quick Troubleshooting Checklist

1. **Confirm you are using the patched CrossOver app** (`CrossOver_Endfield_Patch.app`).  
2. **Check the bottle’s `cxbottle.conf`** for correct `CX_GRAPHICS_BACKEND` and `CX_ACTIVE_GRAPHICS_BACKEND` values.  
3. **Run `WINEDEBUG=+loaddll,+seh`** to see which modules are loaded and where failures occur.  
4. **If the game launches but the launcher crashes**, start the game directly via `scripts/launch-endfield.sh` (bypasses the GUI).  
5. **If you see `0xe0000008` (Out‑of‑Memory) in Chromium logs**, the issue is a renderer OOM; try disabling GPU rasterization or using a lower resolution.  

---

## Quick Reference Cheat Sheet

| Task | Command / Action |
|------|------------------|
| **Build patched Wine** | `./scripts/build-wine.sh all` |
| **Swap patched modules into CrossOver** | `./scripts/swap-into-crossover.sh` |
| **Create a new bottle** | `./scripts/create-bottle.sh` |
| **Launch game with debug logging** | `./scripts/launch-endfield.sh DEBUG=1` |
| **Capture failure logs** | `./scripts/01-capture-failure.sh --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay"` |
| **Verify patch presence** | `strings <binary> | grep -i "<patch‑keyword>"` |
| **Check bundle signature** | `codesign --verify --deep --strict CrossOver_Endfield_Patch.app` |
| **Remove quarantine attribute** | `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` |
| **Re‑sign patched bundle** | `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` |
| **View CrossOver version** | `/Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString` |
| **Check Wine version** | `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version` |

---

### Final Note

All source references listed on this page are **publicly accessible** (GitHub, official documentation, or community wikis). When in doubt, start with the **installation.md** guide, then follow the linked documentation for the specific area you are investigating. The combination of detailed logs, verified patch application, and community support makes the Endfield_FineWine workflow robust and repeatable. Happy hacking!
