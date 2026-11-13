# Troubleshooting — Endfield_FineWine

Comprehensive guide to diagnosing and fixing problems with **Arknights: Endfield** running on Apple Silicon macOS through the FineWine-patched CrossOver Wine.

> **Scope.** This document covers the patched CrossOver build (`CrossOver_Endfield_Patch.app`), the FineWine Patcher app, the build/deploy scripts, the game bottle, graphics backends, anti-cheat (ACE) initialization, and the optional Steam/NotProton and mod (EFMI/XXMI) integrations.
>
> **Not covered.** Problems inside the game itself (account, payment, in-game bugs) or problems with CrossOver unrelated to this patch set. Those belong with Gryphline or CodeWeavers.
>
> **Safety.** These patches let Endfield's anti-cheat run under Wine; they do **not** bypass it. Running the game in an unsupported configuration may violate its Terms of Service. That risk is yours — see [LICENSE](../LICENSE).

---

## Contents

1. [Quick triage](#1-quick-triage)
2. [Requirements checklist](#2-requirements-checklist)
3. [Installation and deployment](#3-installation-and-deployment)
4. [First launch and the Gryphline launcher](#4-first-launch-and-the-gryphline-launcher)
5. [Anti-cheat (ACE) problems](#5-anti-cheat-ace-problems)
6. [Graphics and rendering](#6-graphics-and-rendering)
7. [Performance, memory, and thermals](#7-performance-memory-and-thermals)
8. [Configuration and environment](#8-configuration-and-environment)
9. [Integration and compatibility](#9-integration-and-compatibility)
10. [Diagnostics toolkit](#10-diagnostics-toolkit)
11. [Log capture and analysis](#11-log-capture-and-analysis)
12. [Escalation and support](#12-escalation-and-support)

---

## 1. Quick triage

Find your symptom, then jump to the section.

| Symptom | Likely cause | Section |
|---|---|---|
| "CrossOver.app is version X, expected 26.3" | Wrong CrossOver version | [3.1](#31-crossover-version-mismatch) |
| "CrossOver_Endfield_Patch is damaged and can't be opened" | Broken code signature seal | [3.2](#32-damaged-bundle--exit-137) |
| "Operation not permitted" when editing the app | App Management protection | [3.3](#33-operation-not-permitted) |
| Build fails on `bison` / `configure` | Toolchain ordering | [3.4](#34-build-failures) |
| Clicking a bottle program opens **stock** CrossOver | Launcher stubs bound to the wrong app | [3.7](#37-launchers-open-the-stock-crossover) |
| Launcher window flashes and closes | QtWebEngine renderer crash | [4.1](#41-launcher-closes-immediately) |
| Launcher never shows a window with D3DMetal | D3DMetal framework/DLL mismatch | [3.6](#36-d3dmetal-glue-mismatch) |
| ACE "driver error 13" | Patched modules not loading | [5.1](#51-ace-driver-error-13) |
| `KeBugCheckEx 65636157` | Old ACE-CORE regression | [5.2](#52-kebugcheckex-65636157--game-will-not-launch) |
| `KeBugCheckEx 65636154`, services `STOPPED`/1067 | Cosmetic ACE watchdog | [5.3](#53-kebugcheckex-65636154--services-stopped-1067) |
| White / blank screen | Game reset to DirectX 12 | [6.1](#61-white-or-blank-screen) |
| `80004005` device creation failure | Missing `LC_RPATH` on `ntdll.so` | [6.2](#62-d3d11-failed-to-create-device-and-context-80004005) |
| `unityplayer.dll` missing/corrupt (1114) | Graphics DLLs overwritten | [6.3](#63-unityplayerdll-missing-or-corrupt-error-1114) |
| DLSS turns the scene black | DXMT 0.80 NGX bug | [6.4](#64-dlss-black-screen-under-dxmt) |
| Vulkan goes black after changing FPS | Old MoltenVK swapchain bug | [6.5](#65-vulkan-black-window-after-fps-or-v-sync-change) |
| Vulkan: stretched bushes/grass | Stale pipeline cache | [6.7](#67-vulkan-stretched-or-corrupt-geometry) |
| Freeze with sound still playing | Memory-pressure freeze | [7.2](#72-memory-pressure-freeze) |
| Severe stutter / thermal throttling | MacBook Air or background load | [7.1](#71-thermals-and-macbook