# Risks & Roadmap

This page consolidates the **risk register**, the **implementation roadmap**, and the **open questions** that have shaped — and continue to shape — **Endfield_FineWine**. It is part of the [Project History](README.md) archive: it records how the project was de-risked, what could still go wrong, and where the work is heading.

> **Status at a glance:** the core goal is **achieved** — *Arknights: Endfield* runs on Apple Silicon macOS past the VMProtect/TenProtect protector and the ACE anti-cheat, rendering through D3DMetal/DXMT. The risks below are therefore a mix of **resolved historical risks** (kept as the record) and **live, forward-looking risks** — chiefly the anti-cheat's ongoing evolution and the platform's move away from Rosetta 2.

---

## How to read this page

- **Confidence** is tagged inline as `[confidence: high/medium/low]` where it matters.
- Risks are **ranked** by how likely they were to end the project, with a note on their **current status** (resolved / downgraded / live).
- The **roadmap** distinguishes *completed milestones* from the *forward plan* (the FineWine runtime, ARM64, Metal 4, ray tracing).
- Links point to the detailed engineering docs; this page is the synthesis, not the primary evidence.

---

## Part 1 — The Risk Register

The original research-phase risk register ([08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)) ranked the six risks most likely to kill the project first. Each is reproduced below with the outcome that later evidence delivered.

### Risk ranking and current status

| # | Risk | Severity | Current status |
|---|---|---|---|
| 1 | ACE runs a macOS check no user-space Wine patch can satisfy | Existential | **Downgraded** — the real blocker was a fixable protector fault, not a categorical force-quit |
| 2 | The Linux (dw-proton) fixes don't port to CrossOver's Wine | High | **Resolved** — the x86_64-under-Rosetta build satisfies the `#ifdef __x86_64__` guard |
| 3 | Build-toolchain unavailability (patched Clang/LLVM) | High | **Resolved** — a 64-bit-only build needs only the standard toolchain |
| 4 | Rosetta 2 timing / sync mismatch (QPC busy-wait × MSync) | Medium | **Partially live** — playable, but timing remains a tuning concern |
| 5 | macOS code-signing / hardened runtime / library validation | Medium | **Resolved** — outer-bundle ad-hoc re-seal verified end-to-end |
| 6 | Graphics (D3DMetal/DXMT/DXVK) | Low | **Downstream** — matters only after launch; largely solved |

---

### Risk 1 — "ACE runs a check no user-space patch can satisfy" `[downgraded]`

This was the **existential risk**: the live ACE build might hard-require kernel-driver telemetry or fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and refuse to run — with no user-space remedy.

**Why it was downgraded.** Milestone 1 captured the *actual* failure on stock CrossOver ([10-milestone-1-results.md](10-milestone-1-results.md)). It was **not** a categorical force-quit and **not** a missing-function abort — it was an **exception-dispatch loop in `EndfieldBase.dll`'s VMProtect/TenProtect anti-tamper** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE even loaded. That is a **user-space-fixable class** of problem, on the dw-proton path.

**Why it is not fully eliminated.** The existential risk resurfaces in a new form with each ACE update. The late-2026 `ACE-CORE*.sys` regression ([14-ace-core-regression.md](14-ace-core-regression.md)) introduced a *deliberate* `KeBugCheckEx` wall — a structurally different, harder problem than a missing export. It was solved, but it demonstrates that ACE can always add another check. See [Part 3 — Live risks](#live-risks).

---

### Risk 2 — "The Linux fixes don't port to CrossOver's Wine" `[resolved]`

The dw-proton int3 dispatcher spoof is guarded by `#ifdef __x86_64__`, and the em-backports target Proton's Wine, not CrossOver's `winecx` + `win32on64` fork. Rebase conflicts or a native-arm64 base could have made the fix non-buildable.

**Why it resolved.** The DIY build produces an **x86_64 Wine under Rosetta 2** ([04-building-crossover-wine.md](04-building-crossover-wine.md)) — exactly where the `#ifdef __x86_64__` hack compiles. The 17 `ntoskrnl.exe` em-backports, the `KiUser*Dispatcher` int3 spoof, and the `NtDelayExecution` QPC patch all ported and are load-bearing ([13-working-solution.md](13-working-solution.md)).

**Residual concern.** This is a *future-facing* risk: CrossOver is moving to native arm64, where the int3 spoof would compile out entirely. See [Part 3](#live-risks).

---

### Risk 3 — "Build-toolchain unavailability" `[resolved]`

`win32on64` historically required CodeWeavers' patched Clang/LLVM, and the `gcenx/wine/cx-llvm` Homebrew bottle was reported unavailable.

**Why it resolved.** *Endfield* is **64-bit only**, so a **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew Clang + `mingw-w64`) — sidestepping the custom compiler entirely. The build → swap → sign → load pipeline was validated with an unmodified Wine first (Milestone 4), so any later failure was attributable to the patches, not the plumbing.

---

### Risk 4 — "Rosetta 2 timing / sync mismatch" `[partially live]`

ACE is explicitly **timing-sensitive**. The QPC busy-wait `NtDelayExecution` reimplementation and MSync were validated only on Linux x86_64; under x86_64→arm64 translation, timing could diverge enough that ACE fails even with the kernel functions present.

**Current state.** The game is playable, so the timing path holds in practice. But timing remains a tuning concern — for example, the Gryphline launcher's Chromium renderer crash ([15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)) and intermittent launcher flakiness have been linked to the Rosetta/ACE timing path interacting with MSync. Disabling MSync (`MSYNC=0`) is a documented mitigation.

---

### Risk 5 — "macOS code-signing / hardened runtime / library validation" `[resolved]`

Editing binaries inside a signed `.app` invalidates the bundle seal, and Apple Silicon requires at least an ad-hoc signature on every Mach-O.

**Why it resolved.** The verified recipe ([05-swapping-into-crossover.md](05-swapping-into-crossover.md)) re-seals **only the outer bundle** ad-hoc while preserving CodeWeavers' nested Developer ID signatures and entitlements:

```bash
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app   # must pass before first launch
```bash

The key lesson: **strip-the-seal fails** once a copy carries a `com.apple.provenance` xattr (every binary inside gets SIGKILLed, exit 137); **re-seal the outer bundle** works either way.

---

### Risk 6 — "Graphics" `[downstream / largely solved]`

Even after ACE is satisfied, the game might be unplayable due to graphics-translation overhead. This never threatened the *launch* goal, only playability.

**Current state.** DXMT + `-force-d3d11` delivers ~120 FPS on Max settings on an M4 Pro; D3DMetal and Vulkan (via patched MoltenVK) are viable alternatives. See [graphics-performance.md](graphics-performance.md) and [performance.md](performance.md).

---

### Contradictions between sources (resolved during research)

The research phase surfaced several contradictions that had to be settled before relying on either side ([08](08-risks-unknowns-open-questions.md)):

| Contradiction | Resolution |
|---|---|
| How (or whether) dw-proton hides Wine from ACE | **Resolved** — its only detection-evasion patch (a wintrust signature bypass) was removed and was macOS-irrelevant (`winex11.drv`, not `winemac.drv`) |
| Is `ntoskrnl.exe` actually the Endfield blocker? | **Resolved** — the first blocker was the protector fault; ntoskrnl em-backports matter at the later ACE stage |
| "D3DMetal is the only D3D12 path" | **Refuted** — `vkd3d` also does D3D12→Vulkan→MoltenVK; Endfield defaults to Vulkan anyway |
| "ACE tolerates Wine via a Steam Deck allowlist" | **Unverifiable** — do not build a strategy around it |
| Architectural direction (x86_64 vs arm64) | **Live tension** — the fix needs x86_64, the platform is moving to arm64 (see Part 3) |
| Patch layout drift in dw-proton | **Resolved** — `patches/wine/` was deleted; patches now live in the `wine-dwproton` submodule fork |

---

## Part 2 — The Roadmap (completed)

The implementation roadmap ([09-implementation-roadmap.md](09-implementation-roadmap.md)) was an **ordered, de-risking plan** where each milestone was a *gate* producing evidence to decide whether the next (more expensive) milestone was worth starting.

### Milestone outcomes

| Milestone | Purpose | Outcome |
|---|---|---|
| **0 — Environment inventory** | Record CrossOver/Wine version, arch, macOS | ✅ Done (M3, macOS 26.5, CrossOver 26.3 + 27-Preview, x86_64/Rosetta) |
| **1 — Capture the real failure** ⭐ | Observe the actual blocker before building | ✅ Done — protector exception loop, not a kernel wall ([10](10-milestone-1-results.md)) |
| **2 — Free user-space spoofs** | Isolate env-detection from kernel-API surface | Superseded — OS spoof already applied (bottle = Windows 11) |
| **3 — Linux baseline + patch bisect** | Find the minimal load-bearing patch set | Superseded — no Linux box; patches identified from source |
| **4 — Toolchain + swap + sign pipeline** | Validate build→swap→sign→load with *unmodified* Wine | ✅ Done — 64-bit-only build, standard toolchain |
| **5 — Graphics payload** | Integrate GPTK/D3DMetal if needed | Deferred, then handled via `swap-into-crossover.sh` |
| **6 — Port the minimal patch subset** ⭐ | First real integration | ✅ Done — the two Rosetta fixes + dw-proton set ([13](13-working-solution.md)) |
| **7 — Graphics + timing tuning** | Make it playable | ✅ Done — DXMT + `-force-d3d11`, ~120 FPS |

### The two-stage model that emerged

The single most useful mental model from the research phase ([11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)):

```bash
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES
           └─ macOS:  FAILED — fixed by the 0F 1F NOP-skip (Rosetta Fix 1)

STAGE 2 — ACE init (kernel shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine → fixed by dw-proton b816be489
           └─ macOS:  fixed by the mov cr3 → PRIV_INSTRUCTION fix (Rosetta Fix 2)
                      - the dw-proton em-backports port
```text

### The two novel discoveries

The parts nobody had solved — both **Rosetta 2 signal-handling bugs**, fixed in `dlls/ntdll/unix/signal_x86_64.c` ([13](13-working-solution.md), [technical.md](technical.md)):

1. **Rosetta faults on a plain multi-byte NOP (`0F 1F`).** VMProtect emits these pervasively; Rosetta raises an illegal-instruction fault.
