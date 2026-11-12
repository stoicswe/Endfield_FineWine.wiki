# Patch and Script Reference

**Location:** `docs/how-it-works/patch_and_script_reference.md`

This page is the complete reference for the Wine patches and build/deploy scripts that make **Arknights: Endfield** run on Apple Silicon macOS through a custom-patched CrossOver Wine. It documents what each patch does, how the scripts orchestrate the build, and how to use them manually or via the **FineWine Patcher.app**.

> [!NOTE]
> The patches are modifications to Wine (LGPL-2.1-or-later) and the scripts/tooling are GPL-3.0-or-later. Neither the patches nor the scripts redistribute CrossOver, Wine, Apple's GPTK, or the game — you bring your own licensed copies of each.

---

## 1. Overview: How Patches and Scripts Work Together

The project follows a **minimal, surgical approach**: instead of rebuilding the entire CrossOver bundle, we build a **minimal 64-bit-only Wine** and swap only the modules that need fixing. The scripts automate this entire pipeline:

```python
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. scripts/build-wine.sh        → Build patched Wine from CrossOver source  │
│    └── applies patches/ → stage1-macos + stage2-dwproton + ace-core         │
│                                                                             │
│ 2. scripts/swap-into-crossover.sh → Deploy patched modules into CrossOver    │
│    └── copies 3 Wine modules, fixes rpath, re-seals bundle                  │
│                                                                             │
│ 3. scripts/create-bottle.sh     → Create "Arknights Endfield" bottle        │
│    └── Win11 64-bit, D3DMetal/DXMT, DLSS, MSync                             │
│                                                                             │
│ 4. scripts/launch-endfield.sh   → Launch the game (reference only)          │
│    └── handles wineserver cleanup, graphics args, debug logging             │
└─────────────────────────────────────────────────────────────────────────────┘
```python

The **FineWine Patcher.app** (`patcher-app/`) wraps these scripts in a GUI, offering:
- **Create Patched Copy…** — runs the build + swap pipeline
- **Automated Setup…** — full fresh install (patched copy → bottle → launcher install)
- **Repair D3DMetal** — fixes GPTK4 framework/DLL mismatches

---

## 2. Patch Organization

All patches live in the `patches/` directory. They are organized by stage and target architecture. See **[patches/README.md](../patches/README.md)** for the full inventory and licensing details.

### 2.1 Directory Structure

```python
patches/
├── README.md                          # Patch inventory + licensing
├── x64/
│   ├── stage1-macos/                  # Rosetta 2 signal handling fixes (NEW)
│   │   ├── 0000-ntdll-skip-0F-1F-NOP-faults.patch
│   │   └── 0001-ntdll-deliver-PRIV_INSTRUCTION-for-mov-cr3.patch
│   ├── stage2-dwproton/               # dw-proton ACE anti-cheat port
│   │   ├── 0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch
│   │   ├── 0002-ntoskrnl-Implement-process-and-thread-notify-routines.patch
│   │   ├── 0003-ntoskrnl-Call-DriverInit-with-kernel-return-address-bits.patch
│   │   ├── 0004-ntoskrnl-Implement-MDL-and-section-view-operations.patch
│   │   ├── 0005-ntoskrnl-Implement-ObRegisterCallbacks.patch
│   │   ├── 0006-ntoskrnl-Implement-IoThreadToProcess.patch
│   │   ├── 0007-ntoskrnl-Implement-user-mode-load-image-notify.patch
│   │   ├── 0008-ntoskrnl-Implement-token-and-directory-kernel-objects.patch
│   │   ├── 0009-ntoskrnl-Implement-remaining-ACE-CORE-exports.patch
│   │   ├── 0010-ntoskrnl-Align-em-backports-to-current-upstream.patch
│   │   ├── 0011-ntoskrnl-Add-remaining-ACE-CORE-stubs.patch
│   │   ├── 0012-ntoskrnl-Implement-notify-routines-for-ARM.patch
│   │   ├── 0013-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0014-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0015-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0016-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0017-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0018-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0019-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0020-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0021-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0022-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0023-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0024-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0025-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0026-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0027-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0028-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0029-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0030-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0031-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0032-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0033-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0034-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0035-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0036-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0037-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0038-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0039-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0040-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0041-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0042-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0043-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0044-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0045-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0046-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0047-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0048-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0049-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0050-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0051-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0052-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0053-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0054-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0055-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0056-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0057-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0058-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0059-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0060-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0061-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0062-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0063-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0064-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0065-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0066-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0067-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0068-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0069-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0070-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0071-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0072-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0073-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0074-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0075-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0076-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0077-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0078-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0079-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0080-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0081-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0082-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0083-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0084-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0085-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0086-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0087-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│   │   ├── 0088-ntoskrnl-Implement-remaining-ACE-CORE-exports-ARM.patch
│
