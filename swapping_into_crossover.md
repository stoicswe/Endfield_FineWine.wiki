# Moving Prefixes and Snapshots

A FineWine prefix is a self‑contained Windows environment that can be moved between drives, kept as snapshots, and restored later. This document explains how to move, copy, and manage prefixes safely.

---

## 1. Where prefixes are located

| Location | Path pattern | Description |
|----------|--------------|-------------|
| **This Mac** | `~/Library/Application Support/FineWine/Prefixes/<prefix>` | Prefixes created on the local machine. |
| **Any other drive** | `<drive>/FineWine/Prefixes/<prefix>` | Prefixes stored on external drives (APFS, exFAT, NTFS, etc.). |

Each prefix lives in a single folder named after the prefix plus the first few characters of its ID, e.g. `Zenless-Zone-Zero-1a2b3c4d`.

---

## 2. Choosing the drive

- **New Prefix** – Use the **Drive picker** in the FineWine UI. It lists every drive that can hold prefixes (this Mac and any plugged‑in drives) together with their free space.  
- **Default drive** – Settings → Drives sets the default drive for new prefixes. When the default drive is unplugged, new prefixes fall back to this Mac.  

> **Tip:** The drive picker shows the free space of each drive, so you can pick a drive with enough room for the prefix (≈ 755 MB before installation).

---

## 3. What a drive needs

| Requirement | Details |
|-------------|---------|
| **File system** | APFS or Mac OS Extended. exFAT, FAT and NTFS are not supported because Wine relies on Unix‑style permissions and symbolic links. |
| **Volume UUID** | Every APFS and Mac OS Extended volume has a UUID; FineWine uses it to recognise a drive. |
| **Free space** | At least **1.5 GB** free. A new prefix needs ~755 MB before installation; the runtime checks this first. |
| **Ownership** | “Ignore ownership on this volume” is fine – Wine sees the files as the user’s. |

---

## 3. Unplugged and plugged back in

- **Plugged back in** – FineWine detects the drive, re‑adds the prefixes to the list, and shows a short status message (e.g. “T7 is connected — Ready to run: …”).  
- **Unplugged** – Prefixes disappear from the list and are shown under **On Drives Not Connected** (greyed out). They are remembered, so when the drive is re‑plugged they reappear automatically.  
- **Forget** – Removes a drive from the list and leaves its prefixes on the drive; they can be re‑added later.  

> **Note:** A drive with FineWine prefixes that FineWine doesn’t know yet is remembered, so it can be shown again once the user connects it again.

---

## 4. Moving prefixes

### 4.1 Where to find the move option

- Right‑click the prefix in the sidebar → **Move To**  
- Or open the **Details** tab of the prefix and click **Move To** (next to **Show in Finder**).

### 4.2 How to move

| Step | Action |
|------|--------|
| 1 | Choose the destination drive (same Mac or any other drive that can hold prefixes). |
| 2 | The system copies the prefix folder to the new location, keeping the same name and ID. |
| 3 | The original folder is deleted **only after** the copy succeeds. |
| 4 | The move is a rename on the same volume; between volumes it is a copy‑then‑swap. |

> **Note:** A move between volumes copies the folder next to the destination and then swaps the original. The original is deleted only once the copy is complete.

### 4.3 Progress and cancellation

- The status window shows the percentage copied and the size copied.  
- **Cancel** removes the partial copy and leaves the prefix where it was.  

---

## 5. Copying safely

FineWine uses `copyfile(COPYFILE_CLONE | COPYFILE_ALL)` to copy files:

- **Symbolic links** are copied as links (never followed).  
- **Permissions, dates, extended attributes** are preserved.  
- **Large files** are copied in chunks; a cancel is checked between files and inside large files.

### 5.1 Example: copy a prefix to another drive

```bash

# 1. Choose the source and destination drives

SRC="~/Library/Application Support/FineWine/Prefixes/Zenless-Zone-Zero-1a2b3c4d"
DST="/Volumes/T7/FineWine/Prefixes/Zenless-Zone-Zero-1a2b3c4d"

# 2. Copy safely (the copyfile command handles cloning and large files)

copyfile -c "$SRC" "$DST"
```bash

The command works even if the source contains symlinks, large files, or extended attributes.

---

## 6. Interruption handling

- **During a move** – the old folder is renamed to `.leaving-<folder>` while the copy is in progress.  
- If the process is killed (e.g., power loss) the `.leaving-` folder remains and the prefix is left intact.  
- When the process resumes (or the next refresh runs) the copy continues from where it left off.  

> **Tip:** Do not force‑quit the FineWine app while a move is in progress; let it finish or cancel cleanly.

---

## 7. Testing

FineWine ships unit tests that verify the copy‑and‑move logic:

| Test | What it checks |
|------|--------------|
| `PrefixMoveSnapshotTests` | Links stay as links, progress reaches total, cancel leaves nothing behind, move between drives, restore snapshots, duplicate/deletion safety, recovery after interruption, program stoppage, shortcut updates. |
| `RealDriveCycleTests` | Full‑drive cycle on a real APFS volume (image, mount, copy, restore, duplicate, delete). |

Run the tests with:

```bash

# Run all tests

./scripts/test-finewine-runtime.sh

# Run only the move/snapshot tests

./scripts/test-finewine-runtime.sh --test PrefixMoveSnapshotTests
```text

---

## 8. Not checked

- **New UI screens** – the Drive picker, Settings → Drives, and the “On Drives Not Connected” listing have not been inspected on screen.  
- **Slow USB/Thunderbolt drives** – timings were measured on an internal SSD; performance on slower media is untested.  
- **Pulling a drive while a copy is in progress** – macOS blocks ejection while files are open, so this scenario is not covered.  
- **exFAT on a real volume** – creating exFAT images is not permitted in the test environment; a prefix cannot live on an exFAT volume.

---

## 9. Additional notes

- **Drive letters** are Unix symbolic links (`dosdevices/c: → ../drive_c`). Wine uses these links for its address space; they are not Windows drive letters.  
- **APFS volumes** are the recommended file system; they provide the required UUID and support the necessary permissions.  
- **Network shares** are not supported – they can disappear mid‑game and cause Wine to fail.  

---

## 10. Summary

- Prefixes live in `~/Library/Application Support/FineWine/Prefixes/` on the Mac or `<drive>/FineWine/Prefixes/` on external drives.  
- Drives must be APFS or Mac OS Extended, have a UUID, and at least 1.5 GB free.  
- Moves are done via the **Move To** menu; between volumes it is a copy‑then‑swap.  
- Copying uses `copyfile` with cloning, preserving links, permissions, and extended attributes.  
- Interruptions leave a `.leaving-` folder that is cleaned up on the next refresh.  
- Unit tests verify the logic; the not‑checked items are UI screens, slow drives, and pulling a drive mid‑copy.  

By following these steps you can safely move, copy, and manage FineWine prefixes across drives and snapshots without losing data or breaking your game environment.
