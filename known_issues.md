# Known Issues

> **Last updated:** 2026-09-23  
> This page collects known issues when running **Arknights: Endfield** on an Apple Silicon Mac through the patched CrossOver Wine, together with workarounds and solutions. For the overall working solution, see [13-working-solution.md](13-working-solution.md). For deeper engineering background, follow the links into the research docs.

## Table of Contents

1. [Setup & Deployment Issues](#setup--deployment-issues)
2. [In-game Graphics Issues](#in-game-graphics-issues)
3. [Performance & Stability Issues](#performance--stability-issues)
4. [Known Workarounds & Tips](#known-workarounds--tips)
5. [Reporting Issues](#reporting-issues)

---

## Setup & Deployment Issues

### 1.1 CrossOver version mismatch

**Symptoms:**  
`CrossOver.app is version X, expected 26.2` when running the swap script.

**Cause:**  
The patched modules must match the Wine ABI of the installed CrossOver. The scripts target CrossOver **26.2** specifically.

**Solution:**  
Install CrossOver 26.2 from [codeweavers.com](https://www.codeweavers.com/crossover). The swap script will not work with other versions.

---

### 1.2 "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

**Symptoms:**  
- macOS shows a dialog that the patched app is damaged, repeatedly.  
- `wineserver --version` exits with code 137 (SIGKILL).  
- After a failed first launch, the bundle becomes read‑only and cannot be edited.

**Cause:**  
The patched bundle’s code‑signature seal is missing or broken. macOS enforces the seal at first execution; if it is invalid, every binary inside is killed. This often happens after:
- manually editing files inside the patched app,
- a swap that did not re‑seal the bundle,
- or a copy that carries a `com.apple.provenance` xattr.

**Solution:**  
Click **Cancel** (not *Move to Trash*), then re‑run the swap script, which re‑seals the bundle:

```bash
./scripts/swap-into-crossover.sh
```bash

If you edited files by hand, re‑seal the bundle ad‑hoc:

```bash
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
```bash

**Details:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

### 1.3 ACE "driver error 13" comes back

**Symptoms:**  
The game launches but ACE aborts with `driver error 13` (or similar ACE error code).

**Cause:**  
The patched `ntdll.so`, `kernel32.dll`, or `ntoskrnl.exe` are not being loaded. This usually means:
- the swap did not copy the files to the correct paths,
- you launched the **stock** CrossOver app instead of the patched one.

**Solution:**  
- Verify you are running `/Applications/CrossOver_Endfield_Patch.app`, not the stock `/Applications/CrossOver.app`.
- Check that the three patched modules exist in the patched app:
  ```bash
  ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
  ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
  ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash
- If they are missing, re‑run `./scripts/swap-into-crossover.sh`.

---

### 1.4 Start programs from the CrossOver window, not per‑program stubs

**Symptoms:**  
Clicking a shortcut in `~/Applications/CrossOver/` (or Spotlight/Launchpad) results in a “damaged” warning or the app fails to start.

**Cause:**  
CrossOver creates per‑program app stubs in `~/Applications/CrossOver/`. These stubs do not carry a valid code signature, so macOS may reject them.

**Solution:**  
Always start GRYPHLINK / Endfield **from inside the CrossOver window**:
1. Open `/Applications/CrossOver_Endfield_Patch.app`.
2. Select the **Arknights Endfield**
