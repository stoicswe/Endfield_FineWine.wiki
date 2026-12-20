# FineWine Troubleshooting Guide

Common failures, diagnostic steps, and fixes for running Windows games on Apple Silicon with FineWine.

> [!TIP]
> FineWine has two paths:
> - **FineWine (standalone)** — menu bar app with its own Wine runtime (macOS 26+, no CrossOver or Rosetta 2).
> - **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 for **Arknights: Endfield only** (macOS 15+, Rosetta 2 required).
>
> Identify which path you are using before following a procedure below.

---

## Contents

- [Before You Begin: System Requirements](#before-you-begin-system-requirements)
- [Installation & Setup Issues](#installation--setup-issues)
- [Launcher & Start-up Issues](#launcher--start-up-issues)
- [Anti-Cheat & ACE Issues](#anti-cheat--ace-issues)
- [In-Game Graphics Issues](#in-game-graphics-issues)
- [Runtime & Performance Issues](#runtime--performance-issues)
- [Configuration & Environment Issues](#configuration--environment-issues)
- [Diagnostic Steps & Tools](#diagnostic-steps--tools)
- [Log Analysis Guide](#log-analysis-guide)
- [Integration & Compatibility Issues](#integration--compatibility-issues)
- [Escalation & Support](#escalation--support)
- [Quick Reference Tables](#quick-reference-tables)

---

## Before You Begin: System Requirements

Verify your machine meets the requirements before troubleshooting.

| Requirement | FineWine (standalone) | FineWine Patcher (CrossOver) |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Apple Silicon (M-series) |
| **macOS** | 26 or newer | 15 (Sequoia) or newer |
| **Rosetta 2** | Not required | **Required** |
| **CrossOver** | Not required | **26.3**, licensed |
| **RAM** | 16 GB+ recommended | 16 GB+ recommended |
| **Cooling** | Actively cooled Mac recommended | Actively cooled Mac recommended |

### Rosetta 2 (Patcher only)

Install Rosetta 2 before patching CrossOver:

```bash
softwareupdate --install-rosetta --agree-to-license
```

Verify it is installed:

```bash
pgrep oahd
```

> [!WARNING]
> **MacBook Air is not recommended** for either path. It has no fan, so sustained Rosetta 2 translation causes thermal throttling, stuttering, and freezes within minutes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## Installation & Setup Issues

### "CrossOver.app is version X, expected 26.3"

**Symptom:** The swap script refuses to proceed because the installed CrossOver is not version 26.3.

**Cause:** The patched Wine modules must match CrossOver 26.3's Wine ABI exactly.

**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). Do not use CrossOver 27 or the preview unless you are rebuilding the Wine modules from matching source.

---

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom:** macOS repeatedly reports the patched app is damaged, or binaries are killed with exit code 137.

**Cause:** The patched bundle's code-signature seal is missing or broken. This happens after editing files inside the app, or if the copy was launched before re-sealing.

**Solution:**

1. Click **Cancel** (not *Move to Trash*).
2. Re-run the swap script, which re-seals the bundle:

   ```bash
   ./scripts/swap-into-crossover.sh
   ```

3. If you edited files inside the patched app by hand, re-seal it yourself:

   ```bash
   codesign --force --sign - --preserve-metadata=entitlements \
     /Applications/CrossOver_Endfield_Patch.app
   ```

4. Verify before first launch:

   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
   ```

> [!WARNING]
> Do not just delete the signature. A bundle with a broken seal gets flagged as "damaged" and every binary inside is killed. Re-seal instead.

Details: [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4)

---

### ACE "driver error 13" comes back

**Symptom:** The game aborts with ACE driver error 13 after previously working.

**Cause:** The patched `ntdll.so` / `ntoskrnl.exe` are not loading, or you launched the stock CrossOver instead of the patched copy.

**Solution:**

1. Confirm you are launching `CrossOver_Endfield_Patch.app`, not `CrossOver.app`.
2. Verify the patched modules are in place:

   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
   ```

3. Re-run `./scripts/swap-into-crossover.sh` to redeploy the patched modules.

---

### Clicking a bottle program opens the stock CrossOver

**Symptom:** A program stub (or an old `Arknights Endfield.app`) launches the stock CrossOver instead of the patched copy.

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching remains bound to the stock app.

**Solution:**

1. Quit both apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**. The Patcher's **Automated Setup…** does this automatically.

---

### Program stubs reported as damaged

**Symptom:** macOS reports per-program app stubs in `~/Applications/CrossOver/` as damaged.

**Cause:** Those stubs' signatures do not verify (`codesign`: "code has no resources but signature indicates they must be present").

**Solution:** Start programs from the CrossOver window, not from the per-program app stubs. Spotlight and Launchpad may find the damaged stubs; use the bottle page instead.

---

### A Windows program returns status 11

**Symptom:** A Windows program in the patched CrossOver returns `11`, with only two `msync:` lines in the error dialog.

**Cause:** Status `11` is macOS reporting a process killed by `SIGSEGV` — a Wine-side crash, not an installer error. The two `msync:` lines are normal wineserver startup output.

**Solution:** Run the same program through the patched app's `wine` from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```

Include in any bug report:
- Your macOS version
- The exact CrossOver build: `defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`
- Whether the previous FineWine Patcher release worked

---

### GRYPHLINK isn't listed in the bottle

**Symptom:** CrossOver shows only "Uninstall GRYPHLINK" after installing the launcher from the command line.

**Cause:** The launcher's shortcuts were not registered with CrossOver's menus.

**Solution:**

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```

Then reopen the bottle's page.

---

## Launcher & Start-up Issues

### The Gryphline launcher opens and immediately closes

**Symptom:** The launcher window appears for a second or two, then closes when started with the bottle's *Start* button.

**Cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on CrossOver's GUI start path. This is unrelated to ACE fixes, and no bottle setting fixes it (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash).

**Solution:** Start the launcher through `wine --cx-app` instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

Details: [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

---

### The launcher opens inconsistently, then crashes and leaves processes behind

**Symptom:** Leftover `winedevice` / `.exe` processes remain after a crash.

**Cause:** Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Solution:**

1. Force-quit leftover Wine processes.
2. Re-apply the bottle with MSync off:

   ```bash
   MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
   ```

3. If it started after switching to DXMT, try the known-stable fallback: bottle backend D3DMetal, the game in Vulkan, and no XXMI DirectX 11 path.
4. If none of that helps, capture the failure with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) before reopening the issue.

Repeated `c0000005` nested exceptions ending in a stack overflow point to the Wine/ACE timing path rather than graphics settings.

---

### The launcher never shows a window with D3DMetal, but works with DXMT

**Symptom:** The CN Gryphline launcher crashes with D3DMetal but works with DXMT.

**Cause:** D3DMetal 4.0b3+ framework mixed with CrossOver's D3DMetal 3.0 DLLs. Every DirectX 11 program crashes as `d3d11.dll` loads and then hangs on Wine's loader lock.

**Solution:**

- The FineWine Patcher shows a **Repair D3DMetal** button for such a copy, and Automated Setup repairs it on its own.
- Otherwise re-patch with the GPTK DMG mounted, or without the GPTK step.

Details: [18-d3dmetal-glue-mismatch.md](project-information/18-d3dmetal-glue-mismatch.md)

For a single Terminal command that runs the launcher with debug channels and leaves a zip on the Desktop, see [18 → Collecting launcher logs](project-information/18-d3dmetal-glue-mismatch.md#collecting-launcher-logs).

---

### Game stopped launching after a late-2026 update

**Symptom:** The log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`.

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.

**Solution:** Apply the `ace-core` patches (`patches/x64/stage2-dwproton/ace-core/`). The game launches and is playable after this fix.

To capture a failure log:

```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll scripts/01-capture-failure.sh
```

Details: [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43).

---

### The game runs, but ACE-CORE services report STOPPED, exit code 1067

**Symptom:** The log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`.

**Cause:** `65636154` decodes to `"Tace"`. ACE-CORE arms its callbacks, a background watchdog waits 1 s, then bug-checks and exits its `winedevice` host. The service manager sees the aborted host as `STOPPED` / `1067` (`ERROR_PROCESS_ABORTED`).

**Solution:** **Harmless for gameplay.** The user-mode ACE process is separate and stays connected, so the game plays normally, but