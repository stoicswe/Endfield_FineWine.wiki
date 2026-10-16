# Source References

> **Purpose** – This page documents the curated list of primary source material, research logs, and supporting documentation that underpins the Endfield_FineWine project. It serves as a reference hub for developers, contributors, and anyone interested in the technical details, failure signatures, and validation steps used throughout the build, patch, and deployment workflow.

---

## Table of Contents

1. [Overview](#overview)  
2. [How to Locate & Use References](#how-to-locate--use-references)  
3. [Key Reference Categories](#key-reference-categories)  
4. [Practical Examples](#practical-examples)  
5. [Troubleshooting & Common Issues](#troubleshooting--common-issues)  
6. [Updating the Reference List](#updating-the-reference-list)  
7. [See Also](#see-also)  

---

## Overview

The **Source References** page is the central repository for all primary documentation, logs, and external links that were consulted while developing the Endfield_FineWine compatibility layer. It includes:

- **Technical logs** captured during failure analysis (e.g., `milestone-1-results.md`).  
- **Patch inventories** for dw‑proton, ACE‑core, and other critical fixes.  
- **Step‑by‑step guides** for building, swapping, and signing the patched Wine.  
- **Cross‑reference links** to related wiki pages (e.g., installation, graphics, troubleshooting).  

All references are hyperlinked to their original source (GitHub, NVD, Apple docs, etc.) and are tagged with confidence levels where appropriate.

---

## How to Locate & Use References

### 1. Finding the Page

- The page lives in the **References** section of the Endfield_FineWine wiki.  
- In the wiki navigation, it is listed under **References → Source References**.  
- Direct URL (if you have a wiki instance): `https://wiki.endfield-finewine.org/wiki/Source_References`

### 2. Typical Use Cases

| Goal | Where to Look | Example |
|------|---------------|---------|
| **Understand the failure signature** | `10-milestone-1-results.md` | See the exact `c0000005` execute‑fault loop in `EndfieldBase.dll`. |
| **Apply the dw‑proton ACE patches** | `02-dwproton-ace-patches.md` | Follow the exact file‑level changes for `ntoskrnl.exe` and `kernel32.dll`. |
| **Build the patched Wine** | `04-building-crossover-wine.md` | Follow the `./scripts/build-wine.sh` command sequence. |
| **Debug a crash** | `troubleshooting.md` + `scripts/01-capture-failure.sh` | Use `WINEDEBUG=+loaddll,+seh` to capture module load order. |
| **Verify graphics backend** | `graphics-performance.md` | Confirm `CX_GRAPHICS_BACKEND=dxmt` and `-force-d3d11` are set. |

### 3. Quick Reference Links (shortcuts)

- **Failure Logs** → `10-milestone-1-results.md`  
- **Patch Inventory** → `02-dwproton-ace-patches.md`  
- **Build & Swap Scripts** → `05-swapping-into-crossover.md`  
- **Graphics & GPTK** → `graphics-performance.md`  
- **Launcher Crash** → `15-launcher-qtwebengine-crash.md`  

---

## Key Reference Categories

| Category | Description | Primary Docs |
|----------|-------------|--------------|
| **Failure Capture** | Detailed logs of the actual crash, including exception codes, stack traces, and process trees. | `10-milestone-1-results.md`, `12-stage1-protector-fault.md` |
| **Patch Inventory** | Full list of dw‑proton and ACE‑core patches, with file locations and purpose. | `02-dwproton-ace-patches.md`, `patches/README.md` |
| **Build & Deployment** | Scripts for building CrossOver Wine, swapping into the app, code‑signing, and quarantine handling. | `04-building-crossover-wine.md`, `05-swapping-into-crossover.md`, `09-implementation-roadmap.md` |
| **Graphics & GPTK** | Backend selection, D3DMetal, DXMT, DXVK, and optional GPTK4 integration. | `graphics-performance.md`, `06-graphics-and-gptk.md` |
| **Launcher & UI** | QtWebEngine/Chromium renderer issues, direct‑wine launch alternatives. | `15-launcher-qtwebengine-crash.md` |
| **Performance & Memory** | Measured FPS, RAM usage, thermal behavior on 16 GB Macs. | `14-performance-on-16gb-macs.md` |
| **ACE‑Core Regression** | Late‑2026 driver change that introduced `KeBugCheckEx 0x65636157`. | `14-ace-core-regression.md` |
| **Troubleshooting** | Common error messages, fixes, and diagnostic commands. | `troubleshooting.md` |

---

## Practical Examples

### A. Capturing a Debug Log (the most common need)

```bash

# Full log (stderr + stdout) with detailed Wine channels

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
scripts/01-capture-failure.sh \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$CX_LOG" 2>&1
```bash

- **Why it works:** `CX_LOG` forces CrossOver to prepend timestamps, PID, and SEH info to every line.  
- **Tip:** If you only need the Wine side, drop `--wait-children` and use `--debugmsg "err+all"` instead.

### B. Verifying the Patched Module Load Order

```bash

# Show which modules are loaded by the game process

WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh scripts/launch-endfield.sh 2>&1 | \
  grep -E "loaddll|ntoskrnl|kernel32|ntdll"
```bash

- Look for the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) appearing **before** any wined3d or D3DMetal shim.  
- If you see `wined3d` loading first, the `LC_RPATH` fix is missing.

### C. Checking the ACE‑Core Bugcheck

```bash

# Show the exact bugcheck code and arguments

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh scripts/launch-endfield.sh 2>&1 | \
  grep -E "KeBugCheckEx|65636157|Tace"
```html

- Expected output after the fix: **no** `KeBugCheckEx 65636157` lines; only `KeBugCheckEx 65636154` (harmless) from the watchdog thread.

---

## Troubleshooting & Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken after manual edits. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) or manually `codesign --force --sign -` and `xattr -drs com.apple.quarantine`. |
| **White/blank screen after game update** | Game switched renderer back to Vulkan/DX12. | In the Gryphline launcher, select **Launch with DirectX 11** (or start with `-force-d3d11`). |
| **Error 1114 – “missing or corrupt”** | Overwrote `d3d11.dll`/`d3d12.dll` with Apple’s GPTK copies. | Restore the original `lib/wine/x86_64-windows/` DLLs from a clean CrossOver install. |
| **Launcher crashes instantly** | Chromium renderer OOM under Wine (0xe0000008). | Use the **direct wine path** (`scripts/launch-endfield.sh`) or the double‑clickable `Arknights Endfield.app` created by the installer. |
| **`KeBugCheckEx 0x65636157` still appears** | dw‑proton patches not applied or `lsass.exe` stub missing. | Ensure `patches/stage2-dwproton/ace-core/` is applied, rebuild, and verify `lsass.exe` exists in the bottle (`wineboot` must have started it). |

### Quick Checklist Before Re‑launching

1. **Bundle integrity** – `codesign --verify --deep --strict CrossOver_Endfield_Patch.app`  
2. **Quarantine removed** – `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app`  
3. **Bottle config** – `CX_GRAPHICS_BACKEND=dxmt` and `CX_ACTIVE_GRAPHICS_BACKEND=dxmt` in `cxbottle.conf`  
4. **Launch flag** – `-force-d3d11` (or use the launcher’s “Launch with DirectX 11” dropdown)  

If any step fails, consult the relevant **troubleshooting** section in `troubleshooting.md`.

---

## Updating the Reference List

- **When to add a new reference:** after you capture a new log, discover a previously undocumented patch, or confirm a new hardware/software interaction.  
- **How to add:** create a markdown entry with a concise title, a short description, and a link to the source. Example:

  ```markdown
  - **[2026-09-23] EndfieldBase.dll protector loop captured** – `10-milestone-1-results.md` (76,837 lines, `cxlog.txt`).  
    *Confidence: high* – reproduced on M3, CrossOver 26.3, macOS 27.0.
```sql

- **When to remove:** if a reference becomes obsolete (e.g., a deprecated Wine version no longer used) or if the source disappears permanently, mark it as “deprecated” and archive it in a separate `archived-references.md` file.

---

## See Also

- **[Installation & Setup](installation.md)** – Full requirements, build steps, and deployment scripts.  
- **[Graphics & Performance](graphics-performance.md)** – Backend selection, DXMT, D3DMetal, and GPTK4 usage.  
- **[Troubleshooting](troubleshooting.md)** – Detailed error‑code reference and step‑by‑step fixes.  
- **[13-working-solution.md]** – The final, verified solution that gets Endfield past ACE and onto the login screen.  
- **[14-ace-core-regression.md]** – The Oct‑2026 ACE‑Core driver regression and its resolution.  

---

*Document generated on 2026‑09‑23. For any questions or contributions, open an issue on the project’s GitHub repository.*
