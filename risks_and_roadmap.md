# Risks & Roadmap — Project History

> **Historical document.** This page captures the risk register and implementation roadmap as they existed during the research and early implementation phases (2026-07 to 2026-10). The project has since **succeeded** — the game launches, passes ACE, and is playable. For the current working solution, see [13-working-solution.md](13-working-solution.md). For the ACE-CORE regression and its resolution, see [14-ace-core-regression.md](14-ace-core-regression.md).

---

## Executive Summary (Historical Context)

When this project began, **Arknights: Endfield** was rated *"Installs, Will Not Run"* on macOS by CodeWeavers. The community consensus was that CrossOver + Endfield was impossible due to the **ACE (Anti-Cheat Expert)** anti-cheat. The only known working configuration was on Linux via **dw-proton** (Dawn Winery), which carried four Wine patches to make the game launch.

The central question: **Could the Linux fix be ported to macOS/CrossOver, or were there macOS-specific blockers (Rosetta 2, win32on64, SIP, code-signing) that made it infeasible?**

This document records the risks identified, the de-risking roadmap executed, and the outcomes at each gate.

---

## Risk Register (as of 2026-07-14)

The following risks were ranked by likelihood of killing the project. **Status reflects the final outcome (2026-10-15).**

| # | Risk | Initial Severity | Final Status | Resolution |
|---|------|------------------|--------------|------------|
| **1** | **ACE runs a macOS check no user-space Wine patch can satisfy** (categorical force-quit, kernel telemetry, Rosetta fingerprinting) | 🔴 **Existential** | ✅ **Downgraded → Resolved** | Milestone 1 captured the real failure: a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`**, *before* ACE loads. This is a user-space compatibility bug, not a kernel wall. The dw-proton int3 spoof targets this exact protector. |
| **2** | **Linux fixes don't port to CrossOver's Wine** (int3 hack is `#ifdef __x86_64__`; em-backports target Proton Wine, not `winecx` + `win32on64` fork) | 🟠 **High** | ✅ **Resolved** | The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` guard is satisfied. Rebase conflicts were manageable; the patch set applies cleanly to CrossOver 26.3's Wine 11.0. |
| **3** | **Build toolchain unavailability** (`cx-llvm` bottle gone; LLVM sources possibly trimmed from CrossOver tarballs) | 🟠 **High** | ✅ **Resolved** | **Endfield is 64-bit only** — no `win32on64` needed. A **64-bit-only Wine builds with the standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler entirely. |
| **4** | **Rosetta 2 timing/sync mismatch** (ACE is timing-sensitive; QPC busy-wait + MSync validated only on Linux x86_64) | 🟡 **Medium** | ✅ **Mitigated** | The `NtDelayExecution` QPC reimplementation works under Rosetta. MSync is enabled by default in the bottle config. No timing-related ACE trips observed in playtesting. |
| **5** | **macOS code-signing / hardened runtime / library validation blocks swapped binaries** | 🟡 **Medium** | ✅ **Resolved** | **Re-sealing the outer bundle ad-hoc** (`codesign --force --sign - --preserve-metadata=entitlements`) works. Nested CodeWeavers signatures and entitlements are preserved. The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature — the bundle seal covers them. |
| **6** | **Graphics stack unplayable** (Endfield defaults to Vulkan; D3DMetal DX12 has high CPU overhead) | 🟢 **Low** (downstream of launch) | ✅ **Resolved** | **DXMT + `-force-d3d11`** is the winning backend: 120 FPS on M4 Pro, ~50% RAM reduction vs D3DMetal. GPTK4 upgrades the separate D3DMetal backend; DXMT is independent. Vulkan via patched MoltenVK 1.4.2 also works. |

---

## Contradictions Between Sources (Resolved During Research)

| # | Contradiction | Resolution |
|---|---------------|------------|
| **1** | *How (or whether) dw-proton hides Wine from ACE* | **Resolved:** dw-proton's only detection-evasion patch was a **wintrust signature-check bypass** (hiding `winex11`/`winewayland`), **removed** in 2026 and **macOS-irrelevant** (CrossOver uses `winemac.drv`). dw-proton does **no** `wine_get_version`/registry hiding. On Linux, ACE tolerates Wine's fingerprints. |
| **2** | *Is `ntoskrnl.exe` actually the Endfield blocker?* | **Resolved:** The only documented stock-Proton abort (GE #433) was `msimg32.dll.AlphaBlend` — **not** an `ntoskrnl` function. Milestone 1 confirmed: the macOS blocker is the **protector loop**, not a missing ntoskrnl export. The em-backports become relevant only *after* stage 1 clears. |
| **3** | *"D3DMetal is the only D3D12 path"* | **Refuted:** `vkd3d 1.18` (bundled in CrossOver 26) also does D3D12 → Vulkan → MoltenVK → Metal. D3DMetal is only the backend that does D3D12 **directly** to Metal. |
| **4** | *"ACE tolerates Wine via a Steam Deck hardware allowlist"* | **Unverifiable:** No primary source supports this. CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1. Do not build strategy around this claim. |
| **5** | *Architectural direction conflict* (fix needs x86_64 Wine; CrossOver moving to native arm64) | **Acknowledged & Pinned:** The working fix **requires an x86_64 Wine under Rosetta 2** (the int3 spoof compiles only there). CrossOver 27 retires 32-bit bottles and Intel Macs; native arm64 is the future. The project pins to **CrossOver 26.3** (x86_64, Wine 11.0) as the stable base. |
| **6** | *Patch layout drift* (dw-proton deleted `patches/wine/`; moved patches to `wine-dwproton` submodule fork) | **Resolved:** The implementer must **diff the `wine-dwproton` `base` branch** against its upstream Wine base — not look for `patches/wine/`. The inventory in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) reflects the current-tree state. |

---

## Implementation Roadmap (Executed 2026-07 to 2026-10)

The roadmap was designed as a series of **gates** — each milestone produces evidence deciding whether the next (more expensive) milestone is worth starting.

```mermaid
flowchart TD
    M0[M0: Environment Inventory] --> M1[M1: Capture Real Failure ⭐]
    M1 -->|Fixable protector loop| M4[M4: Build/Swap/Sign Pipeline Proof]
    M1 -->|Categorical ACE force-quit| STOP[STOP: Project Dead]
    M4 --> M6[M6: Port Minimal Patch Set ⭐]
    M6 -->|Launches past 1-frame crash| M7[M7: Graphics + Timing Tuning]
    M7 --> DONE[✅ Playable on macOS]
    
    M2[M2: Free Spoofs (no rebuild)] -.->|Optional, run in parallel| M1
    M3[M3: Linux Bisect] -.->|Produces minimal patch set| M6
    M5[M5: Graphics Payload] -.->|Defer until after launch| M7
```python

### Milestone 0 — Environment Inventory ✅ **DONE (2026-07-14)**

| Item | Value |
|------|-------|
| Hardware | Apple M3, macOS 26.5 |
| CrossOver | 26.3.0 (release) + 27.0 Preview |
| Wine arch | **x86_64** (runs under Rosetta 2) — confirms int3 `#ifdef __x86_64__` compiles |
| Bottle | `Arknights Endfield`; `ProductName` = Windows 11 Pro |
| Game | `Endfield.exe` (loads at `0x140000000`), `EndfieldBase.dll` (relocated to `0x6FFFxxxx`) |

**Key finding:** The DIY build path produces x86_64 Wine under Rosetta — the only configuration where the dw-proton int3 hack compiles.

---

### Milestone 1 — Capture the REAL Failure Signature ⭐ ✅ **DONE (2026-07-14)**

**Result:** [10-milestone-1-results.md](10-milestone-1-results.md)

| Observation | Significance |
|-------------|--------------|
| **No ACE module loads** — failure precedes ACE bootstrap | Blocker is **not** anti-cheat kernel wall |
| `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") runs heavy anti-debug via `NtQueryInformationProcess` (classes 0x07, 0x1a, 0x22, 0x0c) | Protector is active and probing |
| **Execute-fault at constant `0x6CD268`** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (DEP fault) | Protector jumps to unmapped address |
| Protector's SEH handler at `EndfieldBase.dll+0x4b02d0` **re-enters itself** → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` | Wine's exception dispatch doesn't match Windows semantics for this protector |
| Process **relaunches** (fresh pid) → loop | Anti-tamper watchdog behavior |

**Verdict:** The blocker is a **protector exception-handling loop**, a **user-space-fixable class** on the dw-proton path. Risk #1 **downgraded**.

**Milestone 1b — Launcher Path (2026-07-14):** Identical failure through `GRYPHLINK/Launcher.exe` → game child dies in same `EndfieldBase.dll` loop (4 retries, 1092 faults). Launcher itself runs fine (QtWebEngine/CEF stack loads). Confirms direct-launch failure is not an artifact.

---

### Milestone 2 — Free User-Space Spoofs (No Rebuild) ⏭️ **DEFERRED**

| Spoof | Purpose | Status |
|-------|---------|--------|
| `winecfg` → Windows 10/11 | OS version spoofing | Already applied (bottle = Windows 11 Pro) |
| `HideWineExports` registry | Hide `wine_get_version` etc. | Not needed — dw-proton doesn't use it; ACE tolerates Wine exports on Linux |
| `PROTON_ENABLE_INT3_HACK=1` | Force int3 spoof | Requires patched Wine (Milestone 6) |

**Decision:** OS spoof already in place; export hiding not proven necessary. Deferred to post-launch tuning.

---

### Milestone 3 — Linux Baseline + Patch Bisect ⏭️ **SKIPPED (No Linux Box)**

The user had no Linux machine. Instead, the **dw-proton patch inventory** ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)) was used directly:

| Patch Family | Load-Bearing? | Ported? |
|--------------|---------------|---------|
| **int3-stub `KiUser*Dispatcher` spoof** (`kernel32/module.c`) | ✅ **Stage 1 candidate** — targets tpshell/protector | ✅ Ported as `patches/stage1-macos/` (Rosetta NOP fix) + `stage2-dwproton/misc/` |
| **`ntoskrnl.exe` em-backports** (17 functions) | ✅ Stage 2 — ACE kernel shim | ✅ Ported as `patches/stage2-dwproton/em-backports/` |
| **`NtDelayExecution` QPC** (`ntdll/unix/sync.c`) | ✅ Timing sensitivity | ✅ Ported |
| **wintrust bypass** | ❌ Removed, macOS-irrelevant | ❌ Not ported |

---

### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof ✅ **DONE (2026-09)**

**Key discovery:** **Endfield is 64-bit only** → no `win32on64` needed → **standard toolchain works**.

| Step | Command | Outcome |
|------|---------|---------|
| Deps | `brew install bison mingw-w64 meson pkg-config` | ✅ bison ≥3.0 on PATH |
| Fetch | `./scripts/build-wine.sh fetch` | ✅ CrossOver 26.3 Wine source (~142 MB) |
| Configure | `./scripts/build-wine.sh configure` (under `arch -x86_64`) | ✅ 64-bit-only, no custom clang |
| Build | `./scripts/build-wine.sh build` | ✅ ~10 min on M4 Pro |
| Swap | `./scripts/swap-into-crossover.sh` | ✅ 3 modules swapped, bundle re-sealed |
| Verify | `codesign --verify --deep --strict` | ✅ Patched app verifies |
| Test | Trivial app (winecfg) | ✅ Runs |

**Verified recipe (2026-09, CrossOver 26.3 / macOS 27 / M4):**
```bash

# Staging copy (never launched) → swap modules → re-seal outer bundle only

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # MUST pass before first launch
```text

**Critical finding:** Stripping the signature **fails** once the copy carries `com.apple.provenance` (attached by Gatekeeper-checked downloaders). Re-sealing the outer bundle ad-hoc works either way.

---

### Milestone 5 — Graphics Payload Integration ⏭️ **DEFERRED → DONE (2026-09)**

GPTK4 / D3DMetal 4 integration via `
