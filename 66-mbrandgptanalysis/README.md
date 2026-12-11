# MBR and GPT Analysis

![66 MBR and GPT Analysis](../assets/mbrandgptanalysis.jpg)

- **Room:** https://tryhackme.com/room/mbrandgptanalysis
- **Difficulty:** Medium
- **Duration:** 80 min
- **Type:** Disk forensics — MBR/GPT partitioning schemes and boot-process attacks
- **Creator:** Not stated on the room page
- **Official description:** "Learn how MBR and GPT forensics are carried out to identify attacks during the boot process."

## Learning objectives

- Explore the Boot Process
- Understand the Structure of the MBR
- Understand the Structure of the GPT
- Learn the Attacks on the MBR/GPT
- Get Hands-On Practical Scenarios

## Tools used

HxD (hex editor) for byte-level MBR/GPT parsing and for repairing the corrupted disk image; FTK Imager to verify the repaired image mounts and to browse its contents; and Windows built-ins `msinfo32` (BIOS Mode: Legacy vs UEFI) and PowerShell `Get-Disk` (partition style) for orientation. Lab artefacts live in `C:\Analysis\` on the Windows lab machine: `MBR`, `MBR_Corrupted_Disk.001`, `GPT`, and `bootmgr.efi`. Work on a copy of an image, never the original evidence — Task 5 edits bytes in place, so keep a pristine copy to restart from.

## Diagrams

### MBR layout (sector 0, 512 bytes)

```mermaid
flowchart LR
    A[Bootloader code<br/>bytes 0-445<br/>446 bytes] --> B[Partition table<br/>bytes 446-509<br/>4 entries x 16 bytes]
    B --> C[MBR signature<br/>bytes 510-511<br/>55 AA]
    B --> D[Entry fields:<br/>boot flag, CHS, type,<br/>starting LBA, sector count]
    D -->|LBA x 512 = offset| E[Partition start<br/>on disk]
```

*Diagram: the whole MBR is one sector — boot code that finds the bootable entry, the 64-byte table describing up to four partitions, and the two-byte magic number. Diagram created for this writeup.*

### GPT layout (primary and backup)

```mermaid
flowchart LR
    A[LBA 0<br/>Protective MBR<br/>type EE, 55 AA] --> B[LBA 1<br/>Primary GPT header<br/>EFI PART, 92 bytes used]
    B --> C[LBA 2-33<br/>Partition entry array<br/>128 entries x 128 bytes]
    C --> D[Partitions<br/>incl. EFI System Partition<br/>holding .efi bootloaders]
    D --> E[Backup entry array]
    E --> F[Last LBA<br/>Backup GPT header]
    B -.->|CRC32 checks| C
    F -.->|recovery copy| B
```

*Diagram: GPT spreads across the disk with a protective MBR up front and mirrored header/entries at the end, so one corrupted copy is recoverable. Diagram created for this writeup.*

## Methodology

Multi-byte numeric fields in both schemes are little-endian: reverse the byte order (or set HxD's Data Inspector to Little Endian and read the Int32/Int64 value) before interpreting them. The formulas reused throughout the room are:

```text
Partition byte offset = Starting LBA x 512
Partition size (bytes) = Number of Sectors x 512
MBR entry N offset     = 446 + (N - 1) x 16        (entry 1 at 446, entry 2 at 462, ...)
GPT entry N offset     = EntryArrayLBA x 512 + (N - 1) x 128   (usually LBA 2, so entry 2 at 1152)
```

GUIDs are mixed-endian: reverse the first 4 bytes, the next 2, and the next 2; keep the remaining 8 as-is; then hyphenate as 8-4-4-4-12 hex digits.

### 1. Introduction

A disk is split into partitions (drive letters on Windows), and the partitioning scheme — MBR or GPT — is the map saying where each partition starts, ends, and what it holds. That map sits at the very start of the disk and runs before the OS, which is exactly why attackers tamper with it: bootkits embed in the boot path, and corrupting the map can make a machine unbootable.

**Answers: `partitions`; `bootkits`.**

### 2. Boot Process

Power-on: the CPU takes its first instructions from firmware — legacy BIOS (16-bit, disks up to ~2 TB, pairs with MBR) or UEFI (32/64-bit, up to 9 zettabytes, Secure Boot, pairs with GPT). Then POST (Power-On-Self-Test) checks memory, keyboard, and storage, beeping on faults. Finally the firmware locates a bootable device (SSD/HDD/USB holding an OS) and hands control to the MBR/GPT at its first sector. On Windows, `msinfo32` shows BIOS Mode (Legacy = BIOS, UEFI = UEFI) and PowerShell `Get-Disk` shows each disk's partition style.

**Answers: `Power-On-Self-Test`; `UEFI`; `bootable device`.**

### 3. What if MBR?

Start the lab machine (split view, or RDP as `Administrator` with the credentials shown in the room — not reproduced here) and open `C:\Analysis\MBR` in HxD. Note the VM's MBR differs from the room screenshots, so read values from your own file. The MBR is sector 0: 512 bytes = 32 rows of 16 bytes, ending in the signature `55 AA`.

- **Bootloader code (bytes 0–445):** the initial bootloader; its job is to find the bootable partition in the table and load the second bootloader, which loads the kernel.
- **Partition table (bytes 446–509):** four 16-byte entries. Per entry: boot indicator (byte 0; `80` = bootable, `00` = not), starting CHS (bytes 1–3, legacy physical addressing), partition type (byte 4; `07` = NTFS), ending CHS (bytes 5–7), starting LBA (bytes 8–11, little-endian), number of sectors (bytes 12–15, little-endian). The room's reference entry is `80 | 20 21 00 | 07 | FE FF FF | 00 08 00 00 | 00 B0 23 03`.
- **MBR signature (bytes 510–511):** `55 AA`, the magic number; change it and the disk will not boot.

Locating a partition: reverse the starting-LBA bytes (`00 08 00 00` → `0x00000800` = 2048), multiply by 512 → byte offset 1,048,576, and jump there with HxD Search → Go to (decimal). That only works on a full disk image; the Task 3 file is just the extracted MBR. Sizing a partition: reverse the sector-count bytes (`00 B0 23 03` → 52,670,464 sectors), multiply by 512 → 26,967,277,568 bytes (~25 GB) for the reference entry.

For the scored size, apply the same arithmetic to the second entry of your lab file: it starts at byte 462, its sector count is bytes 474–477; read those 4 bytes little-endian (HxD Data Inspector, Little Endian), multiply by 512, convert to GB, and round to the nearest whole GB.

**Answers: `partition table`; `512`; `bootloader code`; `55 AA`; `4`; second partition size `16` (GB, rounded — recompute from bytes 474–477 of your `C:\Analysis\MBR` as above).**

### 4. Threats Targeting MBR

Three families: bootkits, which live in the MBR and execute before the OS (surviving OS reinstall); ransomware that encrypts/overwrites the MBR instead of files and shows a ransom note at boot (Petya, Bad Rabbit); and wipers that overwrite the MBR with junk to brick the machine (Shamoon). Task 5 is a wiper-style case.

**Answer — "Complete this task.": No answer needed — checkbox.**

### 5. MBR Tampering Case

Scenario: a database server became unbootable after an employee ran a malicious attachment and rebooted. Two things were corrupted: the first partition's starting LBA (originally `00 08 00 00`) and the component that is identical on every MBR — the `55 AA` signature.

Fix it in HxD on a copy of `C:\Analysis\MBR_Corrupted_Disk.001`:

1. Go to byte 454 (446 + 8, the first entry's starting-LBA field) and set the 4 bytes to `00 08 00 00`.
2. Go to bytes 510–511 and set them to `55 AA`.
3. Save (File → Save). If HxD warns "There is not enough space on the disk" because it cannot create its backup file, choose Yes to save without the backup.
4. Verify in FTK Imager: File → Add Evidence Item → Image File → select the fixed image → Finish. Before the fix it shows "Unrecognized file system"; after the fix the partition tree expands and files are browsable.

Then read the answers off the repaired image: count the non-zero partition entries (only one partition is present); the partition starts at LBA 2048 → byte offset 1,048,576, and its first byte there is `EB` (the NTFS boot-sector jump instruction); the entry's type byte is `07` = NTFS; size = sector count (bytes 458–461 of the image, little-endian) × 512, rounded to the nearest GB. Finally browse to the Administrator's Documents folder in FTK Imager and open the flag file — the flag itself is lab-only and is not published in full anywhere.

**Answers: `1`; `EB`; `NTFS`; `32` (GB, rounded); flag — Verify in lab (repair the image as above, open it in FTK Imager, and read the flag file in the Administrator's Documents folder).**

### 6. What if GPT?

Open `C:\Analysis\GPT` in HxD (again, your file differs from the screenshots). GPT has five components:

- **Protective MBR (LBA 0):** looks like an MBR so legacy BIOS tools leave the disk alone; its single partition entry has type byte `EE` (byte 4 of the entry at offset 446) marking a GPT disk, and it still ends in `55 AA`. Its boot code does nothing.
- **Primary GPT header (LBA 1, byte offset 512):** 92 meaningful bytes, rest zero padding. Signature `45 46 49 20 50 41 52 54` ("EFI PART"), revision, header size (`5C 00 00 00` = 92), CRC32 of header, current LBA (1), backup LBA, first/last usable LBA, 16-byte disk GUID, partition entry array LBA (usually 2), number of entries (`80 00 00 00` = 128), size of each entry (128), CRC32 of the entry array.
- **Partition entry array (from LBA 2):** 128 entries of 128 bytes; unused entries are all zeros. Per entry: partition type GUID (bytes 0–15, mixed-endian), unique partition GUID (16–31), starting LBA (32–39), ending LBA (40–47), attributes (48–55), UTF-16LE name (56–127). The room's reference first entry decodes to type GUID `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` — the EFI System Partition (ESP), which holds the `.efi` bootloader files (e.g. `bootmgr.efi`, `bootx64.efi`) that UEFI loads before the kernel.
- **Backup partition entry array and backup GPT header:** mirrors at the end of the disk (header in the last sector) — the redundancy MBR lacks.

For the scored GUID, read the second entry of your lab file: entry array starts at EntryArrayLBA × 512 (typically 1024), so entry 2 starts 128 bytes later (typically byte 1152); take its first 16 bytes and apply the mixed-endian reversal (reverse 4, reverse 2, reverse 2, keep 8), then hyphenate 8-4-4-4-12. That value is lab-only — the one public walkthrough leaves it blank — so it must be read from the file.

**Answers: `128`; 2nd partition type GUID — Verify in lab (open `C:\Analysis\GPT` in HxD, go to the second 128-byte entry in the partition entry array — typically byte offset 1152 — and mixed-endian-decode its first 16 bytes as described).**

### 7. Threats Targeting GPT

Bootkits now target the `.efi` files in the ESP; UEFI Secure Boot counters this by verifying bootloader signatures, so a bootkit needs Secure Boot disabled. Ransomware can encrypt the ESP to break booting, but GPT's backup header/entry array make simple corruption recoverable; advanced wipers therefore destroy primary and backup structures, or the ESP itself.

**Answer — "Complete this task.": No answer needed — checkbox.**

### 8. UEFI Bootkit Case

Scenario: a contained bootkit modified `bootmgr.efi` (at `C:\Analysis\bootmgr.efi`) and embedded an encoded string in the bootloader's initial unused space. Open the file in HxD and inspect the early bytes / ASCII pane: the embedded string sits in that slack area near the start of the file, readable as plain text once you look at the right offset (searching the ASCII view for readable text is the fastest route). The bootloader itself lives, as established in Task 6, in the EFI System Partition.

**Answers: `EFI System Partition`; `Hello, EFI Bootkit!`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What are the separate sections on a disk known as? | `partitions` |
| 1 | Which type of malware infects the boot process? | `bootkits` |
| 2 | What is the name of the hardware diagnostic check performed during the boot process? | `Power-On-Self-Test` |
| 2 | Which firmware supports a GPT partitioning scheme? | `UEFI` |
| 2 | Which device has the operating system to boot the system? | `bootable device` |
| 3 | Which component of the MBR contains the details of all the partitions present on the disk? | `partition table` |
| 3 | What is the standard sector size of a disk in bytes? | `512` |
| 3 | Which component of the MBR is responsible for finding the bootable partition? | `bootloader code` |
| 3 | What is the magic number inside the MBR? | `55 AA` |
| 3 | What is the maximum number of partitions MBR can support? | `4` |
| 3 | What is the size of the second partition in the MBR file found in `C:\Analysis\MBR\`? (rounded to the nearest GB) | `16` |
| 4 | Complete this task. | No answer needed — checkbox |
| 5 | How many partitions are on the disk? | `1` |
| 5 | What is the first byte at the starting LBA of the partition? (represented by two hexadecimal digits) | `EB` |
| 5 | What is the type of the partition? | `NTFS` |
| 5 | What is the size of the partition? (rounded to the nearest GB) | `32` |
| 5 | What is the flag hidden in the Administrator's Documents folder? | Verify in lab — repair `MBR_Corrupted_Disk.001` (starting LBA at byte 454 = `00 08 00 00`, signature at 510–511 = `55 AA`), open in FTK Imager, read the flag file in the Administrator's Documents folder |
| 6 | How many partitions are supported by the GPT? | `128` |
| 6 | What is the partition type GUID of the 2nd partition given in the attached GPT file? | Verify in lab — `C:\Analysis\GPT` in HxD: second 128-byte entry of the partition entry array (typically byte 1152), mixed-endian-decode its first 16 bytes (reverse 4/2/2, keep 8), hyphenate 8-4-4-4-12 |
| 7 | Complete this task. | No answer needed — checkbox |
| 8 | Which partition has the bootloader in it? | `EFI System Partition` |
| 8 | What is the malicious string embedded in the bootloader? | `Hello, EFI Bootkit!` |

Note: 22 entries (8 tasks) — 2 no-answer checkboxes, 18 answers stated in the room text or confirmed against a public walkthrough, and 2 lab-only values marked "Verify in lab" with the exact method; no lab value has been invented. Verification: every question above was taken from the official room page, and the answers were cross-checked against a public walkthrough of the same room — all 18 published answers agree, including the lab-derived ones (second MBR partition 16 GB; tampering case 1 partition / `EB` / NTFS / 32 GB; bootkit string). The walkthrough masks the Task 5 flag and leaves the Task 6 GUID blank, so both are verify-in-lab. Arithmetic spot-checks: reference entry LBA 2048 × 512 = 1,048,576; 52,670,464 sectors × 512 = 26,967,277,568 bytes; ESP type GUID mixed-endian decode gives `C12A7328-F81F-11D2-BA4B-00A0C93EC93B`. Caveats: the room text has a few slips — the introduction calls Tasks 5 and 7 the non-guided challenges, but the UEFI bootkit case is Task 8; the protective MBR's `EE` is described as the "4th byte" when it is byte 4 zero-indexed (the 5th byte) of the entry; the disk-GUID example merely hyphenates the raw bytes without the mixed-endian reversal the room itself teaches for partition GUIDs, so apply the reversal method, not the example; and Task 6 says only the first two GPT components were extracted to `C:\Analysis\GPT`, yet its second question needs the partition entry array, so confirm the array's offset from the header's Partition Entry Array LBA field in your file rather than assuming. The lab VM password from the room page is deliberately not reproduced.

## Key takeaways

- **MBR is one sector with three parts** — 446 bytes of boot code, a 64-byte table of four 16-byte entries, and the `55 AA` magic; corrupt any of them and the disk may not boot.
- **Little-endian arithmetic is the whole skill** — starting LBA × 512 locates a partition, sector count × 512 sizes it; the same method works for GPT LBAs.
- **Two corrupted fields can brick a disk — and be repaired** — restoring the first partition's starting LBA and the signature made the tampered image mount again in FTK Imager; always edit a copy.
- **GPT trades simplicity for redundancy** — protective MBR (`EE`), `EFI PART` header with CRC32s, 128 GUID-typed entries, and mirrored backups at the end of the disk.
- **GUIDs are mixed-endian** — reverse 4/2/2 bytes, keep the last 8; recognising `C12A7328-...` as the EFI System Partition tells you where the bootloaders live.
- **The boot path is the persistence target** — MBR bootkits, ESP `.efi` bootkits, MBR ransomware and wipers all strike before the OS and its defences load; Secure Boot and GPT backups are the counters.

## Sources

- Official room: https://tryhackme.com/room/mbrandgptanalysis
