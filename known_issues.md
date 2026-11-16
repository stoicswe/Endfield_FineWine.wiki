# Known Issues

This page is the **catalogue of tracked issues** in Endfield_FineWine: what is broken, what is fixed, what has a workaround, and where each one is tracked. It is organised by area and by status rather than by symptom.

> **Looking for "my game shows a white screen, what do I do?"**
> Start with [Troubleshooting](troubleshooting.md), which is symptom-first. This page is the reference behind it: each entry explains the *cause*, the *affected versions*, and the *tracking link*.

---

## How to use this page

### Status legend

| Badge | Meaning |
|---|---|
| ✅ **Fixed** | Resolved in the current release. The entry records what the fix was, so you can tell whether your copy has it. |
| 🔶 **Workaround** | Not fixed in the product, but there is a reliable way to proceed. |
| ⚠️ **Open** | Reproducible, understood at least partly, no fix yet. |
| 🧪 **Experimental** | Only affects the CrossOver ARM (no-Rosetta) variant, which is not a supported configuration yet. |
| ❌ **Out of scope** | Cannot be fixed by this project. Recorded so it is not re-investigated. |

### Versions referenced

Unless an entry says otherwise, "current" means:

| Component | Version |
|---|---|
| CrossOver | **26.3** (Wine 11.0 ABI) |
| FineWine | **1.2.3** |
| macOS | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| Hardware | Apple Silicon only (Intel not supported) |

CrossOver point builds that all report `26.3` can ship different Wine modules. When reporting anything, include the exact build:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```

---

## Quick index

| ID | Issue | Status | Area |
|---|---|---|---|
| [KI-001](#ki-001--crossover-version-mismatch) | "CrossOver.app is version X, expected 26.3" | 🔶 | Setup |
| [KI-002](#ki-002--patched-app-reported-as-damaged--exit-137) | Patched app "is damaged", binaries killed with exit 137 | 🔶 | Setup |
| [KI-003](#ki-003--program-stubs-open-the-stock-crossover) | Bottle/program stubs open the *stock* CrossOver | 🔶 | Setup |
| [KI-004](#ki-004--ace-driver-error-13-returns) | ACE "driver error 13" comes back | 🔶 | Setup |
| [KI-005](#ki-005--windows-program-exits-with-status-11) | Program exits `11`, dialog shows only `msync:` lines | 🔶 | Setup |
| [KI-006](#ki-006--gryphlink-missing-from-the-bottle-menu) | GRYPHLINK not listed in the bottle | 🔶 | Setup |
| [KI-007](#ki-007--d3dmetal-glue-mismatch-launcher-never-shows-a-window) | Launcher never shows a window with D3DMetal | ✅ | Setup |
| [KI-010](#ki-010--gryphline-launcher-closes-immediately) | Launcher opens then closes (`0xe0000008`) | 🔶 | Launcher |
| [KI-011](#ki-011--black-margin-around-the-launcher) | Black margin around the launcher window | ✅ | Launcher |
| [KI-012](#ki-012--failed-to-create-opengl-context-dialog) | "Failed to create OpenGL context" dialog | ⚠️ | Launcher |
| [KI-013](#ki-013--launcher-opens-inconsistently-and-leaves-processes) | Launcher flaky, leaves `winedevice` behind | 🔶 | Launcher |
| [KI-020](#ki-020--ace-core-bugcheck-0x65636157) | `KeBugCheckEx 0x65636157` — game stopped launching | ✅ | Anti-cheat |
| [KI-021](#ki-021--ace-core-bugcheck-0x65636154-tace) | `KeBugCheckEx 0x65636154` ("Tace"), services `STOPPED`/1067 | 🔶 | Anti-cheat |
| [KI-022](#ki-022--ace-drivers-never-start-on-arm) | ACE drivers never start on ARM | 🧪 | Anti-cheat |
| [KI-030](#ki-030--white-or-blank-screen-after-a-game-update) | White/blank screen after a game update | 🔶 | Graphics |
| [KI-031](#ki-031--dxmt--dlss-turns-the-scene-black) | DXMT + DLSS → black scene | 🔶 | Graphics |
| [KI-032](#ki-032--dxmt-turns-white-after-a-swapchain-change) | DXMT turns white after resolution/V-Sync change | ✅ | Graphics |
| [KI-033](#ki-033--vulkan-logout-after-teleporting-to-snowy-forest) | Vulkan: logged out after teleporting to Snowy Forest | ✅ | Graphics |
| [KI-034](#ki-034--vulkan-stretched-geometry-after-a-moltenvk-update) | Vulkan: stretched bushes/grass | 🔶 | Graphics |
| [KI-035](#ki-035--vulkan-pipelines-fail-to-compile-sampler-out-of-bounds) | Vulkan: `'sampler' … out of bounds` | ⚠️ | Graphics |
| [KI-036](#ki-036--unityplayerdll-missing-or-corrupt-error-1114) | `unityplayer.dll` error 1114 | 🔶 | Graphics |
| [KI-037](#ki-037--high-resolution-mode-renders-white) | High Resolution Mode renders white | ⚠️ | Graphics |
| [KI-038](#ki-038--black-screen-on-later-launches) | Black screen on later launches | 🔶 | Graphics |
| [KI-039](#ki-039--black-window-when-starting-endfieldexe-directly) | Black window on direct `Endfield.exe` launch | ❌ | Graphics |
| [KI-040](#ki-040--two-copies-of-the-game-running) | Two copies of the game running | 🔶 | General |
| [KI-050](#ki-050--memory-pressure-freeze-on-16-gb-macs) | Freeze with sound still playing (16 GB) | ⚠️ | Performance |
| [KI-051](#ki-051--macbook-air-thermal-throttling) | MacBook Air thermal throttling | ❌ | Performance |
| [KI-052](#ki-052--shader-compilation-stutter) | Shader compilation stutter | 🔶 | Performance |
| [KI-053](#ki-053--base-m3--8-core-gpu-co-bottleneck) | Base M3: GPU co-bottleneck above ~1440p | 🔶 | Performance |
| [KI-060](#ki-060--d3d11dll-is-missing-expected-entry-point) | `d3d11.dll is missing expected entry point` | 🔶 | Modding |
| [KI-061](#ki-061--injection-race-with-efmi) | EFMI injection race | 🔶 | Modding |
| [KI-062](#ki-062--ace-blocks-mod-injection) | ACE blocks mod injection | ⚠️ | Modding |
| [KI-063](#ki-063--mod-chain-terminates-at-wined3d) | Mod chain ends at wined3d, not Metal | ✅ | Modding |
| [KI-064](#ki-064--xxmi-overwrites-d3dxini) | XXMI overwrites `d3dx.ini` | 🔶 | Modding |
| [KI-070](#ki-070--arm-logo-freeze) | ARM: freeze at the Gryphline logo | 🧪 ✅ | ARM |
| [KI-071](#ki-071--arm-world-load-crash-or-hang) | ARM: crash/hang entering the world | 🧪 ✅ | ARM |
| [KI-072](#ki-072--arm-dxmt-stalls-and-server-connection-timeout) | ARM: DXMT stalls, server connection timeout | 🧪 ⚠️ |