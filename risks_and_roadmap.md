# Risks and Roadmap — FineWine Project History

## Overview

This page documents the project's risk assessment, known challenges, and the roadmap for future development. It serves as a reference for contributors, users, and stakeholders to understand the project's current state, limitations, and planned direction.

## 🛡️ Risk Assessment

### Critical Risks

| Risk | Status | Impact | Mitigation |
|------|--------|--------|------------|
| **ACE runs a macOS check no user-space Wine patch can satisfy** | ⚠️ Downgraded by milestone 1 | Project viability | Milestone 1 evidence shows the actual failure is a protector exception loop, not a categorical ACE force-quit |
| **Linux fixes don't port to CrossOver's Wine** | ⚠️ Active | Build compatibility | DIY FOSS build produces x86_64 Wine under Rosetta 2 — exactly where the `#ifdef __x86_64__` hack compiles |
| **Build-toolchain unavailability** | ✅ Resolved | Build capability | Roadmap milestone 4 validates the entire build → swap → sign → load pipeline |
| **Rosetta 2 timing/sync mismatch** | ⚠️ Active | Performance stability | QPC busy-wait validated on Linux x86_64; under Rosetta timing may diverge |
| **macOS code-signing/hardened runtime blocks** | ✅ Resolved | Binary loading | Milestone 4 proves re-signing works for custom Wine-swapped CrossOver |
| **Graphics (lowest priority)** | ✅ Downstream | Playability | After ACE satisfied, game may be unplayable but doesn't threaten launch goal |

### Contradictions Between Sources (Resolve Before Relying)

1. **How (or whether) dw-proton hides Wine from ACE** — RESOLVED: dw-proton's only detection-evasion patch was a wintrust signature-check bypass (removed), macOS-irrelevant (targets winex11/driv, not winemac.drv)

2. **Is ntoskrnl.exe actually the Endfield blocker?** — The two areas disagree; milestone 1 observation decides this

3. **"D3DMetal is the only D3D12 path"** — REFUTED: vkd3d 1.18 also does D3D12→Vulkan→MoltenVK

4. **"ACE tolerates Wine via a Steam Deck hardware allowlist"** — UNVERIFIABLE: do not rely on it

5. **Architectural direction conflict** — Working fix needs x86_64 Wine (int3 `#ifdef __x86_64__`), yet CrossOver moves to native arm64

6. **Patch layout drift** — dw-proton deleted `patches/wine/` folder entirely; implementer must diff the `wine-dwproton` fork, not look for `patches/wine/`

### Open Questions (Must Be Answered Before/During Implementation)

- Exact commit that deleted `patches/wine/` (bounded to between `11.0-1` and `11.0-2`)
- Wine base version: dw-proton vs. CrossOver `winecx` — determines rebase difficulty
- Exact Endfield failure signature on macOS/CrossOver — never captured
- Execution model: does the ACE-relevant game process run as x86_64 (under Rosetta) or native arm64
- Which environment checks ACE actually runs on macOS — no primary RE confirms `VirtualApple` / AVX / `Z:` / `HKCU\\Software\\Wine` / `wine_get_*`
- End-to-end code-signing on Sequoia/Tahoe for a swapped-Wine CrossOver — untested
- QPC busy-wait × MSync × Rosetta timing interaction — unknown
- WineHQ bug 59411 full text/call stack — unrecovered (Anubis anti-bot wall)

## 🛤️ Implementation Roadmap

### Milestone Structure

```mermaid
graph TD
    M0[inventory] --> M1[real failure ⭐]
    M1 --> M2[free spoofs]
    M1 --> M3[l linux bisect]
    M3 --> M4[pipeline proof]
    M4 --> M6[port patches ⭐]
    M6 --> M7[graphics/timing]
```python

### Milestone Details

#### Milestone 0 — Environment Inventory (30 min, no risk) ✅ DONE

- Establish exactly what you're working with
- Record: CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version

#### Milestone 1 — Capture the REAL Failure Signature ⭐ ✅ DONE

- Result: see [docs/10-milestone-1-results.md](10-milestone-1-results.md)
- Failure is a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll` (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall
- Two follow-ups remain: 1b (run the faithful launcher path, not direct `Endfield.exe`) and confirming the exact patch that fixes it (milestones 3/6)

#### Milestone 2 — Free User-Space Spoofs (no rebuild)

- Isolate "environment detection" from "kernel-API surface" for free
- Set Windows 10/11 for the bottle via winecfg
- Hide Wine exports via `reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f`
- Retest, compare to milestone-1 baseline

#### Milestone 3 — Linux Baseline + Patch Bisect (no macOS compilation)

- On an x86_64 Linux box (or VM), install Endfield under prebuilt dw-proton
- Bisect the 4 patches in `b816be489`:
  - Toggle the int3 hack off by not setting `PROTON_ENABLE_INT3_HACK` and renaming the process
  - Remove em-backports subsets; see which `ntoskrnl` functions are actually reached
  - Remove the `NtDelayExecution` QPC patch; see if timing breaks
- Output: the minimal patch set that must be ported to macOS

#### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof (first build, no patch risk)

- Obtain CrossOver `winecx` source matching your installed CrossOver's Wine base version
- Obtain the patched clang (`brew install gcenx/wine/cx-llvm`; if unavailable, compile bundled `clang/llvm` from the tarball)
- Build unmodified `wine64` then `wine32on64` (x86_64, under Rosetta)
- Swap the built binaries/libs into a copy of `CrossOver.app` (keeping `/lib64/apple_gpt` payload)
- Re-sign + de-quarantine
- Launch a trivial app (notepad / winecfg) from the patched bundle
- Decision: trivial app runs → pipeline works, proceed. Fails to load/sign → resolve risks before any patching

#### Milestone 5 — (Only if separately needed) Integrate the Graphics Payload

- If Endfield needs GPTK4/D3DMetal 4 specifically, stage the `/lib64/apple_gpt` payload swap CXPatcher-style
- Usually deferrable until after launch

#### Milestone 6 — Port the Minimal Patch Subset ⭐ (First Real Integration)

- Apply the minimal load-bearing subset from milestone 3 onto the CrossOver Wine tree from milestone 4:
  - The int3 `kernel32` hack (`dlls/kernel32/module.c`) — resolve conflicts with CrossOver's `win32on64` module.c
  - The required `em-backports` `ntoskrnl.exe` functions (whichever milestone 1/3 proved reached)
  - The `NtDelayExecution` QPC patch (`dlls/ntdll/unix/sync.c`)
- Rebuild → swap → re-sign → retest Endfield
- Expect rebase conflicts (Proton Wine vs. `winecx`) — this is where the real engineering is
- Set `PROTON_ENABLE_INT3_HACK=1` if the process-name gate doesn't match under CrossOver
- Decision: launcher survives past the 1-frame crash → major milestone; iterate on remaining aborts

#### Milestone 7 — Graphics + Timing Tuning (Only After It Launches)

- Try backends in order of likely fit: **DXMT (force DX11)** → **D3DMetal (DX12)** → **DXVK** → MoltenVK/Vulkan
- Verify timing stability under Rosetta across a play session (QPC wait + MSync interaction, risk #4)
- If ACE trips intermittently on timing, this is where it shows

### Dependency Graph

```mermaid
graph LR
    M0[inventory] -->|feeds every later decision| M1[real failure ⭐]
    M1 -->|kill gate: categorical force-quit → STOP| M2[free spoofs]
    M2 -->|narrows: env-detection vs kernel-API| M3[l linux bisect]
    M3 -->|produces: minimal patch set| M4[pipeline proof]
    M4 -->|gate: build/swap/sign works| M6[port patches ⭐]
    M6 -->|gate: launches past 1-frame crash| M7[graphics/timing]
```python

## 📋 What to Hand the Next Session

- This roadmap + [02](02-dwproton-ace-patches.md) (the patches) + [08](08-risks-unknowns-open-questions.md) (the risks)
- The **milestone-0 inventory** and **milestone-1 failure log** — without those two artifacts, the next session is guessing

## 🔗 Related Documentation

- [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) — Pre-work summary: the blocker, the Linux fix, the macOS obstacles, the go/no-go plan
- [01-ACE-ANTICHEAT-AND-ENDFIELD.md](01-ACE-ANTICHEAT-AND-ENDFIELD.md) — What ACE is and the dw-proton patches that made Endfield launch on Linux
- [02-DWPROTON-ACE-PATCHES.md](02-dwproton-ace-patches.md) — Patch-level inventory of the dw-proton Wine patches behind Endfield's Linux fix
- [08-RISKS-UNKNOWS-AND-CONTRADICTIONS.md](08-risks-unknowns-open-questions.md) — The research-phase risk register
- [09-IMPLEMENTATION-ROADMAP.md](09-implementation-roadmap.md) — The milestone-by-milestone plan used to de-risk the port
- [10-MILESTONE-1-RESULTS.md](10-milestone-1-results.md) — First capture of the failure: an exception loop in the `EndfieldBase.dll` protector before ACE loads
- [12-STAGE1-PROTECTOR-FAULT.md](12-stage1-protector-fault.md) — Tracing the protector fault to Rosetta faulting on a `0F 1F` NOP
- [13-WORKING-SOLUTION.md](13-working-solution.md) — The two Rosetta signal fixes plus the dw-proton patches, swapped into CrossOver 26.3
- [14-ACE-CORE-REGRESSION.md](14-ace-core-regression.md) — The October 2026 ACE-CORE driver: the entry bug check, fixed by the `ace-core` series

## 💡 Practical Examples

### Example 1: Setting Windows Version for Bottle

```bash

# Using winecfg GUI

# 1. Open winecfg

# 2. Go to "Windows Version" tab

# 3. Select "Windows 10" or "Windows 11"

# 4. Click "Apply"

# Using command line

<CrossOver wine> reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f
```bash

### Example 2: Applying Int3 Hack Patch

```bash

# Build 64-bit CrossOver Wine

scripts/build-wine.sh

# Apply all patches

git apply patches/x64/stage1-macos/
git apply patches/x64/stage2-dwproton/

# Rebuild

make -j$(sysctl -n hw.ncpu)

# Swap into CrossOver

scripts/swap-into-crossover.sh

# Re-sign

codesign --force --deep --sign - CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```bash

### Example 3: Launching Through Direct Path (Workaround)

```bash

# Instead of using CrossOver GUI's Start button

wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or direct game launch (kept for reference only)

./scripts/launch-endfield.sh
```text

## 🛠️ Troubleshooting Tips

1. **If ACE force-quits categorically**: Stop — the project is likely a dead end. Milestone 1 must show a fixable abort first.

2. **If build fails at toolchain step**:
  - Verify `bison ≥ 3.0` is on PATH (`which bison` must NOT be `/usr/bin/bison`)
  - Install `mingw-w64` and `meson` via Homebrew if missing
  - Ensure `cx-llvm` is available or compile bundled clang/LLVM from the source tarball

3. **If swapped CrossOver won't launch**:
  - Remove `com.apple.provenance` xattr if present
  - Re-seal the outer bundle ad-hoc: `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`
  - Verify with `codesign --verify --deep --strict CrossOver_Endfield_Patch.app`

4. **If game crashes at 0x6CD268**:
  - This is the protector fault — apply the int3 spoof first
  - If still looping, investigate Rosetta 2 exception delivery or preferred-base contention

5. **If DLSS/MetalFX doesn't work**:
  - Ensure `FINEWINE_TRUST_FINEWINE_NVNGX=1` is set when using DXMT
  - For KosmicKrisp, ensure the driver carries `metalfx: true` in `runtime.json`

## 📊 Skill Level Accessibility

### Beginner

- Understand the high-level risk assessment
- Follow the milestone structure
- Use the provided examples for common tasks

### Intermediate

- Apply the int3 hack and ntoskrnl em-backports
- Build and swap CrossOver Wine
- Configure backend settings for optimal performance

### Advanced

- Rebase patches against CrossOver's `winecx` fork
- Instrument exception handling behavior
- Optimize graphics backend selection per game
- Contribute to upstream Wine/dw-proton patches

## 📝 Change Log

| Date | Change | Author |
|------|--------|--------|
| 2026-12-17 | Initial documentation creation | FineWine Documentation Team |
| 2026-12-10 | Risk assessment updated with milestone 1 evidence | FineWine Documentation Team |
| 2026-12-07 | Roadmap structure finalized | FineWine Documentation Team |
| 2026
