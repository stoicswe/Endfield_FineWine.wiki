# Linux vs macOS Comparison — FineWine Wiki

![fine_wine_ui](./docs/images/fine_wine_ui.png)

## Overview

This page compares running Windows games (specifically **Arknights: Endfield**) on Linux vs macOS using the FineWine compatibility layer. It documents the two-stage fix model, the differences in failure signatures, and the practical implications for users and developers.

> **Status (2026-12-10):** Both stages are solved. Stage 1 (protector fault) fixed in [12](12-stage1-protector-fault.md); Stage 2 (dw-proton port) in [13](13-working-solution.md). This wiki page serves as the historical reference and comparison document.

## The Two-Stage Model

The ACE anti-cheat fix for Endfield on macOS follows a **two-stage model** that differs from the Linux approach:

```mermaid
flowchart TD
    STAGE1["Stage 1 — EndfieldBase.dll protector (tpshell)"] --> STAGE2["Stage 2 — ACE init (ntoskrnl + KiUser*Dispatcher)"]
    
    style STAGE1 fill:#ffcccc,stroke:#333,stroke-width:2px
    style STAGE2 fill:#ffcccc,stroke:#333,stroke-width:2px
```javascript

### Stage 1: The Protector Fault (macOS-specific)

**Linux:** The game reaches ACE init successfully; the blocker is missing `ntoskrnl.exe` functions.

**macOS:** The game fails **before** ACE loads, inside `EndfieldBase.dll` (VMProtect/TenProtect "tpshell"). The exact failure is:

```javascript
EXCEPTION_ACCESS_VIOLATION (c0000005) execute-fault at constant 0x6CD268
→ collided-unwind loop → stack overflow ×273 → virtual_setup_exception stack overflow
```bash

This is a **Rosetta 2 bug** in how it delivers CPU faults for x86 instructions, specifically:
- `0F 1F` multi-byte NOPs being faulted as illegal instructions
- `mov rbx, cr3` privileged instructions being mis-classified

**Fix:** Two Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:
1. Decode multi-byte NOP length and skip past it
2. Call `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

### Stage 2: The ACE Init (Cross-platform)

Once Stage 1 clears, both platforms face similar ACE initialization challenges requiring the dw-proton patch set (`b816be489`). These include:
- int3-stub `GetProcAddress` hack for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`
- `ntoskrnl.exe` em-backports (17 routines)
- `NtDelayExecution` QPC reimplementation

**Key difference:** Stage 1 is macOS-specific and must be cleared first before Stage 2 patches can take effect.

## Failure Signature Comparison

| Aspect | Linux (dw-proton) | macOS (CrossOver) |
|--------|-------------------|-------------------|
| **Where it dies** | After ACE loads (`\\Device\\ACE-BASE` created) | **Before** ACE loads — inside `EndfieldBase.dll` |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → collided-unwind loop → stack overflow |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed** (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |
| **Public Linux report** | Yes — WineHQ bug 59411, GE #433 | **No public report shows our signature** |

> **Verdict:** The macOS blocker is an **earlier, macOS-specific failure** that no public Linux report shows and that dw-proton does not fix. It is CrossOver/macOS-x86_64-specific.

## The Two-Stage Model (Detailed)

```text
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
    │
    ├── Linux: PASSES. The relocated protector executes its exception-based
    │          control flow correctly and proceeds to ACE init.
    └── macOS: FAILS HERE. Execute-fault at 0x6CD268 → collided-unwind loop
              → stack overflow. ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
    │
    ├── Linux: fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
    │          → THIS is what dw-proton b816be489 fixes.
    └── macOS: UNREACHED — we never get here.
```text

## Practical Implications

### For Users

1. **The game launches on macOS after applying the two-stage fix**, but the process is more involved than on Linux:
  - Stage 1 fix (Rosetta 2 signal handling) must be applied first
  - Then Stage 2 dw-proton patches are applied
  - The game reaches the login screen and is playable

2. **Graphics backend choice matters:**
  - **DXMT** (`-force-d3d11`): Recommended for Direct3D 11 games
  - **D3DMetal**: Works but noticeably lower FPS than DXMT
  - **Vulkan/MoltenVK**: Works through patched MoltenVK 1.4.2+

3. **Known residual:** An ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (dw-proton maintainer noted this abort "isn't really related" to the blocker; it's not in the em-backports). The game reaches login regardless.

### For Developers

1. **Stage 1 is the critical path** — without fixing the Rosetta 2 NOP and privileged instruction bugs, Stage 2 patches never take effect.

2. **The int3 `KiUser*Dispatcher` spoof** (`misc/0009`+`0010`) targets `EndfieldBase.dll` = our Stage 1 protector. It is therefore a **Stage 1 fix candidate** — possibly our fix.

3. **Linux baseline + patch bisect** is essential to determine the minimal load-bearing patch subset to port.

## Key Documentation References

| Document | What it covers |
|----------|----------------|
| [10-milestone-1-results.md](10-milestone-1-results.md) | First capture of the failure: an exception loop in the `EndfieldBase.dll` protector before ACE loads |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | Linux ACE failures compared with the macOS-only failure; the two-stage model |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Tracing the protector fault to Rosetta faulting on a `0F 1F` NOP |
| [13-working-solution.md](13-working-solution.md) | The two Rosetta signal fixes plus the dw-proton patches, swapped into CrossOver 26.3 |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-by-patch inventory of dw-proton's ACE patches |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 fingerprints and the Wine and OS spoofs that need no rebuild |

## Troubleshooting

### Common Issues

1. **Game crashes at launch with "driver error 13"**
  - **Cause:** Stage 1 not cleared — the Rosetta 2 privileged instruction bug is still present
  - **Fix:** Ensure both Rosetta signal fixes are applied (`0F 1F` NOP-skip + privileged instruction fix)

2. **White/blank screen after game update**
  - **Cause:** Game update resets renderer to DirectX 12, which doesn't work under CrossOver 26.3
  - **Fix:** Set the game to DirectX 11 mode via the launcher's dropdown next to Start, or launch with `-force-d3d11`

3. **Launcher crashes immediately (QtWebEngine renderer)**
  - **Cause:** Chromium renderer dies on CrossOver's GUI start path
  - **Workaround:** Launch through `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of the GUI's Start button

4. **Memory pressure on 16 GB Macs**
  - **Cause:** Game's GPU allocations share unified memory with the OS
  - **Fix:** Quit background apps (browsers, Discord, Creative Cloud), cap frame rate at 60 FPS, lower texture quality first

### Diagnostic Commands

```bash

# Capture failure log

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+process,+module,+loaddll,+seh,+relay" \
  --wait-children --cx-app "$TARGET" > ~/endfield-debug/cxlog.txt 2>&1

# Check swap usage

sysctl vm.swapusage

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check per-thread CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# Metal Performance HUD (Patcher)

# Tools → Metal HUD… in the patched CrossOver app

```javascript

## Code Examples

### Applying Stage 1 Fix (Rosetta 2 signal handling)

The two fixes are in `dlls/ntdll/unix/signal_x86_64.c`, specifically in the `segv_handler` function:

```c
// Fix 1: Decode multi-byte NOP (0F 1F) and skip past it
case 0x1F:
    // Decode instruction length (prefixes, ModRM, SIB, displacement)
    // Move RIP past the NOP
    // Safe: 0F 1F /0 NOP has zero side effects
    break;

// Fix 2: Privileged instruction (mov rbx, cr3) classification
// In the illegal-instruction path, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION,
// check the faulting instruction with is_privileged_instr().
// If it's privileged, deliver EXCEPTION_PRIV_INSTRUCTION, as on Linux.
if (is_privileged_instr())
    // Deliver EXCEPTION_PRIV_INSTRUCTION
else
    // Default to EXCEPTION_ILLEGAL_INSTRUCTION
    ;
```bash

### Swapping Patched Modules into CrossOver

```bash

# Build the patched Wine

./scripts/build-wine.sh all

# Deploy into CrossOver (creates /Applications/CrossOver_Endfield_Patch.app)

./scripts/swap-into-crossover.sh

# Or manual deployment

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Swap patched modules (moving originals aside as backups)

swap() { mv "$CXR/$2" "$CXR/$2.cxorig" 2>/dev/null; cp "$B/$1" "$CXR/$2"; }
swap dlls/ntdll/ntdll.so                            lib/wine/x86_64-unix/ntdll.so
swap dlls/kernel32/x86_64-windows/kernel32.dll      lib/wine/x86_64-windows/kernel32.dll
swap dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe  lib/wine/x86_64-windows/ntoskrnl.exe

# Add rpath for D3DMetal initialization

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

## Related Topics

- [FineWine (standalone)](#finewine-standalone) — Menu bar app with its own Wine runtime
- [FineWine Patcher](#finewine-patcher) — Patches CrossOver for Endfield + ACE anti-cheat
- [Performance](#performance) — FPS targets, thermals, and tuning
- [Graphics Performance](#graphics-performance) — Backend selection (DXMT, D3DMetal, DXVK, MoltenVK)
- [Technical Architecture](#technical-architecture) — How the patched CrossOver runs Endfield
- [Contributing](#contributing) — PRs welcome for build and deploy scripts

## Conclusion

The Linux vs macOS comparison for running Arknights: Endfield demonstrates that:

1. **Both platforms are now viable** after the two-stage fix model is applied
2. **macOS has an additional Stage 1 barrier** (Rosetta 2 NOP/privileged instruction bugs) that Linux doesn't have
3. **The dw-proton patch set** is necessary but not sufficient on macOS — Stage 1 must clear first
4. **User experience** is generally good once launched, with graphics backend choice being the main tuning knob
5. **Ongoing work** continues on graphics optimization, HDR support, and further performance tuning

The project serves as a compatibility layer in the same category as Valve's Proton on Linux — changing the Wine environment so the game's own services run uninterrupted, with no in-game advantage, no modified game logic, and no DRM circumvention.

---

*Document generated for the FineWine Wiki Project History section. Last updated: 2026-12-10.*
