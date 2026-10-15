# Spoofing and Detection — Engineering Reference

> **Source area:** `spoofing-detection` (research + adversarial verify). Overall reliability: **high**.  
>  
> This document details the spoofing and detection mechanisms relevant to Arknights: Endfield's ACE (Anti-Cheat Expert) anti-cheat system when running under the patched CrossOver Wine build. It covers both the detection surfaces that ACE could potentially exploit and the spoofing techniques employed by Endfield_FineWine to avoid detection.  
>  
> **Important:** Spoofing techniques alone are insufficient to run Endfield; they must be combined with the core anti-cheat patches (Rosetta 2 fixes and dw-proton ports) to achieve a working configuration. See [13-working-solution.md](13-working-solution.md) for the complete solution.

## Overview

ACE employs multiple detection layers to identify and block execution in non-Windows environments (including Wine/CrossOver). These layers fall into two primary categories:

1. **Rosetta 2-specific detection surfaces** – artifacts of running x86_64 code under Apple's Rosetta 2 translation layer on Apple Silicon
2. **Wine environment fingerprints** – telltale signs of Wine's implementation that differ from native Windows

Endfield_FineWine addresses these through a combination of:
- Core patches that fix compatibility issues (Rosetta 2 signal handling, ntoskrnl.exe backports, etc.)
- Spoofing techniques that minimize ACE's ability to detect the non-native environment
- Configuration adjustments that present a more Windows-like environment

While spoofing alone cannot bypass ACE (as it does not patch the missing kernel API surface), it reduces the likelihood of early detection and complements the core patches.

## 1. Rosetta 2 Detection Surface

When x86_64 code (including Wine and Endfield's protected modules) runs under Rosetta 2 on Apple Silicon, certain artifacts may be detectable by sophisticated anti-cheat systems. While not the primary blocker for Endfield, these surfaces represent potential detection vectors that ACE *could* exploit.

### 1.1 CPUID Brand String: `VirtualApple`

- **Detection method:** ACE could execute CPUID instructions and inspect the brand string returned from leaves `0x80000002`–`0x80000004`
- **Expected value on Apple Silicon:** `"VirtualApple @ <frequency>GHz"` (e.g., `"VirtualApple @ 2.50GHz"`)
- **Relevance:** This is the strongest Rosetta 2-specific tell available to x86 code under Wine
- **Current status:** **[Not blocked by Endfield_FineWine]**  
  The project does not actively spoof or hide this value, as:
  - No evidence suggests ACE currently uses this check for Endfield
  - Spoofing CPUID at the Wine level would require complex, performance-impacting instruction emulation
  - The primary blockers for Endfield occur before ACE user-mode initialization (see [12-stage1-protector-fault.md](12-stage1-protector-fault.md))

> ⚠️ **VERIFIER CAUTION:** Much documentation about `VirtualApple` relates to Linux VMs and `/proc/cpuinfo`—a surface **not accessible** to ACE's Windows x86 code under Wine. On macOS, the tell surfaces exclusively via CPUID leaves, which ACE *could* theoretically access.

### 1.2 AVX/AVX2/AVX-512 Support

- **Detection method:** ACE could probe for advanced vector extensions via CPUID or attempt to execute AVX instructions
- **Rosetta 2 limitations:**
  - **Pre-macOS 15 (Sequoia):** AVX/AVX2 unsupported → `SIGILL` on execution
  - **macOS 15+:** AVX/AVX2 supported via Rosetta 2
  - **All macOS versions:** AVX-512 **unsupported** → `SIGILL` on execution
- **Relevance:** A binary checking for AVX-512 (present on most modern gaming CPUs) would crash under Rosetta 2
- **Current status:** **[Partially mitigated]**  
  Endfield_FineWine targets macOS 15+