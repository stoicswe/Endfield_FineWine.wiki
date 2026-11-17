# Endfield_FineWine — Troubleshooting Guide

This guide covers common failures, diagnostic steps, and solutions for running **Arknights: Endfield** on Apple Silicon macOS with the patched CrossOver Wine. It is organised by problem area; each entry follows a consistent structure:

- **Symptom** – what you see.
- **Likely cause** – the most common reason.
- **Solution** – step‑by‑step fix, with commands where needed.
- **Further reading** – link to the detailed engineering doc (in `docs/`).

> **Cross‑reference convention**  
> `installation.md` = `docs/installation.md`  
> `troubleshooting.md` = `docs/troubleshooting.md`  
> `graphics-performance.md` = `docs/graphics-performance.md`  
> `14‑performance‑on‑16gb‑macs.md` = `docs/project-information/14-performance-on-16gb-macs.md`  
> `14‑ace‑core‑regression.md` = `docs/project-information/14-ace-core-regression.md`  
> `15‑launcher‑qtwebengine‑crash.md` = `docs/project-information/15-launcher-qtwebengine-crash.md`  
> `18‑d3dmetal‑glue‑mismatch.md` = `docs/project-information/18-d3dmetal-glue-mismatch.md`  
> `patcher‑app/README.md` = `patcher-app/README.md`

---

## 1. Installation & Setup

### 1.1 “CrossOver.app is version X, expected 26.3”

**Symptom:** The swap script or patcher refuses to proceed because the detected CrossOver version is not 26.3.  
**Cause:** The patched Wine modules are built against the Wine 11.0 ABI shipped with CrossOver 26.3. Other versions are incompatible.  
**Solution:** Install the licensed CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover).  
**Reference:** `installation.md` §Requirements.

### 1.2 “CrossOver_Endfield_Patch is damaged and can’t be opened” / binaries killed with exit 137

**Symptom:** Double‑clicking the patched app shows a “damaged” dialog, or `wineserver --version` exits 137.  
**Cause:** The bundle’s code‑signature seal is missing or broken. This happens if you edited files inside the patched app by hand, or if the copy was launched before it was re‑sealed.  
**Solution:**
1. Click **Cancel** (not *Move to Trash*).
2. Re‑run the swap script: `./scripts/swap-into-crossover.sh` (it moves the old copy to the Trash and creates a fresh one).
3. If you must re‑seal manually:
   ```bash
   APP="/Applications/CrossOver_Endfield_Patch.app"
   xattr -rd com.apple.FinderInfo "$APP"
   codesign --force --sign - --preserve-metadata=entitlements "$APP"
   codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash
**Reference:** `troubleshooting.md` §Setup & deployment; `05-swapping-into-crossover.md` §Verified recipe.

### 1.3 Clicking a bottle’s program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver

**Symptom:** A launcher or bottle created before patching keeps launching the original CrossOver.  
**Cause:** CrossOver bakes the creating app’s bundle identifier into every program stub it generates.  
**Solution:**
1. Quit both CrossOver apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher’s **Automated Setup…** does this automatically).  
**Reference:** `installation.md` §4.

### 1.4 The Gryphline launcher opens and then immediately closes when started from the CrossOver app’s bottle *Start* button

**Symptom:** The launcher window appears for 1–2 seconds then vanishes.  
**Cause:** The launcher’s Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the GUI path. This is **not** an ACE problem and no bottle setting fixes it.  
**Solution:** Start the launcher through the `wine` command instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
**Reference:** `installation.md` §5; `15-launcher-qtwebengine-crash.md`.

### 1.5 GRYPHLINK isn’t listed in the bottle (CrossOver shows only “Uninstall GRYPHLINK”)

**Symptom:** The launcher’s shortcuts weren’t registered with CrossOver’s menus (seen after installing from the command line).  
**Solution:** Re‑register them:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash
**Reference:** `troubleshooting.md` §Setup & deployment.

### 1.6 Game stopped launching after a late‑2026 update — log ends in `KeBugCheckEx 65636157`

**Symptom:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.  
**Cause:** The new driver checks that the `DriverInit` return address is a kernel address; Wine’s user‑space address fails the check.  
**Solution:** The `ace-core/0001–0014` patches (already included in the current FineWine build) fix this. Ensure you are running the latest patched build.  
**Reference:** `14-ace-core-regression.md`.

### 1.7 The game runs, but the log shows `KeBugCheckEx 65636154` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Symptom:** ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for the event, then bug‑checks `ExitProcess()`-ing its `winedevice` host.  
**Effect:** The SCM sees the aborted host as `STOPPED`/`1067`. The user‑mode ACE process is separate and stays connected, so **gameplay is unaffected**.  
**Solution:** None needed for gameplay. The kernel component is not actually running.  
**Reference:** `troubleshooting.md` §In-game graphics; `14-ace-core-regression.md` §13.9.

---

## 2. Build & Deployment

### 2.1 Build fails: “Your bison version is too old”

**Symptom:** `configure` dies after a multi‑hour build.  
**Cause:** Homebrew’s `bison` must be ≥ 3.0 and ahead of macOS’s system bison (2.3) on PATH.  
**Solution:**
```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison   # must NOT be /usr/bin/bison
```bash
**Reference:** `04-building-crossover-wine.md` §Dependencies.

### 2.2 Build fails: missing `mingw-w64`, `meson`, `pkg-config`, etc.

**Solution:** `brew install mingw-w64 meson pkg-config`.  
**Reference:** `04-building-crossover-wine.md`.

### 2.3 Swap script fails to copy or sign modules

**Symptom:** `swap-into-crossover.sh` errors out, or the resulting app won’t verify.  
**Cause:** The script expects CrossOver 26.3 at `/Applications/CrossOver.app`.  
**Solution:** Ensure you have the correct version installed and that you have permission to read it.  
**Reference:** `scripts/swap-into-crossover.sh`.

### 2.4 The patched app’s `ntdll.so` lacks the `lib64` rpath → D3DMetal fails

**Symptom:** `d3d11: failed to create device and context (80004005)` and `wined3d` is used instead of D3DMetal.  
**Cause:** The minimal Wine build’s `ntdll.so` does not carry `@loader_path/../../../lib64`, so `cxcompatdb.so` cannot load and the graphics backend falls back.  
**Solution:** The swap script now adds the rpath automatically. If you built manually, run:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash
**Reference:** `13-working-solution.md` §The 2026‑07‑16 regression.

---

## 3. Runtime & Performance
