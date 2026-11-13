# Known Issues

This page tracks the **current state** of Arknights: Endfield on the patched CrossOver build: what is broken, what has been fixed and in which release, and what is a permanent limitation. It is the status-oriented companion to [troubleshooting.md](troubleshooting.md) (which is organized by *symptom → fix*). If something that used to work has stopped, start here to see whether it is a known regression; if you are hitting a new failure, use the troubleshooting guide and then [capture a log](#reporting-a-new-issue).

> **Reference configuration.** Unless stated otherwise, "current" means **FineWine 1.2.3+**, **CrossOver 26.3** (Wine 11.0), on an **Apple M4 Pro / 24 GB / macOS 27.0**. ARM-specific items apply only to **CrossOver ARM (Preview)**, which is experimental.

---

## Status legend

| Marker | Meaning |
|---|---|
| 🔴 **Open** | Broken, no workaround — blocks a feature |
| 🟡 **Open (workaround)** | Broken, but a documented workaround keeps it usable |
| 🟢 **Fixed** | Resolved in a release; listed so you can confirm you are patched |
| ⚪ **Limitation** | By design or upstream; not planned to be "fixed" here |

---

## At-a-glance summary

| Issue | Area | Status | Fixed in |
|---|---|---|---|
| [ACE-CORE `0x65636157` "Wace" driver bugcheck](#ace-core-0x65636157-wace-driverentry-bugcheck) | Anti-cheat | 🟢 Fixed | FineWine 1.2.x (`ace-core` patches) |
| [ACE-CORE `0x65636154` "Tace" runtime bugcheck](#ace-core-0x65636154-tace-runtime-bugcheck) | Anti-cheat | 🟡 Open (cosmetic) | — |
| [Gryphline launcher closes immediately (QtWebEngine)](#gryphline-launcher-closes-immediately-qtwebengine) | Launcher | 🟡 Open (workaround) | — |
| [Black margin around the launcher](#black-margin-around-the-launcher) | Launcher | 🟢 Fixed | FineWine 1.1.0+ |
| [D3DMetal 4.0b3 glue mismatch (CN launcher)](#d3dmetal-40b3-glue-mismatch-cn-launcher) | Graphics | 🟢 Fixed | FineWine 1.4.2+ |
| [White / blank screen after a game update](#white--blank-screen-after-a-game-update) | Graphics | 🟡 Open (workaround) | — |
| [DLSS black screen on stock DXMT](#dlss-black-screen-on-stock-dxmt) | Graphics | 🟡 Open (workaround) | Needs DXMT NGX fix |
| [ARM logo freeze](#arm-logo-freeze) | ARM | 🟢 Fixed | FineWine (ARM) |
| [ARM world-load crash (`RtlWalkFrameChain`)](#arm-world-load-crash-rtlwalkframechain) | ARM | 🟢 Fixed | FineWine (ARM) |
| [ACE drivers do not start on ARM](#ace-drivers-do-not-start-on-arm) | ARM | 🔴 Open | — |
| [ARM stalls / server connection timeout](#arm-stalls--server-connection-timeout) | ARM | 🟡 Open (workaround) | — |
| [Mod injection (XXMI / EFMI)](#mod-injection-xxmi--efmi) | Modding | ⚪ Not supported | — |

---

## Anti-cheat (ACE)

The anti-cheat work is the core of this project. The full engineering write-up is in [project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md).

### ACE-CORE `0x65636157` "Wace" DriverEntry bugcheck

- **Status:** 🟢 **Fixed** (hardware-verified).
- **Symptom:** After a late-2026 game update, the game stopped launching. The log ended in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`. The update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.
- **Root cause:** ACE-CORE inspects the driver-init **return address** and bug-checks at entry when it is not a kernel address (bits 48–63 clear = user space = Wine/emulator). ACE-CORE also scans the process list for `lsass.exe`, which stock CrossOver does not ship.
- **Fix:** The `ace-core/` patch set (ported from `mary-ext/crossover-wine-endfield`) ORs the kernel return-address bits into the stack before `DriverInit`, and ships an `lsass.exe` stub started from `wineboot`. See [14 → §11](project-information/14-ace-core-regression.md).
- **If you still see it:** confirm you are on a FineWine release that carries the `ace-core` patches, and that `wineboot` re-ran so the `lsass.exe` stub started (recreate the bottle, or restart it). Reference: [issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

### ACE-CORE `0x65636154` "Tace" runtime bugcheck

- **Status:** 🟡 **Open, but cosmetic** — the game is fully playable.
- **Symptom:** After the game launches, the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both `ACE-CORE` services report `STOPPED` with exit code `1067` (`ERROR_PROCESS_ABORTED`).
- **What it means:** `65636154` decodes to ASCII `"Tace"`. ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits ~1 s for an event that never arrives, then bug-checks and `ExitProcess()`es its `winedevice` host. The **user-mode ACE process is separate and stays connected**, so the game plays normally — but the kernel component is **not actually running**.
- **Workaround:** None needed for gameplay. If a future game build ever requires a live CORE driver, this would become blocking; it currently is not.
- **Status detail:** Every Wine-deliverable callback family (process/thread create, in-process and cross-process Ob callbacks, control-device IRPs, user-mode load-image notify) has been implemented and tested; none satisfies the watchdog, which appears to be an internal, VMProtect-virtualized timing check. See [14 → §13.9](project-information/14-ace-core-regression.md).

---

## Launcher

### Gryphline launcher closes immediately (QtWebEngine)

- **Status:** 🟡 **Open (workaround available).**
- **Symptom:** Starting the launcher from the CrossOver bottle's **Start** button opens the window for ~1–2 s, then it closes. `Launcher.exe` is only a bootstrap; its Chromium renderer (`QtWebEngineProcess.exe`) dies with `0xe0000008` (Chromium's shared-memory "OOM" fatal) in the compositor tile workers.
- **What it is not:** Not ACE, not the app-bundle/plist changes, and **no bottle setting fixes it** (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash). Instrumented Wine syscalls show **no failing call** — the "OOM" is decided inside Chromium.
- **Workaround:** Launch the launcher through the direct `wine` path instead of the GUI Start button:

  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
  ```

  Use this to install, update, and play. Full analysis: [project-information/15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

### Black margin around the launcher

- **Status:** 🟢 **Fixed** (FineWine 1.1.0+, x64; and on CrossOver ARM via a runtime shim).
- **Symptom (historical):** The launcher's rounded window sat inside a square black box.
- **Cause & fix:** `Games.exe` uses `DwmEnableBlurBehindWindow` and leaves compositing to DWM (which Wine stubs), so `winemac` forced the window opaque. The `winemac` alpha patch (`stage1-macos/0009`/`0010`) restores per-pixel transparency. On ARM, where `winemac.so` can't be rebuilt, a runtime library is injected. Details and measurements: [project-information/16-launcher-black-margin.md](project-information/16-launcher-black-margin.md).

---

## Graphics

For backend selection and the DirectX-11 rule, see [graphics-performance.md](graphics-performance.md).

### White / blank screen after a game update

- **Status:** 🟡 **Open (recurring; workaround available).**
- **Symptom:** A very common failure after a game update — a white or blank screen.
- **Cause:** The update reset the game's renderer to **DirectX 12**, which