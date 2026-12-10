# FAT32 Analysis

![65 FAT32 Analysis](../assets/fat32-analysis.jpg)

- **Room:** https://tryhackme.com/room/fat32-analysis
- **Difficulty:** Hard
- **Duration:** 90 min
- **Type:** Filesystem forensics — FAT32 structure, hidden/deleted files, and timestomping
- **Creator:** Not stated on the room page
- **Official description:** "Examine the FAT32 filesystem from a forensic point of view."

## Learning objectives

- Explore the FAT32 filesystem structure.
- Apply forensic analysis techniques to the FAT32 filesystem.
- Apply data recovery techniques to the FAT32 filesystem.
- Detect defense evasion techniques involving FAT32.

## Tools used

HxD (hex editor) for manual boot-sector, FAT, and directory-entry analysis; Autopsy (with The Sleuth Kit `istat` metadata and Timeline) for automated analysis; and Windows PowerShell, used only inside the isolated lab VM to run a recovered script after reading it. All lab images live in `C:\FAT32_analysis\` on the Windows Server 2019 lab machine. Work on a copy of an image, never the original evidence.

## Diagrams

### FAT32 volume layout

```mermaid
flowchart LR
    A[Reserved Area<br/>boot sector 0, FSInfo 1,<br/>backup boot sector 6] --> B[FAT Area<br/>FAT1 + backup FAT2]
    B --> C[Data Area<br/>root directory from cluster 2]
    C --> D[Data region<br/>file and directory clusters]
    A -.->|BPB: bytes/sector,<br/>reserved sectors,<br/>sectors per FAT| B
    B -.->|cluster chains| D
```

*Diagram: the boot sector is the roadmap — its BIOS Parameter Block (BPB) gives every offset needed to find the FATs and the data area. Diagram created for this writeup.*

### From directory entry to file content

```mermaid
flowchart TD
    A[Root directory<br/>32-byte entries] --> B[LFN entry<br/>attribute 0x0F, UTF-16 name]
    B --> C[SFN entry<br/>8.3 name, attributes,<br/>timestamps, first cluster, size]
    C --> D{First byte 0xE5?}
    D -->|Yes| E[Deleted entry<br/>content may still exist]
    D -->|No| F[Live entry]
    C --> G[FAT entry for first cluster]
    G --> H[Follow chain until<br/>0x0FFFFFF8-0x0FFFFFFF EOF]
    H --> I[Read clusters in data area]
    E --> I
```

*Diagram: an SFN entry points at a starting cluster; the FAT chain says which clusters follow, even for a deleted file. Diagram created for this writeup.*

## Methodology

FAT32 values are little-endian: reverse the byte order before interpreting multi-byte fields (ASCII names and CPU instructions are read as-is). The formulas reused throughout the room are:

```text
FAT1 offset        = ReservedSectors × BytesPerSector
FAT2 offset        = (ReservedSectors + SectorsPerFAT) × BytesPerSector
Data area offset   = (ReservedSectors + NumberOfFATs × SectorsPerFAT) × BytesPerSector
Cluster N offset   = DataAreaOffset + (N − 2) × SectorsPerCluster × BytesPerSector
Sector offset      = SectorNumber × BytesPerSector
```

Clusters 0 and 1 are reserved/virtual, so data-area numbering starts at cluster 2 (usually the root directory).

### 1. Introduction

A filesystem maps files to physical storage and tracks deletion, access, and size. Attackers abuse its hidden space and the fact that "deleted" rarely means erased. The room covers structure, analysis, recovery, MITRE ATT&CK defense-evasion techniques, then a challenge.

**Answer — "Are you ready to start analyzing FAT32?": No answer needed — checkbox.**

### 2. Environment and Setup

Start the Windows Server 2019 lab machine (split view or RDP as `Administrator`; use the credentials shown in the room — they are not reproduced here). Files are in `C:\FAT32_analysis\`; Autopsy can take up to two minutes to load. The VM is used from Task 4 onward.

**Answer — "Boot up the VM and continue with the next task.": No answer needed — checkbox.**

### 3. FAT32: Relevancy in Cyber Security

FAT32 arrived with Windows 95 OSR2 (August 1996), has a 4 GB file-size and 2 TB volume limit, and survives on USB drives, cameras, embedded/IoT and legacy devices because it is lightweight and compatible everywhere. Unlike NTFS it has no file/folder permissions, which suits USB-borne malware. Relevant MITRE ATT&CK techniques, mostly under TA0005, include T1006 Direct Volume Access, T1564.001 Hidden Files and Directories, T1564.005 Hidden File System, T1070.004 File Deletion, T1070.006 Timestomp, T1070.009 Clear Persistence, and T1027.001 Binary Padding. USB examples discussed include Stuxnet (against Iran's air-gapped nuclear programme), Mustang Panda, UNC4990, and the Rubber Ducky keystroke-injection device.

**Answers: `Stuxnet`; `Defense Evasion`.**

### 4. FAT32 Structure: Reserved and FAT Areas

Open `C:\FAT32_analysis\FAT32_structure.001` in HxD. The boot sector (sector 0) BPB in the room's example gives: OEM `MSDOS5.0` at `0x03`, bytes/sector 512 at `0x0B` (`00 02` little-endian), sectors/cluster 1 at `0x0D`, reserved sectors 6270 at `0x0E` (`7E 18` → `0x187E`), 2 FATs at `0x10`, media descriptor `0xF8` at `0x15`, total sectors 32 = 131072 at `0x20` (64 MB image), sectors per FAT 961 at `0x24` (`C1 03 00 00`), root-directory cluster 2 at `0x2C`, FSInfo sector 1 at `0x30`, backup boot sector 6 at `0x32`, and signature `55 AA` at `0x1FE`.

FAT1 therefore starts at `6270 × 512 = 3,210,240 = 0x0030FC00` (HxD: `Ctrl+G`, enter the hex offset). Each FAT entry is 4 bytes (28 bits used): `00000000` = free, a cluster number = next cluster in the chain, `0FFFFFF7` = bad cluster, `0FFFFFF8`–`0FFFFFFF` (often shown `FFFFFFFF`) = end of chain. In the example, clusters 7→8 form one chain and 9→10→11→12 another.

For hypothetical file B starting at cluster `F` (15) and ending at cluster `10` (16), the FAT entry at `F` must point to `0x10`; stored little-endian and read in HxD that is `10000000`. FAT2 starts right after FAT1: `(6270 + 961) × 512 = 3,702,272 = 0x00387E00`.

**Answers: `10000000`; `00387E00`.**

### 5. FAT32 Structure: Data Area

The data area holds the root directory and the data region. Directory entries are 32 bytes: LFN entries (attribute `0x0F` at offset `0x0B`, UTF-16 name fragments at `0x01`, `0x0E`, `0x1C`, sequence/last-entry flag at `0x00`, SFN checksum at `0x0D`) precede the matching SFN entry (8.3 name `0x00`–`0x0A`, attributes `0x0B`, creation tenths `0x0D`, creation time `0x0E`, creation date `0x10`, last-access date `0x12`, first-cluster high word `0x14`, modification time/date `0x16`/`0x18`, first-cluster low word `0x1A`, file size `0x1C`). Attribute bits: read-only `0x01`, hidden `0x02`, system `0x04`, volume ID `0x08`, directory `0x10`, archive `0x20`.

Worked example: at root-directory offset `0x00400000`, the LFN entry at `0x00400100` decodes to `about_THM.txt`; its SFN entry at `0x00400120` (`ABOUT_~1TXT`, archive, first cluster 7, 546 bytes) shows how to read every field. FAT date/time are bit-packed (date: day bits 0–4, month 5–8, years since 1980 in bits 9–15; time: 2-second count bits 0–4, minutes 5–10, hours 11–15).

The two scored values are lab-only and were not recoverable from the room text: scan the root-directory SFN entries (following the FAT if the directory is fragmented) for the entry whose first-cluster fields (`0x14` high word + `0x1A` low word) equal 9, read its LFN name, then read the 2 creation-time bytes at SFN offset `0x0E` exactly as shown in HxD.

**Answers: Verify in lab (method above) for both the filename and the creation-time hex value.**

### 6. FAT32: Analysis Techniques and Tools

Techniques split into integrity/structural analysis (cluster-chain analysis; directory structure and file name analysis; volume serial/boot-sector analysis; FAT corruption/manipulation comparison of FAT1 vs FAT2; System Volume Information examination; corruption/tampering detection) and data-recovery/content analysis (file carving, slack-space analysis, deleted-file recovery, keyword/pattern search, timeline analysis). Hidden files and directories are found by inspecting directory entries — names, attributes, and first clusters.

**Answer: `Directory Structure and File Name Analysis`.**

### 7. T1564.001 Hidden Files and Directories

Manual: open `FAT32_HIDDEN.001` in HxD, go to the root directory at `0x00400000`, and check byte `0x0B` of each 32-byte SFN entry — hidden is `0x02` (combined values count, e.g. `0x13` = read-only + hidden + directory). Check for fragmentation first: further root-directory clusters sit at `0x00400200` and `0x00400600` in this image. The SFN at `0x004000A0` is a hidden, read-only directory (first cluster 5); the SFN at `0x00400680` is a hidden 23-byte text file, long name `BeMyValent1ne.txt`, first cluster 6, content at `0x00400810`.

Automated: in Autopsy, create case `FAT32_HIDDEN` (base directory `C:\FAT32_analysis\`), add `FAT32_HIDDEN.001` as a disk-image data source with Recent Activity and File Type Identification ingest, then browse Data Sources → host → image. The hidden directory contains `.`, `..`, and `BeMyValent1ne.txt`; its File Metadata (`istat`) shows Hidden attributes and starting sector 8196 (`8196 × 512 = 0x00400800`). Read the flag in the file's Hex/Text tab — it is lab-only.

**Answers: `BEMYVA~1.TXT`; flag — Verify in lab (open `BeMyValent1ne.txt` in Autopsy Hex/Text tab, or read its cluster in HxD at `0x00400810`).**

### 8. T1070.006 Indicator Removal: Timestomp

Attackers alter creation/access/modification timestamps to blend in; FAT32 has no journal, so look for internal inconsistencies (accessed before created/modified, outliers versus neighbours) and cross-reference logs where available. Manual: open `FAT32_TIMESTOMP.001`, root directory at `0x00400000` (spread over 3 clusters), decode every SFN timestamp. Most files show the normal copy pattern (modified date preserved, creation/access updated), but `install.txt` was last accessed 2018-01-10, before its 2021-01-10 modification and 2025-01-07 creation — the anomaly. Automated: add the image in Autopsy, open Timeline, use a linear scale, and inspect the lone 2018 `File Accessed` event with no prior creation; the flag is shown in that event's details and is lab-only.

**Answers: `2018-01-10`; flag — Verify in lab (Autopsy Timeline → 2018 bar → select the accessed event and read the flag in the details pane).**

### 9. T1070.004 File Deletion and T1070.009 Clear Persistence

Deletion only marks the first byte of each LFN/SFN entry `0xE5` and frees the FAT chain; content usually survives until overwritten. Manual: open `FAT32_DELETED.001`, root directory at `0x00400000`; follow the FAT to the non-contiguous continuation (root chain points to cluster 17, entries resume at offset `0x00401E00`). The `0xE5`-marked entries decode to a deleted PowerShell file, `CstrikePers.ps1` (SFN `STRIKE~1.PS1`, first cluster 28, content at `0x00403400`, intact). Automated: add the image in Autopsy and check both the root directory and `$RECYCLE.BIN` for the deleted entries; extract the file rather than trusting the listing alone. Only in the isolated lab, after reading the recovered script, run it in PowerShell to get its output — that output is lab-only.

**Answers: `E5`; script output — Verify in lab (recover `CstrikePers.ps1` from cluster 28 / Autopsy extraction, read it, then run it in PowerShell inside the lab VM only).**

### 10. Challenge

Analyse `C:\FAT32_analysis\FAT32_CHALLENGE.001` end to end (HxD-only for the harder route). Exact method per question: (1) parse the boot-sector BPB at `0x0B`/`0x0E` and compute `ReservedSectors × BytesPerSector`, formatted as 8 hex digits; (2) scan root-directory SFN attribute bytes (`0x0B`) for the hidden bit `0x02` with directory bit `0x10`, excluding System Volume Information and the Recycle Bin, following FAT chains if fragmented; (3) open that directory's cluster chain and read the flag file inside (Autopsy listing or HxD cluster read); (4) read the archive file's SFN size field at offset `0x1C` (4 bytes, little-endian) or its Autopsy size column; (5) scan directory entries for first byte `0xE5` and decode the LFN/SFN name; (6) follow the deleted entry's first cluster and read the flag from its content; (7) decode all SFN timestamps (or use Autopsy Timeline) and name the file whose accessed/created/modified order is impossible; (8) open that file's cluster chain and read the flag inside. All eight values are lab-only.

**Answers: Verify in lab for all eight questions, using the exact method above.**

### 11. Conclusion

FAT32 remains relevant on removable/legacy media precisely because it lacks permissions and journaling. The workflow that generalises: parse the boot sector for offsets, walk directory entries for names/attributes/timestamps/first clusters, follow FAT chains to content, and let Autopsy scale the same checks — then sanity-check its output against the raw bytes.

**Answer — "Are you ready for the next filesystem?": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Are you ready to start analyzing FAT32? | No answer needed — checkbox |
| 2 | Boot up the VM and continue with the next task. | No answer needed — checkbox |
| 3 | What is the name of the attack that targeted the Iranian nuclear program? | `Stuxnet` |
| 3 | What category of tactic is MITRE ATT&CK TA0005? | `Defense Evasion` |
| 4 | Hypothetical file B: cluster chain starts at cluster `F` and ends at cluster `10`. What would be the value of the FAT entry at cluster `F`, as read in HxD (e.g. 00001111)? | `10000000` |
| 4 | Using `FAT32_structure.001`, at which offset does the FAT2 table start (offset value without spaces)? | `00387E00` |
| 5 | What is the filename of the file that starts at cluster 9? | Verify in lab — scan root-directory SFN entries for first cluster (high word `0x14` + low word `0x1A`) = 9 and read its LFN name |
| 5 | What is the creation time of the file that starts at cluster 9? Provide the hexadecimal value of the `Creation time` field. | Verify in lab — read the 2 bytes at that SFN entry's offset `0x0E` in HxD, exactly as displayed |
| 6 | Which analysis technique can we use to look for hidden files and directories? | `Directory Structure and File Name Analysis` |
| 7 | What is the short file name of the hidden file in the M@lL0v3 directory? | `BEMYVA~1.TXT` |
| 7 | What is the flag found during automated analysis? | Verify in lab — Autopsy: open `BeMyValent1ne.txt` inside the hidden directory and read the Hex/Text tab (or HxD at `0x00400810`) |
| 8 | What is the `Accessed` timestamp of the discovered suspicious file? | `2018-01-10` |
| 8 | What is the flag found during the automated analysis? | Verify in lab — Autopsy Timeline on `FAT32_TIMESTOMP.001`: select the lone 2018 accessed event and read the flag in its details |
| 9 | Which hexadecimal sequence identifies a deleted file? | `E5` |
| 9 | What is the output of the deleted PowerShell script after executing it? | Verify in lab — recover `CstrikePers.ps1` (cluster 28, offset `0x00403400`, or Autopsy extraction), read it, run it in PowerShell in the lab VM only |
| 10 | At which offset does the `FAT1` table begin? Fill in the complete offset number XXXXXXXX. | Verify in lab — BPB of `FAT32_CHALLENGE.001`: `ReservedSectors (0x0E) × BytesPerSector (0x0B)`, as 8 hex digits |
| 10 | What is the name of the hidden directory on the image? (Excluding `System Volume Information` and the Recycle Bin.) | Verify in lab — scan SFN attribute bytes (`0x0B`) for hidden `0x02` + directory `0x10`, following fragmented directory chains via the FAT |
| 10 | What is the flag found in the hidden directory? | Verify in lab — follow the hidden directory's cluster chain and read the flag file (Autopsy listing or HxD) |
| 10 | What is the size (bytes) of the archive file in the hidden directory? | Verify in lab — archive's SFN size field at offset `0x1C` (little-endian) or Autopsy size column |
| 10 | What is the name of the deleted file that is present on the image? | Verify in lab — find directory entries whose first byte is `0xE5` and decode the LFN/SFN name |
| 10 | What is the flag included in the deleted file? | Verify in lab — follow the deleted entry's first cluster and read its content |
| 10 | What is the name of the file that has suspicious timestamp(s) (name.extension)? | Verify in lab — decode SFN timestamps / Autopsy Timeline and find the impossible accessed/created/modified ordering |
| 10 | What is the flag included in the file with suspicious timestamps? | Verify in lab — open that file's cluster chain and read the flag inside |
| 11 | Are you ready for the next filesystem? | No answer needed — checkbox |

Note: 24 entries (11 tasks) — 3 no-answer checkboxes, 8 answers derived or stated in the room text, and 13 lab-only values marked "Verify in lab" with the exact method; no lab value has been invented. Verification: no public walkthrough was found for this room, so this writeup rests on the single official room source plus arithmetic checks — `6270 × 512 = 0x0030FC00` (FAT1), `(6270 + 961) × 512 = 0x00387E00` (FAT2), and cluster `F` pointing to `0x10` stored little-endian as `10000000`. The completed-list href verified on 2026-12-10 uses the slug `fat32-analysis` (Hard, 90 min); the room text was fetched under the older slug `fat32analysis` with the same description, and only the current official link is listed under Sources. The room text has internal inconsistencies, so trust raw bytes over its tables: several boot-sector table offsets/sizes are misaligned (e.g. the root-directory cluster and FSInfo fields), the sectors-per-track explanation contradicts its own value, the root-directory offset is once printed with a missing digit (`0400000` vs `00400000`), some decoded example fields (creation tenths, first-cluster binary, deleted-file size) do not match their hex, the hidden directory's capitalisation varies (`M@LL0V3` / `M@lL0v3`), "actual cluster = cluster − 2" wording conflicts with standard cluster numbering used in the offset formulas, and in-text prompts occasionally cite the wrong question number (Task 7's flag is called question 3; Task 8's text asks for a filename where the scored question asks for the accessed timestamp). The lab VM password from the room page is deliberately not reproduced.

## Key takeaways

- **The boot sector is the map** — bytes/sector, reserved sectors, and sectors per FAT from the BPB give every FAT and data-area offset by formula; never guess offsets.
- **Directory entries are the evidence** — 32-byte LFN/SFN pairs carry name, attributes, timestamps, first cluster, and size; the FAT chain turns a first cluster into full content.
- **Hidden is just a bit** — attribute `0x02` (alone or combined, e.g. `0x13`) hides files from casual view but not from entry-level analysis.
- **Deleted is just a marker** — first byte `0xE5` plus a freed FAT chain; content often survives intact at its old cluster until overwritten.
- **Timestamps must agree with each other** — an accessed date before creation/modification, or a lone outlier year in a timeline, is a timestomping tell, especially with no FAT32 journal to consult.
- **Automate, then verify** — Autopsy/Timeline scale the manual HxD checks, but confirm flags and sizes against raw bytes, and only ever run recovered scripts inside an isolated lab.

## Sources

- Official room: https://tryhackme.com/room/fat32-analysis
