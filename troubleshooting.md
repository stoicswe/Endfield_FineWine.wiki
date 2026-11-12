# Endfield_FineWine — Troubleshooting Guide

Comprehensive troubleshooting for running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.

> **Scope & risk.** These patches are provided as-is. They let Endfield's ACE anti-cheat operate on macOS the way it does on Windows; using them is your choice and your risk. Running the game in an unsupported configuration may violate its Terms of Service. This project is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [How to Use This Guide](#1-how-to-use-this-guide)
2. [Symptom Index (Fast Triage)](#2-symptom-index-fast-triage)
3. [System Requirements & Compatibility](#3-system-requirements--compatibility)
4. [Diagnostic Toolkit](#4-diagnostic-toolkit)
5. [Installation & Setup Issues](#5-installation--setup-issues)
6. [Launch & Anti-Cheat Issues](#6-launch--anti-cheat-issues)
7. [Graphics & Rendering Issues](#7-graphics--rendering-issues)
8. [Performance & Memory Issues](#8-performance--memory-issues)
9. [Configuration & Environment Issues](#9-configuration--environment-issues)
10. [Log Analysis Guidance](#10-log-analysis-guidance)
11. [Structured Debugging Procedures](#11-structured-debugging-procedures)
12. [Integration & Compatibility (NotProton, ARM, Mods)](#12-integration--compatibility)
13. [Escalation & Support](#13-escalation--support)
14. [Appendix: Error String Reference](#14-appendix-error-string-reference)

---

## 1. How to Use This Guide

Each entry follows the same structure:

| Field | Meaning |
|---|---|
| **Symptom** | What you actually see (dialog text, log line, behaviour) |
| **Cause** | The underlying mechanism, when known |
| **Fix** | The action that resolves it |
| **Verify** | How to confirm the fix worked |
| **Deep dive** | Link into the engineering docs |

**Golden rule:** change **one thing at a time** and re-test. The stack has four independent dials — the patched app, the bottle configuration, the game's renderer, and the graphics backend — and changing two at once makes the result uninterpretable.

**Before anything else**, confirm you are running the *patched* app, not stock CrossOver:

```bash
ls -d /Applications/CrossOver_Endfield_Patch.app
defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier

# expected: com.codeweavers.CrossOvEF

```text

If that path does not exist, you have not patched yet — see [§5.1](#51-crossoverapp-is-version-x-expected-263).

---

## 2. Symptom Index (Fast Triage)

| Symptom | Section |
|---|---|
| "CrossOver.app is version X, expected 26.3" | [5.1](#51-crossoverapp-is-version-x-expected-263) |
| "CrossOver_Endfield_Patch is damaged and can't be opened" | [5.2](#52-patched-app-is-damaged-and-cant-be-opened) |
| Binaries killed with exit 137 | [5.2](#52-patched-app-is-damaged-and-cant-be-opened) |
| Clicking a bottle program opens *stock* CrossOver | [5.3](#53-launchers-open-the-stock-crossover) |
| GRYPHLINK missing from bottle menu | [5.4](#54-gryphlink-not-listed-in-the-bottle) |
| Installer exits with status `11` | [5.5](#55-windows-program-returns-status-11) |
| Launcher window closes after 1–2 s | [5.6](#56-gryphline-launcher-closes-immediately) |
| Launcher never shows a window under D3DMetal | [5.7](#57-launcher-never-shows-a-window-with-d3dmetal) |
| ACE "driver error 13" | [6.1](#61-ace-driver-error-13) |
| `KeBugCheckEx 65636157` | [6.2](#62-kebugcheckex-65636157-game-will-not-launch) |
| `KeBugCheckEx 65636154` + services STOPPED / 1067 | [6.3](#63-kebugcheckex-65636154--services-stopped-exit-1067) |
| Black window on direct `Endfield.exe` launch | [6.4](#64-black-window-when-launching-endfieldexe-directly) |
| "running multiple game instances" | [6.5](#65-multiple-game-instances-detected) |
| White / blank screen | [7.1](#71-white-or-blank-screen) |
| DLSS turns the scene black | [7.2](#72-dlss-turns-the-scene-black-ngx-parameter-error) |
| `unityplayer.dll` missing or corrupt (1114) | [7.3](#73-unityplayerdll-missing-or-corrupt-error-1114) |
| White screen with High Resolution Mode | [7.4](#74-high-resolution-mode-renders-white) |
| Vulkan: black window after changing FPS | [7.5](#75-vulkan-black-window-after-changing-fps-or-v-sync) |
| Vulkan: stretched bushes / grass | [7.6](#76-vulkan-stretched-or-blocky-geometry) |
| Vulkan: `sampler attribute parameter is out of bounds` | [7.7](#77-vulkan-pipeline-compile-failures-sampler-out-of-bounds) |
| Vulkan: logged out after teleporting to Snowy Forest | [7.8](#78-vulkan-gpu-hang-at-snowy-forest) |
| Black margin around the launcher | [7.9](#79-black-margin-around-the-gryphline-launcher) |
| Freeze with sound still playing | [8.1](#81-memory-pressure-freeze-16-gb-macs) |
| Stutter / momentary freezes | [8.2](#82-shader-compilation-stutter) |
| Overheating / throttling | [8.3](#83-thermal-throttling) |
| MacBook Air unusable | [8.4](#84-macbook-air-is-not-supported) |
| Bottle settings wrong / need reset | [9.1](#91-bottle-configuration-reference) |
| MSync-related instability | [9.2](#92-msync-interactions) |
| ARM / CrossOver Preview problems | [12.2](#122-crossover-arm-experimental) |
| NotProton runner missing from Steam | [12.1](#121-notproton-steam-integration) |

---

## 3. System Requirements & Compatibility

### 3.1 Supported configuration

| Component | Requirement | Notes |
|---|---|---|
| **CPU** | Apple Silicon (M-series) | **Intel Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically | The swapped modules must match the Wine 11.0 ABI |
| **Xcode CLT** | `xcode-select --install` | Needed only for building from source |
| **Homebrew** | `/opt/homebrew` | Needed only for building from source |
| **Disk** | ~5 GB for the build tree | ~10 min build on a 10-core M4; 1.5–2.5 h cold on CI |
| **Cooling** | Active cooling required | MacBook Pro / Studio / mini — **not** MacBook Air |

### 3.2 Verifying your environment

```bash

# macOS + hardware

sw_vers
uname -m                                  # must be arm64
sysctl -n machdep.cpu.brand_string        # "Apple M…"

# Rosetta present?

/usr/bin/pgrep -q oahd && echo "Rosetta running" || echo "Rosetta NOT running"

# CrossOver build

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Is the bundled Wine x86_64 (expected) or arm64?

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```python

> **Why the architecture matters.** The ACE dispatcher spoof is guarded by `#ifdef __x86_64__`. It only exists in an x86_64 Wine running under Rosetta 2. A native arm64 CrossOver build compiles it out entirely.

### 3.3 Known-incompatible configurations

| Configuration | Result |
|---|---|
| Intel Mac | Not supported at all |
| macOS < 15 | Rosetta AVX support insufficient; untested |
| CrossOver ≠ 26.3 (x64 path) | Module ABI mismatch — swap script refuses |
| MacBook Air (any chip) | Thermal throttling to unusability |
| 8 GB unified memory | Not viable — the game alone needs 8–12 GB |
| 16 GB unified memory | Playable at reduced settings; see [§8.1](#81-memory-pressure-freeze-16-gb-macs) |

---

## 4. Diagnostic Toolkit

### 4.1 The capture script (start here)

```bash
./scripts/01-capture-failure.sh
```bash

This is the canonical way to produce a bug-report-grade log. It wraps the launch with `CX_LOG` and `--wait-children` and writes an inventory plus the full trace.

### 4.2 Manual log capture

> **Critical:** CrossOver's `bin/wine` is a wrapper that **overwrites** an exported `WINEDEBUG`. A plain `WINEDEBUG=… wine … > log` captures almost nothing. Use `--debugmsg` or `CX_LOG` instead.

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Lightweight: only the channels you ask for, on stderr

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all --cx-app "C:/Program Files/GRYPHLINK/
