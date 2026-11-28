# Endfield_FineWine — Troubleshooting Guide

This guide covers the most common problems encountered when running **Arknights: Endfield** through the patched CrossOver build, the FineWine standalone app, or the FineWine Patcher — and how to fix them.

For setup instructions, see [installation.md](installation.md). For the technical background of each fix, see [technical.md](technical.md) and the [docs index](docs/README.md).

---

## How to Use This Guide

- **Symptom first.** Start at the section that matches what you see or experience, then follow the linked diagnostic steps.
- **One change at a time.** Most fixes below change Wine state; applying several at once makes the next failure hard to attribute.
- **Capture before you fix.** Bug reports are much more actionable with a captured log — see [Debugging Procedures](#debugging-procedures-and-log-capture).

---

## Quick Reference: Common Issues at a Glance

| Symptom | Likely cause | Fix |
|---|---|---|
| App shows *"CrossOver.app is version X, expected 26.3"* | Swap against a different CrossOver build | Install CrossOver 26.3 (see [Setup & Installation](#setup-and-installation-issues)) |
| *"CrossOver_Endfield_Patch is damaged and can't be opened"* / processes killed with **exit 137** | Broken bundle seal after manual edits | Re-run swap script / re-seal (see below) |
| Game force-quits with **ACE "driver error 13"** | Patched `ntdll.so` / `ntoskrnl.exe` not loading, or stock app used | Verify patched app, swap paths, launcher |
| Game exits immediately after launch | QtWebEngine renderer crash (`QtWebEngineProcess.exe`) | Use direct `wine --cx-app` path (see below) |
| **Black screen** / **white screen** after launch or update | Renderer reset to DirectX 12; DXMT DLSS bug; stale Vulkan PSO cache | Run with `-force-d3d11`; use TAAU/FSR3; delete PSO cache |
| Log ends in `KeBugCheckEx 65636157` | New `ACE-CORE*.sys` driver aborts at `DriverEntry` | Fixed by `ace-core/0001–0014` patches — see [issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43) |
| Log shows `KeBugCheckEx 65636154` ("Tace") + ACE services `STOPPED` (exit 1067) | Known cosmetic watchdog timeout; user-mode ACE path keeps playing | Harmless for gameplay — see details below |
| Freeze with sound still playing | Memory-pressure freeze on 16 GB Macs | Force-quit, free memory, relaunch |
| Launcher opens inconsistently / crashes | Rosetta/ACE timing + MSync; D3DMetal glue mismatch | Disable MSync, repair D3DMetal, re-create bottle |
| Keys don't work with Chinese input method | Wine input-method handling | Fixed by runtime patch 0061 (see [project info](docs/project-information/35