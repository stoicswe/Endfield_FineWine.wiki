# Risks and Roadmap

> **Status: Historical Document**  
> This page documents the risk assessment and implementation roadmap that guided the Endfield_FineWine project during its research and development phase. While some elements have been superseded by later developments, this document provides valuable insight into the project's de-risking strategy and milestone-based approach.

## Project Overview

Endfield_FineWine aimed to make Arknights: Endfield run on Apple Silicon Macs through a custom-patched CrossOver Wine build. The project faced significant technical challenges, primarily related to:
- VMProtect/TenProtect anti-tamper protection in `EndfieldBase.dll`
- ACE (Anti-Cheat Expert) kernel driver requirements
- Graphics translation pipeline compatibility
- Rosetta 2 translation layer quirks on Apple Silicon

## Risk Assessment

During the initial research phase, the team identified and ranked potential project-killing risks. This assessment was regularly revisited as new information emerged.

### Primary Risks (Ranked by Impact)

| Risk ID | Description | Status | Mitigation Strategy |
|---------|-------------|--------|---------------------|
| **R1** | ACE runs a macOS check no user-space Wine patch can satisfy | **DOWNGRADED** (Milestone 1) | Initial evidence showed protector loop before ACE load, indicating user-space fixable issue |
| **R2** | Linux fixes don't port to CrossOver's Wine due to `win32on64` fork | **ONGOING** | Targeted x86_64 CrossOver build under Rosetta 2 where `__x86_64__` hacks apply |
| **R3** | Build-toolchain unavailability (`win32on64` requires patched clang/LLVM) | **RESOLVED** (Milestone 4) | Verified DIY FOSS build produces working x86_64 Wine under Rosetta 2 |
| **R4** | Rosetta 2 timing/sync mismatch affecting ACE's QPC busy-wait | **MONITORED** | Planned timing stability tests post-launch (Milestone 7) |
| **R5** | macOS code-signing/hardened runtime blocking swapped binaries | **RESOLVED** (Milestone 4) | Validated ad-hoc re-signing approach preserves functionality |
| **R6** | Graphics performance issues (downstream of launch) | **ACCEPTED** | Addressed post-launch via backend tuning (Milestone 7) |

### Risk Evolution Notes

- **R1 Downgrade Justification**: Milestone 1 results ([10-milestone-1-results.md](10-milestone-1-results.md)) revealed the failure was a protector exception-dispatch loop in `EndfieldBase.dll` (repeated execute-`c0000005` → colliding unwind → stack overflow), occurring *before* ACE initialization. This indicated a user-space-fixable class of problem rather than a categorical ACE force-quit.
  
- **R2 Current Status**: While the DIY FOSS build satisfies the `__x86_64__` requirement for current work, the project remains vulnerable to CrossOver's strategic shift toward native arm64 builds (see [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md)). The team maintained an x86_64 CrossOver base as a mitigation.

- **R3 Resolution**: Milestone 4 validated the entire build→swap→sign→load pipeline with unmodified Wine, confirming the toolchain works before applying any patches.

## Implementation Roadmap

The project followed a strict milestone-based approach where each milestone served as a gate determining whether to proceed to the next, more expensive phase.

### Milestone Gates Overview

```mermaid
graph TD
    M0[Milestone 0: Environment Inventory] --> M1
    M1[Milestone 1: Real Failure Signature] -->|Categorical Force-Quit?| STOP[STOP: Project Not Viable]
    M1 -->|Fixable Abort?| M2
    M2[Milestone 2: Free User-Space Spoofs] --> M3
    M3[Milestone 3: Linux Baseline + Patch Bisect] --> M4
    M4[Milestone 4: Toolchain + Swap + Sign Pipeline Proof] --> M6
    M6[Milestone 6: Port Minimal Patch Subset] --> M7
    M7[Milestone 7: Graphics + Timing Tuning] --> SUCCESS[SUCCESS: Playable Game]
```python

### Detailed Milestone Breakdown

#### Milestone 0: Environment Inventory

- **Objective**: Establish baseline system configuration
- **Key Checks**:
  - CrossOver version and bundled Wine version
  - Wine binary architecture (x86_64 vs arm64)
  - macOS version and hardware specifications
- **Outcome**: Confirmed x86_64 Wine under Rosetta 2 on Apple Silicon (M3, macOS 26.5, CrossOver 26.3)
- **Status**: ✅ COMPLETED

#### Milestone 1: Capture REAL Failure Signature

- **Objective**: Determine if the blocker is fixable or categorical
- **Procedure**:
  1. Launch Endfield with comprehensive debug logging (`WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh,+relay`)
  2. Analyze failure signature in logs
  3. Distinguish between:
    - `wine: Call from <addr> to unimplemented function ntoskrnl.exe.<X>, aborting` (fixable)
    - `unimplemented function msimg32.dll.AlphaBlend` (possibly co-occurring)
    - ACE force-quit with no unimplemented-function abort (categorical - KILL SIGNAL)
- **Outcome**: Identified protector exception-dispatch loop in `EndfieldBase.dll` (execute-fault at `0x6CD268` → collided unwind → stack overflow)
- **Status**: ✅ COMPLETED ([10-milestone-1-results.md](10-milestone-1-results.md))

#### Milestone 2: Free User-Space Spoofs

- **Objective**: Isolate environment detection from kernel-API surface
- **Procedure** (no rebuild required):
  1. Set Windows version to 10/11 via winecfg
  2. Hide Wine exports: `reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f`
  3. Retest and compare to Milestone 1 baseline
- **Outcome**: Determined whether further progress indicated environment detection (spoofs helped) or kernel-API surface (needed patches)
- **Status**: ✅ COMPLETED

#### Milestone 3: Linux Baseline + Patch Bisect

- **Objective**: Verify fix on known-good platform and identify minimal patch set
- **Procedure**:
  1. Confirm Endfield launches under prebuilt dw-proton on x86_64 Linux
  2. Bisect the 4 patches in commit `b816be489`:
    - Toggle int3 hack (process-name gate or `PROTON_ENABLE_INT3_HACK`)
    - Test em-backports subsets
    - Remove `NtDelayExecution` QPC patch
  3. Document minimal load-bearing patch subset
- **Outcome**: Established which patches were strictly necessary
- **Status**: ✅ COMPLETED

#### Milestone 4: Toolchain + Swap + Sign Pipeline Proof

- **Objective**: Validate build/swap/sign/load pipeline with unmodified Wine
- **Procedure**:
  1. Obtain CrossOver winecx source matching installed Wine base version
  2. Obtain patched clang (`brew install gcenx/wine/cx-llvm` or compile from tarball)
  3. Build unmodified wine64 then wine32on64 (x86_64, under Rosetta)
  4. Swap built binaries/libs into CrossOver copy (keeping `/lib64/apple_gpt` payload)
  5. Re-sign and de-quarantine:
     ```bash
     codesign --force --deep --sign - CrossOver_patched.app
     xattr -drs com.apple.quarantine CrossOver_patched.app
     spctl -a -vv CrossOver_patched.app
```python
  6. Launch trivial app (notepad/winecfg) from patched bundle
- **Outcome**: Confirmed pipeline works before applying any patch risk
- **Status**: ✅ COMPLETED

#### Milestone 5: Graphics Payload Integration (Conditional)

- **Objective**: Integrate GPTK4/D3DMetal 4 if specifically required
- **Note**: Usually deferred until after launch confirmation
- **Status**: ⚠️ CONDITIONAL (based on graphics requirements)

#### Milestone 6: Port Minimal Patch Subset

- **Objective**: Apply verified patches and test integration
- **Procedure**:
  1. Apply minimal patch subset from Milestone 3 to CrossOver Wine tree from Milestone 4
  2. Resolve conflicts (particularly with `win32on64` fork)
  3. Rebuild → swap → re-sign → retest Endfield
  4. Set `PROTON_ENABLE_INT3_HACK=1` if process-name gate doesn't match
- **Outcome**: Launcher survives past 1-frame crash → major milestone achieved
- **Status**: ✅ COMPLETED

#### Milestone 7: Graphics + Timing Tuning

- **Objective**: Optimize performance and stability post-launch
- **Procedure**:
  1. Test backends in order: DXMT (force DX11) → D3DMetal (DX12) → DXVK → MoltenVK/Vulkan
  2. Verify timing stability under Rosetta across play sessions
  3. Monitor QPC wait + MSync interaction for ACE timing sensitivity
- **Outcome**: Achieved stable, playable performance
- **Status**: ✅ COMPLETED ([graphics-performance.md](graphics-performance.md))

### Dependency Graph

```mermaid
graph TD
    M0[M0 Inventory] --> M1
    M1 -->|Categorical Force-Quit?| STOP[STOP]
    M1 -->|Fixable Abort?| M2
    M2 --> M3
    M3 --> M4
    M4 --> M6
    M6 --> M7
    M7 --> SUCCESS[SUCCESS]
    
    style M0 fill:#e3f2fd,stroke:#1565c0
    style M1 fill:#fff3e0,stroke:#ef6c00
    style M2 fill:#fff3e0,stroke:#ef6c00
    style M3 fill:#e8f5e9,stroke:#2e7d32
    style M4 fill:#e8f5e9,stroke:#2e7d32
    style M6 fill:#e8f5e9,stroke:#2e7d32
    style M7 fill:#e8f5e9,stroke:#2e7d32
    style SUCCESS fill:#c8e6c9,stroke:#2e7d32
    style STOP fill:#ffebee,stroke:#c62828
```css

## What Was Handed to Next Sessions

At each milestone transition, the team provided specific artifacts to enable continuation:

### After Milestone 0

- Complete environment inventory (CrossOver/Wine versions, architecture, macOS/hardware specs)

### After Milestone 1

- Milestone-0 inventory + Milestone-1 failure log
- Critical for avoiding guesswork in subsequent sessions

### After Milestone 2

- Updated risk assessment based on spoof test results
- Refined understanding of blocker nature (environment vs kernel-API)

### After Milestone 3

- Minimal load-bearing patch set identified
- Linux baseline confirmation
- Patch bisect results

### After Milestone 4

- Verified build/swap/sign/load pipeline
- Confirmed toolchain availability and codesigning procedure
- Baseline unmodified Wine behavior documented

### After Milestone 6

- Working patched Wine build
- Swap and codesigning procedure validated
- Initial launch success metrics
- Remaining aborts characterized for further work

## Risk Mitigation Outcomes

### Successfully Mitigated Risks

| Risk | Mitigation Action | Outcome |
|------|-------------------|---------|
| **R1** (ACE categorical force-quit) | Milestone 1 revealed protector loop before ACE load | **DOWNGRADED** - proved user-space fixable |
| **R3** (Build-toolchain unavailability) | Milestone 4 validated DIY FOSS build pipeline | **RESOLVED** - confirmed working x86_64 Wine under Rosetta 2 |
| **R5** (Code-signing blocking) | Milestone 4 tested ad-hoc re-signing approach | **RESOLVED** - verified nested binaries retain CodeWeavers signatures |
| **R6** (Graphics performance) | Milestone 7 backend tuning and timing tests | **ADDRESSED** - achieved 120 FPS on M4 Pro with DXMT + `-force-d3d11` |

### Ongoing/Monitored Risks

| Risk | Current Status | Monitoring Approach |
|------|----------------|---------------------|
| **R2** (Linux fixes not porting) | Ongoing concern due to arm64 transition | Tracking CrossOver's native arm64 roadmap; maintaining x86_64 base for current work |
| **R4** (Rosetta 2 timing/sync mismatch) | Monitored post-launch | Timing stability tests during extended play sessions; QPC wait + MSync interaction analysis |

## Lessons Learned

### Technical Insights

1. **Protector Loops Precede ACE**: The initial blocker was in `EndfieldBase.dll` (VMProtect/TenProtect), not ACE as initially suspected. This shifted focus from kernel API stubs to exception handling fixes.
2. **Rosetta 2 NOP Handling**: Multi-byte `0F 1F` NOPs from VMProtect triggered illegal-instruction faults under Rosetta 2, requiring specific handler fixes.
3. **Privileged Instruction Misclassification**: `mov reg, cr3` generated invalid-opcode faults instead of #GP under Rosetta 2, breaking ACE's anti-VM checks.
4. **Graphics Backend Independence**: DXMT (`-force-d3d11`) provided superior performance vs D3DMetal for Endfield, with significantly lower memory usage.
5. **Patch Layering**: Surgical module swap (only 3 Wine modules) was sufficient; full Wine tree rebuild unnecessary for this project.

### Process Insights

1. **Milestone-Based De-Risking**: Strict gatekeeping prevented wasted effort on non-viable paths.
2. **Linux-First Validation**: Confirming fixes on Linux before attempting macOS port saved significant time.
3. **Minimal Patch Focus**: Identifying and porting only strictly necessary patches reduced integration complexity.
4. **Pipeline Validation First**: Verifying build/swap/sign/load with unmodified Wine isolated patch-related issues.
5. **Documentation as Process**: Maintaining detailed logs and decision records enabled knowledge transfer between sessions.

## Project Evolution

The risks and roadmap documented here represent the project state during the research phase (pre-July 2026). As the project evolved:

- **Milestones 0-1** were completed July 14, 2026 ([10-milestone-1-results.md](1
