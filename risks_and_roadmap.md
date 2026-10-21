Based on the project information provided, here is the comprehensive `risks_and_roadmap` documentation for the Project History section:

```markdown

# Risks & Roadmap — Project History

> **Context:** This page documents the risk register and implementation roadmap developed during the research and planning phases of the Endfield_FineWine project. It is part of the **Project History** series and should be read alongside [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) and the [working solution](13-working-solution.md).

---

## Table of Contents

1. [The Risk Register](#the-risk-register)
2. [Risk Mitigation Timeline](#risk-mitigation-timeline)
3. [The Implementation Roadmap](#the-implementation-roadmap)
4. [Milestone Details](#milestone-details)
5. [Decision Framework](#decision-framework)
6. [Current Status](#current-status)
7. [Troubleshooting Roadblock Scenarios](#troubleshooting-roadblock-scenarios)

---

## The Risk Register

The following risks were identified during the research phase, ranked by likelihood of impacting the project. Each risk includes a status update reflecting what was learned during implementation.

### 🔴 Critical Risks

#### Risk 1: ACE runs a macOS check no user-space Wine patch can satisfy

| Attribute | Detail |
|---|---|
| **Status** | ⚠️ **PARTIALLY RESOLVED** — Downgraded from critical after Milestone 1 evidence |
| **Original Assessment** | The existential risk. ACE might hard-require kernel-driver telemetry or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and not tolerate it. CodeWeavers observed ACE force-quitting Endfield on CrossOver 25.1.1 after one launcher frame. |
| **What We Learned** | The actual failure captured on M3/CrossOver 26/27 was **not** a categorical force-quit and **not** a missing-function abort. It was an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), occurring *before* ACE even loads. This is a **user-space-fixable class**, on the dw-proton path. |
| **Residual Risk** | The faithful launcher path and later ACE stages remain untested. The `ACE-CORE` regression (see [14-ace-core-regression.md](14-ace-core-regression.md)) demonstrates that ACE can introduce new checks that are difficult to satisfy. |

#### Risk 2: The Linux fixes don't port to CrossOver's Wine

| Attribute | Detail |
|---|---|
| **Status** | ✅ **RESOLVED** — The DIY FOSS build path works |
| **Original Assessment** | The int3 hack is `#ifdef __x86_64__` (only an x86_64 build), and the em-backports/int3 patches target upstream/Proton Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts, the arm64 transition, or 64-bit-bottle-only CrossOver 27 could make the fix non-buildable on a *supported* CrossOver. |
| **Resolution** | The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. The build was successfully validated. |
| **Future Risk** | CrossOver is moving toward **native arm64** (dropping Rosetta ahead of ~macOS 28). On a native arm64 build, the int3 spoof would not compile. Pin to an x86_64 CrossOver base for the supported configuration. |

#### Risk 3: Build-toolchain unavailability

| Attribute | Detail |
|---|---|
| **Status** | ✅ **RESOLVED** — Alternative build path found |
| **Original Assessment** | `win32on64` requires CodeWeavers' patched clang/LLVM. The `gcenx/wine/cx-llvm` bottle was reported unavailable (GabLeRoux issue #51, May 2025), and LLVM/Clang sources may have been trimmed from CrossOver tarballs after v20.0.1. |
| **Resolution** | Discovered that **Endfield is 64-bit only** — `win32on64`/`cx-llvm` exist only to run 32-bit guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler blocker entirely. |

### 🟡 Medium Risks

#### Risk 4: Rosetta 2 timing / sync mismatch

| Attribute | Detail |
|---|---|
| **Status** | ⚠️ **PARTIALLY ADDRESSED** |
| **Detail** | ACE is explicitly **timing-sensitive**; the QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64. Under x86_64→arm64 translation, timing may diverge enough that ACE fails even with the kernel functions present. |
| **Mitigation** | The `NtDelayExecution` QPC patch was successfully ported and tested. MSync behavior under Rosetta was characterized in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md). |

#### Risk 5: macOS code-signing / hardened runtime

| Attribute | Detail |
|---|---|
| **Status** | ✅ **RESOLVED** — Verified recipe developed |
| **Detail** | Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, replacement dylibs not signed by Apple or the same Team ID won't load. |
| **Resolution** | A verified re-sealing recipe was developed and automated in `scripts/swap-into-crossover.sh`. The key insight: re-seal **only the outer bundle** ad-hoc, keeping nested CodeWeavers signatures intact. See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4). |

#### Risk 6: Graphics (downstream concern)

| Attribute | Detail |
|---|---|
| **Status** | ✅ **RESOLVED** — Working configuration identified |
| **Detail** | Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead. Even after ACE is satisfied the game might be unplayable. |
| **Resolution** | The optimal configuration was identified: **DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`** achieves ~120 FPS on Max settings on M4 Pro. See [graphics-performance.md](graphics-performance.md). |

### 🟢 Low Risks

#### Risk 7: Community adoption / maintenance

| Attribute | Detail |
|---|---|
| **Status** | ⚠️ **ONGOING** |
| **Detail** | The project depends on a specific CrossOver version (26.3) and Wine ABI. Future CrossOver releases may break the module swap. |
| **Mitigation** | The patcher app and build scripts are version-agnostic where possible. The [CONTRIBUTING.md](CONTRIBUTING.md) invites community testing on more chips/macOS versions. |

---

## Risk Mitigation Timeline

```python
Research Phase (Jul 2026)
├── M0: Environment inventory ───────────────── ✅ DONE
├── M1: Capture real failure signature ──────── ✅ DONE
│   └── Finding: Protector exception loop, not kernel wall
├── M2: Free user-space spoofs ──────────────── ✅ DONE (partial)
│   └── Finding: OS spoof already applied; not the blocker
├── M3: Linux baseline + patch bisect ───────── ✅ DONE (analysis only)
│   └── Finding: dw-proton patches span both stages
├── M4: Toolchain + swap pipeline proof ─────── ✅ DONE
│   └── Finding: 64-bit-only build works with stock toolchain
├── M5: Graphics payload integration ────────── ✅ DONE
│   └── Finding: DXMT + force-d3d11 = 120 FPS
├── M6: Port minimal patch subset ───────────── ✅ DONE
│   └── Finding: Game reaches login screen
├── M7: Graphics + timing tuning ────────────── ✅ DONE
│   └── Finding: Playable at 120 FPS on M4 Pro
│
Post-Implementation (Aug–Oct 2026)
├── ACE-CORE regression analysis ────────────── ✅ DONE
│   └── Finding: New driver requires kernel-bit spoof
├── lsass.exe stub port ─────────────────────── ✅ DONE
├── MDL/section-view fix ────────────────────── ✅ DONE
├── "Tace" bug check investigation ───────────── ⚠️ ONGOING
│   └── Finding: Cosmetic; gameplay unaffected
└── Launcher QtWebEngine crash ──────────────── ⚠️ UNRESOLVED
    └── Finding: Not ACE-related; workaround exists
```html

---

## The Implementation Roadmap

### Dependency Graph

```python
M0: Environment Inventory ─── Gates all subsequent work
│
├── M1: Real Failure Capture ⭐ ─── Kill gate: categorical force-quit → STOP
│   │
│   ├── M2: Free Spoofs ─── Narrows: env-detection vs kernel-API
│   │
│   ├── M3: Linux Bisect ─── Produces: minimal patch set
│   │
│   ├── M4: Pipeline Proof ─── Gate: build/swap/sign works
│   │   │
│   │   └── M6: Port Patches ⭐ ─── Gate: launches past crash
│   │       │
│   │       └── M7: Graphics/Tuning ─── Playable
│   │
│   └── M5: Graphics Payload ─── (deferred until after launch)
```bash

### Milestone Details

#### Milestone 0 — Environment Inventory

**Goal:** Establish exactly what you're working with before touching anything.

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64? (decides whether the int3 __x86_64__ hack is relevant)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# macOS + hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```html

**Record:** CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version.

> ✅ **Status:** Complete. Confirmed CrossOver 26.3.0 bundles Wine 11.0 (x86_64, runs under Rosetta 2 on Apple Silicon).

---

#### Milestone 1 — Capture the Real Failure Signature ⭐

**Goal:** Observe the actual failure on stock CrossOver before building anything.

**Procedure:** Use `scripts/01-capture-failure.sh` with appropriate debug channels.

```bash

# Full log (recommended for analysis)

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children --cx-app "$TARGET"

# Lightweight (errors only — cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh
```javascript

**Critical Finding:** CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. An exported `WINEDEBUG` environment variable never reaches Wine. Always use `CX_LOG` or `--debugmsg`.

**Result:** The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop** in `EndfieldBase.dll`, not a kernel-driver wall and not a missing `ntoskrnl` function. See [10-milestone-1-results.md](10-milestone-1-results.md).

**Decision Tree:**

| Observed Failure | Meaning | Action |
|---|---|---|
| `unimplemented function ntoskrnl.exe.X` | Fixable missing export | Port dw-proton em-backports |
| `unimplemented function msimg32.dll.AlphaBlend` | Co-occurring issue | Note it; may be separate |
| ACE force-quit with no abort | **Categorical** | **STOP — likely fatal** |
| Protector exception loop | User-space-fixable | Proceed with patches |

---

#### Milestone 2 — Free User-Space Spoofs

**Goal:** Isolate "environment detection" from "kernel-API surface" without any rebuild.

```bash

# Set Windows version for the bottle (via winecfg GUI or regedit)

# winecfg → Windows Version → Windows 11

# Hide Wine exports (per-bottle registry value)

wine reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-app:

wine reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f

# Retest and compare to Milestone 1 baseline

```json

**Result:** The bottle was already set to Windows 11 Pro. `HideWineExports` was tested but did not change the failure signature — confirming the blocker is the kernel-API/exception surface, not environment detection.

---

#### Milestone 3 — Linux Baseline + Patch Bisect

**Goal:** Prove the fix on the platform where it's known to work, and find the minimal load-bearing patch subset.

**Procedure:**

1. Install Endfield under prebuilt **dw-proton** on x86_64 Linux
2. Confirm it launches — establishes the known-good baseline
3. Bisect the patches in commit `b816be489`:

```bash

# Toggle the int3 hack off

unset PROTON_ENABLE_INT3_HACK

# Remove em-backports subsets incrementally

# Remove NtDelayExecution QPC patch

# Test after each change

```bash

**Result:** The dw-proton patches were confirmed to span **two stages**:
- **Stage 1:** The int3 `KiUser*Dispatcher` spoof targets the tpshell protector (`EndfieldBase.dll`)
- **Stage 2:** The `ntoskrnl` em-backports target the ACE kernel shim

This was a critical insight: the int3 spoof is a **stage-1 fix candidate** for our macOS blocker.

---

#### Milestone 4 — Toolchain + Swap + Sign Pipeline Proof

**Goal:** Validate the entire build → swap → sign → load pipeline with an **unmodified** Wine.

**Build Procedure:**

```bash

# One-shot build (deps → fetch → apply patches → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

**Key Discovery:** Endfield is **64-bit only** — `win32on64`/`cx-llvm` are not needed. A 64-bit-only Wine builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the custom compiler blocker.

**Swap + Sign:**

```bash

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Manual equivalent:

# 1. Copy CrossOver (must be 26.3) so the original stays intact

# 2. Swap the 3 patched modules

#
