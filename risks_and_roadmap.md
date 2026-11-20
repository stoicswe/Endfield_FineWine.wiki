# Risks and Roadmap

> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon
> **Status:** ✅ Working (as of 2026-09-23) — verified on M4 Pro, M3, and base M4
> **Last Updated:** 2026-11-18

---

## Table of Contents

1. [Current Status](#current-status)
2. [Risk Register](#risk-register)
3. [Implementation Roadmap](#implementation-roadmap)
4. [Decision Framework](#decision-framework)
5. [Open Questions](#open-questions)
6. [Mitigation Strategies](#mitigation-strategies)

---

## Current Status

**Arknights: Endfield runs on Apple Silicon macOS** through a custom-patched CrossOver Wine build. The game passes the VMProtect/TenProtect protector, the ACE anti-cheat, and renders through Apple's D3DMetal to the login screen.

| Component | Status | Notes |
|---|---|---|
| VMProtect/TenProtect protector | ✅ Passed | Fixed via Rosetta 2 NOP-skip (`0F 1F`) |
| ACE anti-cheat | ✅ Passed | Fixed via privileged-instruction classification fix |
| Unity engine | ✅ Loads | IL2CPP, not Unreal Engine 5 |
| Graphics (D3DMetal) | ✅ Renders | DX11 mode recommended |
| Login screen | ✅ Reached | Playable to account login |
| ACE-CORE kernel drivers | ⚠️ Cosmetic bugcheck | `KeBugCheckEx 0x65636154` ("Tace") — gameplay unaffected |
| Gryphline launcher (QtWebEngine) | ❌ Unresolved | Chromium renderer crash (`0xe0000008`) under Wine |

**Reference machine:** Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3.0

---

## Risk Register

Risks are ranked by likelihood of impacting the project, with status updates from the implementation work.

### 🔴 Risk 1: ACE runs a macOS check no user-space Wine patch can satisfy

**Status:** ⬇️ **DOWNGRADED** (from existential to manageable)

**Description:** ACE (Anti-Cheat Expert) may perform environment checks that cannot be satisfied by user-space Wine patches alone. This was the original existential risk.

**Evidence:**
- The actual failure captured on stock CrossOver was **not** a categorical ACE force-quit
- The blocker was a VMProtect/TenProtect exception-dispatch loop in `EndfieldBase.dll` — a user-space-fixable class
- The Rosetta 2 NOP-skip fix cleared the protector, and ACE fully loads
- The remaining ACE-CORE kernel driver bugcheck (`0x65636154`) is cosmetic — gameplay continues

**Mitigation:**
- The two Rosetta signal fixes (`0F 1F` NOP-skip + privileged-instruction classification) address the macOS-specific exception handling gaps
- The dw-proton int3-stub `KiUser*Dispatcher` spoof handles the ACE dispatcher probe
- The `ntoskrnl.exe` em-backports satisfy ACE's kernel API requirements

**Residual risk:** Medium. If ACE adds new checks in future game updates, further patches may be needed. The `ace-core/` patch series demonstrates this is an ongoing cat-and-mouse game.

---

### 🟡 Risk 2: The Linux fixes don't port to CrossOver's Wine

**Status:** ✅ **RESOLVED**

**Description:** The dw-proton patches were written for Proton's Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts were expected.

**Resolution:**
- The int3 hack is `#ifdef __x86_64__` — satisfied by the x86_64 CrossOver build under Rosetta 2
- The em-backports are portable C and apply cleanly
- The `NtDelayExecution` QPC patch is portable
- All 24 patches apply cleanly to CrossOver 26.3's Wine 11.0

---

### 🟡 Risk 3: Build-toolchain unavailability

**Status:** ✅ **RESOLVED**

**Description:** Building `win32on64` requires CodeWeavers' patched clang/LLVM, which was reported unavailable.

**Resolution:**
- Endfield is 64-bit only — `win32on64` is not needed
- A 64-bit-only Wine builds with the standard toolchain (Apple/Homebrew clang + `mingw-w64`)
- The `scripts/build-wine.sh` script handles deps → fetch → apply → configure → build

---

### 🟡 Risk 4: Rosetta 2 timing / sync mismatch

**Status:** ⚠️ **MANAGED**

**Description:** ACE is timing-sensitive. The QPC busy-wait and MSync were validated on Linux x86_64, but Rosetta 2 translation could perturb timing.

**Mitigation:**
- MSync is the default for new prefixes (23× faster mutex/semaphore operations)
- The `NtDelayExecution` QPC reimplementation uses high-resolution timing
- Performance measurements show the game runs at 120 FPS on M4 Pro with DXMT

**Residual risk:** Low. Timing issues would manifest as intermittent ACE failures, which have not been observed in testing.

---

### 🟡 Risk 5: macOS code-signing / hardened runtime

**Status:** ✅ **RESOLVED**

**Description:** Swapped or re-signed Wine binaries might not load under macOS hardened runtime.

**Resolution:**
- The verified recipe re-seals only the outer bundle with ad-hoc signature
- Nested binaries keep CodeWeavers' Developer ID signatures
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`
- The swap script automates: `codesign --force --sign - --preserve-metadata=entitlements`

---

### 🟢 Risk 6: Graphics (lowest priority)

**Status:** ✅ **MANAGED**

**Description:** Endfield defaults to Vulkan; D3DMetal's DX12 path has high CPU sync overhead.

**Resolution:**
- DirectX 11 is the recommended renderer (most-tested)
- DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` gives 120 FPS on M4 Pro
- GPTK4 (D3DMetal 4) is available as an optional upgrade
- Vulkan works through the patched MoltenVK 1.4.2

---

### 🔵 Risk 7: CrossOver ARM (experimental)

**Status:** 🔄 **IN PROGRESS**

**Description:** Native arm64 CrossOver (without Rosetta 2) is the future direction but loses the int3 spoof (`#ifdef __x86_64__`).

**Current state:**
- CrossOver ARM preview 20261111 (Wine 11.21) — game loads into the world on Vulkan
- ACE's kernel drivers don't load on ARM (structural limitation)
- The ARM64EC `RtlWalkFrameChain` frame-walk bug is fixed
- The ntdll logo-freeze is fixed

**Verdict:** Experimental only. The x64-under-Rosetta path remains the supported configuration.

---

### 🔵 Risk 8: The Gryphline launcher crash

**Status:** ❌ **UNRESOLVED**

**Description:** The Gryphline launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes under Wine with `0xe0000008` (OOM).

**Findings:**
- Instrumented Wine syscalls show **no failing call** — the OOM is decided inside Chromium
- It is flaky: sometimes the renderer prints the fatal code, other times it dies silently
- The launcher runs fine through the direct `wine` command path

**Workaround:** Start `Launcher.exe` through `wine --bottle ... --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`

---

## Implementation Roadmap

### Completed Milestones

| Milestone | Description | Status |
|---|---|---|
| M0 | Environment inventory | ✅ Done |
| M1 | Capture the real failure signature | ✅ Done — protector loop identified |
| M1b | Launcher path confirmation | ✅ Done — same failure, launcher runs fine |
| M2 | Free user-space spoofs | ✅ Done — Windows 11 Pro spoof applied |
| M3 | Linux baseline + patch bisect | ✅ Done — dw-proton patches identified |
| M4 | Toolchain + swap + sign pipeline | ✅ Done — build/swap/sign works |
| M5 | Graphics payload integration | ✅ Done — GPTK4 optional |
| M6 | Port the minimal patch subset | ✅ Done — 8 files, ~394 lines |
| M7 | Graphics + timing tuning | ✅ Done — DXMT + D3DMetal configured |

### Current Priorities

#### 1. ACE-CORE "Tace" bugcheck (cosmetic)

- **Status:** Kernel drivers raise `KeBugCheckEx 0x65636154` ~1s after init
- **Impact:** None on gameplay — user-mode ACE path runs in its own process
- **Investigation:** Every Wine-deliverable kernel callback family has been tested; none signals the watchdog
- **Next step:** Accept as cosmetic, or coordinate with upstream

#### 2. Gryphline launcher crash (blocker for launcher-based play)

- **Status:** Unresolved
- **Workaround:** Direct `wine` command path works
- **Investigation needed:** Whether a working GPU path for Chromium under Wine would hide the bug

#### 3. CrossOver ARM support (experimental)

- **Status:** Ported; game loads into the world on Vulkan
- **Open issues:** ACE drivers don't load, DXMT stalls more than Vulkan
- **Next steps:** Test with MSync off, Vulkan renderer

#### 4. Memory optimization for 16 GB Macs

- **Status:** Addressed via FEX lookup table fixes and Wine ARM64EC code map
- **Result:** Endfield footprint reduced from 40 GB to 15.7 GB
- **Further work:** Option A (commit emulator memory as used) and Option B (zero pages) are available

---

### Future Roadmap Items

| Priority | Item | Effort | Depends On |
|---|---|---|---|
| High | Upstream the two Rosetta signal fixes to CodeWeavers | Medium | Bug 45083 reference |
| High | Distributable CXPatcher-style overlay for the patched modules | Medium | Module packaging |
| Medium | Add `PsGetProcessExitStatus` em-backport stub | Low | Trivial follow-up |
| Medium | Play-test past login (combat/rendering stability) | Low | Game access |
| Medium | Metal 4 backend in DXMT | 4-8 weeks | DXMT internals; macOS 26 |
| Low | Metal 4 backend in MoltenVK | 3-6 months | Best done upstream |
| Low | Direct3D 12 ray tracing in vkd3d | Months | MoltenVK ray tracing extensions |

---

## Decision Framework

### Go / No-Go Gates

The project used a staged decision framework during the research phase:

```python
M0 inventory ─┐
M1 real failure ⭐ ── (kill gate: categorical force-quit → STOP)
M2 free spoofs ──── narrows: env-detection vs kernel-API
M3 linux bisect ─── produces: minimal patch set
                          │
M4 pipeline proof ─── (gate: build/swap/sign works)
                          │
M6 port patches ⭐ ─── (gate: launches past 1-frame crash)
                          │
M7 graphics/timing ── playable
```python

### Kill Criteria (historical)

- If M1 showed ACE force-quitting categorically with no fixable abort → project likely dead end
- If M3 showed the fix depends on `#ifdef __x86_64__` int3 hack AND only viable CrossOver base is native-arm64 → dead end

**Both kill criteria were avoided:** M1 showed a fixable protector loop, and M4 proved the x86_64 build path works.

---

## Open Questions

### Technical

1. **Does the ACE-CORE "Tace" bugcheck matter for anti-cheat integrity?**
  - Currently cosmetic — gameplay continues
  - But the kernel component is not actually running
  - Any check that later requires a live CORE driver would fail

2. **Will future game updates break the current patches?**
  - The ACE-CORE regression (Oct 2026) demonstrates this is an ongoing concern
  - The `ace-core/` patch series shows the pattern: capture → instrument → identify → spoof

3. **Can the Gryphline launcher crash be fixed?**
  - No Wine-level failing call identified
  - Possibly needs a working GPU path for Chromium under Wine
  - Unresolved after extensive investigation

4. **What is the minimum macOS version for the patched build?**
  - Tested on macOS 26.5 and 27.0
  - CrossOver 26.3 requires macOS 15 (Sequoia) or newer

### Strategic

5. **Should we upstream the Rosetta signal fixes?**
  - They fix a general class of protected games on Apple Silicon
  - Worth reporting to CodeWeavers (WineHQ bug 45083 is the reference)
  - Would benefit the entire CrossOver-on-Apple-Silicon ecosystem

6. **Is the x86_64-under-Rosetta path sustainable?**
  - CodeWeavers is moving toward native arm64 (dropping Rosetta ahead of macOS 28)
  - CrossOver 27 retires 32-bit bottles and Intel Macs
  - The int3 hack only compiles in x86_64 builds
  - **Recommendation:** Pin to x86_64 CrossOver base for now; monitor arm64 development

---

## Mitigation Strategies

### For Game Updates

1. **Always patch first, then create the bottle**
  - CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it
  - A bottle or launcher made in the stock app keeps opening the stock CrossOver

2. **Re-select DirectX 11 after updates**
  - Game updates can reset the renderer back to DirectX 12 → white screen
  - Use the launcher's "Launch with DirectX 11" dropdown

3. **Keep the patched app's modules in sync**
  - Re-run `./scripts/swap-into-crossover.sh` after rebuilding
  - The script re-seals the bundle and verifies the signature

### For Performance

1. **Use DXMT + `-force-d3d11`**
  - 120 FPS on M4 Pro with Max settings
  - About 50% less RAM than D3DMetal

2. **Enable MSync**
  - 23× faster mutex/semaphore operations
  - Default for new prefixes

3. **Close background apps**
  - Browsers, Discord, AI assistants consume memory
  - On 16 GB Macs, this is the single most effective action

### For Troubleshooting

1. **"CrossOver_Endfield_Patch is damaged and can't be opened"**
  - Re-run `./scripts/swap-into-crossover.sh` to re-seal
  - Click **Cancel** (not *Move to Trash*) on the dialog

2. **ACE "driver error 13" comes back**
  - Verify the swap paths
  - Ensure you launched the *patched* app

3. **White screen after game update**
  - Re-select DirectX 11 in the launcher
  - Do NOT overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (error 1114)

4. **Launcher window closes immediately**
  - Use the direct `wine` command path
  - This is the known QtWebEngine crash workaround

---

## Related Documentation

| Document | Topic |
|---|---|
| [13-working-solution.md](13-working-solution.md) | The complete working solution |
| [14-ace-core-regression.md](14-ace-core-regression.md) | ACE-CORE regression analysis |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Detailed risk register |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Original implementation roadmap |
| [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) | Gryphline launcher crash |
| [19-arm-wine-11.21.md](19-arm-wine-11.21.md) | CrossOver ARM status |
| [installation.md](installation.md) | Setup and deployment guide |
| [troubleshooting.md](troubleshooting
