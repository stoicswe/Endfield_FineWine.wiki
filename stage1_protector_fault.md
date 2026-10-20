# stage1_protector_fault

> **Project History** – *Endfield_FineWine*  
> This page documents the **Stage 1** failure that prevented **Arknights: Endfield** from launching on Apple Silicon macOS under CrossOver. It explains the root cause, the two Rosetta 2 bug fixes that resolve it, the patches that implement those fixes, and the step‑by‑step deployment process.

---

## 1. Overview

The **Stage 1 protector fault** is the first blocker that prevented Endfield from running on macOS. It occurs **before** the ACE (Anti‑Cheat Expert) anti‑cheat loads, inside the game’s `EndfieldBase.dll` (the VMProtect/TenProtect “tpshell” protector).  

The fault manifests as a **repeated execute‑fault (`c0000005`) at address `0x6CD268`**, followed by a **colliding unwind** and a **stack‑overflow** that forces the process to restart. The game never reaches ACE, so the anti‑cheat patches (dw‑proton) are never applied.

---

## 2. Background

| Component | Description |
|-----------|-------------|
| **EndfieldBase.dll** | VMProtect/TenProtect “tpshell” anti‑tamper module (≈ 27 MB). |
| **Rosetta 2** | Translates x86_64 code to arm64 on Apple Silicon; introduces subtle CPU‑fault handling bugs. |
| **ACE** | Anti‑Cheat Expert (Tencent) – loads after the protector; requires a functional `ntoskrnl.exe` export set. |
| **CrossOver** | Commercial Wine distribution; its patched Wine version is **11.0** (Wine 11.0) on macOS. |

The Stage 1 failure is **user‑space** (no kernel driver issue) and is therefore **fixable** without rebuilding the kernel driver.

---

## 3. Root Cause Analysis

### 3.1. The two Rosetta 2 bugs

| Bug | Symptom | Why it matters for Endfield |
|-----|---------|-----------------------------|
| **1. Plain NOP (`0F 1F`) fault** | Rosetta raises an `EXCEPTION_ILLEGAL_INSTRUCTION` on a *single‑byte* NOP (`0x90`) **and** on the *multi‑byte* NOP (`0F 1F`). The latter is emitted pervasively by VMProtect (tens of thousands of times per launch). | The protector’s SEH handler (`handle_cet_nop`) only skips the `0F 1E` (RDSSP) NOP. It has **no case for `0F 1F`**, so the illegal‑instruction exception propagates, causing a recursive unwind loop. |
| **2. Privileged instruction mis‑classification** | `mov rbx, cr3` (reading the CR3 control register) is a legitimate privileged instruction. On Linux it raises a General‑Protection fault (`#GP`), which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta it raises an *invalid‑opcode* fault (`EXCEPTION_ILLEGAL_INSTRUCTION`). | ACE’s SEH handler expects `EXCEPTION_PRIV_INSTRUCTION`; receiving `EXCEPTION_ILLEGAL_INSTRUCTION` makes the check fail and the driver aborts with “driver error 13”. |

Both bugs are **general CrossOver‑on‑Apple‑Silicon issues** (they affect any VMProtect/TenProtect‑protected title) and are documented in WineHQ Bug 45083.

### 3.2. How the fault sequence looks

```text
1. EndfieldBase.dll executes a multi‑byte NOP (0F 1F …) → Rosetta raises EXCEPTION_ILLEGAL_INSTRUCTION.
2. SEH unwind handler (EndfieldBase.dll+0x4b02d0) catches the exception, but because the NOP is not skipped it re‑enters the same handler.
3. The unwind loop repeats ~273 times → stack overflow → virtual_setup_exception → abort_thread(1) → process restart.
4. The restart repeats the same sequence, so the game never reaches ACE.
```text

---

## 4. The Fix – Two Rosetta 2 patches

Both patches are applied to **`dlls/ntdll/unix/signal_x86_64.c`** (the Unix signal handler for x86_64).

### 4.1. Skip `0F 1F` multi‑byte NOPs

```c
/* Existing code */
case 0x1F:   /* 0F 1F – multi‑byte NOP */
    /* Decode length (modrm + optional SIB + displacement) and advance RIP */
    break;   /* <-- NEW: skip the whole instruction */
```html

*Result*: The protector no longer raises an illegal‑instruction fault for any `0F 1F` NOP, which eliminates the infinite unwind loop.

### 4.2. Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions

```c
/* Existing code */
case 0x0F:   /* 0F xx – prefix for privileged ops */
    if (is_privileged_instr(instr)) {
        /* Deliver the expected exception */
        exc_info.exception_code = EXCEPTION_PRIV_INSTRUCTION;
        return;
    }
    /* fall‑through to default handling */
```bash

`is_privileged_instr()` inspects the opcode bytes (modrm, SIB, displacement) and returns `true` for `mov rbx, cr3` and similar privileged ops.

### 4.3. Optional: tpshell int3 spoof (Stage 2)

The int3‑stub hack (`dlls/kernel32/module.c`) spoofs `KiUserApcDispatcher`/`KiUserCallbackDispatcher` with a naked `int3` (`0xCC`). This is **not** part of Stage 1; it is a Stage 2 anti‑cheat measure that dw‑proton already carries. Mention it here only to note that the Stage 1 fix is **independent** of that hack.

---

## 5. Patch Implementation Details

### 5.1. Files to modify

| File | Purpose |
|------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | Core SEH handler (`segv_handler`) – add the two Rosetta fixes. |
| `dlls/kernel32/module.c` | (Stage 2) int3‑stub for `KiUser*Dispatcher` – **not** needed for Stage 1. |

### 5.3. Patch snippet (diff)

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@
- case 0x1F:   /* 0F 1F – multi‑byte NOP */
- /* No handling – falls through to default */
- break;
- case 0x1F:   /* 0F 1F – multi‑byte NOP */
- /* Decode the instruction length (modrm, optional SIB, displacement)
- * and advance RIP past it. 0F 1F has no side‑effects, so skipping is safe. */
- break;
@@
- case 0x0F:   /* 0F xx – prefix for privileged ops */
- /* Default handling – may raise EXCEPTION_ILLEGAL_INSTRUCTION */
- break;
- case 0x0F:   /* 0F xx – prefix for privileged ops */
- if (is_privileged_instr(instr)) {
- /* Deliver the expected exception so ACE can continue */
- exc_info.exception_code = EXCEPTION_PRIV_INSTRUCTION;
- return;
- }
- /* otherwise fall through to default handling */
- break;
```text

*`is_privileged_instr()`* is an existing helper that checks for privileged opcodes (e.g., `mov rbx, cr3`).

---

## 6. How to Apply the Patches

### 6.1. Prerequisites

| Requirement | How to satisfy |
|-----------|----------------|
| **CrossOver 26.3** (or newer) | Download from <https://www.codeweavers.com/crossover> |
| **macOS 27+** (Sequoia) | `softwareupdate --install-rosetta` if needed |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **Build tools** | `brew install bison mingw-w64 meson pkg-config` |
| **Xcode Command Line Tools** | `xcode-select --install` |

### 6.2. Build the patched Wine

```bash

# 1️⃣ Clone the repo (replace <your-fork-url> with your fork or the official mirror)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Build the patched Wine (64‑bit only – Endfield is 64‑bit)

./scripts/build-wine.sh all
```yaml

The script:

1. Installs missing Homebrew dependencies (`bison`, `mingw-w64`, `meson`, …).  
2. Downloads the CrossOver 26.3 source tarball.  
3. Configures and builds a **64‑bit‑only** Wine under Rosetta 2 (the `arch -x86_64` shebang forces the correct toolchain).  
4. Produces `wine64` and `wine32on64` binaries in `build/wine64/`.

### 6.3. Deploy the patched Wine into CrossOver

```bash

# 1️⃣ Make a copy of the original CrossOver.app (so you keep the stock version)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Swap the three patched modules into the new bundle

./scripts/swap-into-crossover.sh
```python

`swap-into-crossover.sh` performs the following actions:

1. Copies the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into  
   `Contents/SharedSupport/CrossOver/lib/wine/`.  
2. Re‑applies the `@loader_path/../../../lib64` rpath to `ntdll.so` so that `cxcompatdb.so` can locate `libgnutls.30.dylib`.  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`) and removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

> **Important:** The script **does not** modify the original `CrossOver.app`. All changes are isolated to the new bundle.

### 6.4. Verify the patch

```bash

# Verify that the patched ntdll.so is present and has the expected hash

shasum -a 256 /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Compare with the hash listed in the patch README (e.g. 5af798c9a40b65b3be756cc3bb3ec0cfd9fb0f17)

# Run with debug logging to confirm the protector no longer crashes

CX_LOG=~/endfield-debug/$(date +%s) ./scripts/launch-endfield.sh \
    --debugmsg "+seh,+virtual,+loaddll" \
    --wait-children
```bash

You should see **no** `c000001d` (illegal‑instruction) or `0x6CD268` messages, and the game should reach the login screen.

---

## 7. Verification Checklist

| ✅ Check | How to verify |
|--------|----------------|
| **Protector no longer crashes** | Look for `c000001d` or `0x6CD268` in `cxlog.txt`. |
| **ACE loads** | After the protector succeeds, you should see `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` loading (search for `ACE` in the log). |
| **D3DMetal backend active** | In the log you should see `set_graphics_backend using d3dmetal as the graphics backend`. |
| **Game launches** | The Gryphline launcher opens, the login screen renders, and you can click **Start**. |
| **Signature integrity** | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` must report “valid”. |

If any of the above fails, re‑run the patch script, double‑check that the patched `ntdll.so` is the one you built, and ensure you are launching the **patched** CrossOver (`CrossOver_Endfield_Patch.app`), not the stock app.

---

## 7. Troubleshooting Tips

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **`c000001d` still appears** | Patched `ntdll.so` not being used (wrong bottle, stale bundle). | Verify the bottle path (`cxbottle.conf`) and re‑run `swap-into-crossover.sh`. |
| **Game launches but ACE aborts with error 13** | The privileged‑instruction fix was not applied (e.g., you edited the wrong file). | Re‑apply the patch, ensure `is_privileged_instr()` is present, rebuild. |
| **Game crashes immediately after launch** | The bundle’s code signature is broken (macOS refuses to run it). | Run `codesign --force --sign - /Applications/CrossOver_Endfield_Patch.app` and `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`. |
| **Launcher crashes (QtWebEngine) but game works** | The launcher’s Chromium renderer is a separate issue (see [15‑launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)). | Use the direct‑wine launcher (`scripts/launch-endfield.sh`) or the double‑clickable `Arknights Endfield.app` that the installer creates. |
| **Performance is low on 16 GB Mac** | Memory pressure, not the protector. | Follow the guidance in [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) – lower texture quality, cap FPS, close background apps. |

---

## 8. Related Documentation

| Page | What you’ll find |
|------|------------------|
| **[12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)** | Full technical deep‑dive, prior‑art hunt, and the exact experiment plan that led to the fix. |
| **[13‑working‑solution.md](13-working-solution.md)** | The complete end‑to‑end solution (patches, deployment, graphics backend, GPTK4 optional). |
| **[02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)** | Inventory of the dw‑proton patches that solve Stage 2 (ACE) – useful after Stage 1 is fixed. |
| **[04‑building‑crossover‑wine.md](04-building-crossover-wine.md)** | Build instructions for the patched Wine (the same script you used). |
| **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** | Detailed manual and scripted steps for swapping modules, code‑signing, and SIP handling. |
| **[09‑implementation‑roadmap.md](09-implementation-roadmap.md)** | The overall milestone plan; Stage 1 is the first gate. |
| **[14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)** | Performance tuning for memory‑constrained Macs (useful after Stage 1 is solved). |

---

## 8. Summary

- **Stage 1** fails because Rosetta 2 mis‑handles two simple instruction‑level bugs in the VMProtect/TenProtect protector.  
- **Two patches** (NOP‑skip and privileged‑instruction detection) in `signal_x86_64.c` eliminate the fault.  
- The patches are applied via the **`swap-into-crossover.sh`** script, which safely swaps the three core modules, re‑signs the bundle, and leaves the original CrossOver untouched.  
- After the patch, **Endfield launches**, ACE loads, and the game runs under D3DMetal (or DXMT) with the recommended DirectX 11 backend.  

The Stage 1 fix is **fully reversible** (just restore the original `ntdll.so`), and the same approach can be reused for any other protected Windows game that runs under CrossOver on Apple Silicon.

---

## 9. References & Further Reading

- **[12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)** – detailed root‑cause analysis and experiment plan.  
- **[13‑working‑solution.md](13-working-solution.md)** – the complete, verified solution that includes Stage 1.  
- **[02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)** – the dw‑proton patches that resolve Stage 2 (ACE).  
- **[04‑building‑crossover‑wine.md](04-building-crossover-wine.md)** – building the custom Wine used for the swap.  
- **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** – step‑by‑step deployment guide.  

---

*End of documentation.*
