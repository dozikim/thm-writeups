# Digital Forensics Case B4DM755

![22 Digital Forensics Case B4DM755](../assets/digital-forensics-case-b4dm755.jpg)

- **Room:** https://tryhackme.com/room/caseb4dm755
- **Difficulty:** Not stated on the room page
- **Type:** DFIR / digital-forensics case-investigation lab (free room)
- **Creator:** TryHackMe official room
- **Official description:** "Acquire the critical skills of evidence preservation, disk imaging, and artefact analysis for use in court."
- **Prerequisites:** Intro to Digital Forensics; Introduction to Cryptography

## Learning objectives

- Ensure proper Chain of Custody procedures for transport to the Forensics Laboratory
- Use FTK Imager to acquire a forensic disk image and preserve digital artefacts and evidence
- Analyse forensic artefacts received at the Forensics Laboratory for presentation during a trial in a court of law

## Tools used

FTK Imager, write-blocking device, ExifTool 12.47, Windows Explorer, file-signature (magic-byte) reference

## Diagrams

### The case — from scene to court

```mermaid
flowchart LR
    A[Scene: seize\nflash drive] --> B[Chain of Custody\nbag, seal, tag]
    B --> C[Lab: FTK Imager\nimage + hash]
    C --> D[Analyse artefacts\nExifTool, magic bytes]
    D --> E[Trial: present\nartefacts + docs]
```

*Diagram: evidence moves from the scene to the lab to the courtroom — integrity is preserved at every step. Diagram created for this writeup.*

### Imaging and analysis flow

```mermaid
flowchart TD
    A[Physical drive\n1 GB flash drive] --> B[Detect EFS\nencryption]
    B --> C[Create Raw dd image\nverify after creation]
    C --> D[SHA1 match?\nphysical drive = image]
    D -->|Yes| E[Mount image\nin FTK Imager]
    E --> F[Recover deleted files\nExport Files]
    F --> G[Check magic bytes\n+ ExifTool metadata]
```

*Diagram: work only on the forensic image, never on the original drive, and verify matching hashes before presenting anything in court. Diagram created for this writeup.*

## Methodology

### The scenario

Suspect **William S. McClean (William Super McClean)**, British, charged with corporate espionage / theft of trade secrets. A trusted informant tipped off law enforcement about his whereabouts in Metro Manila, Philippines, and a transaction with a local gang member. The court issued a search warrant the same day. Officers arrived late; only one artefact was found — a **flash drive** under the suspect's desk, with a key chain bearing the initials **WSM**. You play a Forensics Lab Analyst / DFIR First Responder who acquires, images and analyses it.

### 1. Case details and the digital forensics process (Tasks 2–4)

Your official role is **Forensics Lab Analyst**, assigned for this scenario as **DFIR First Responder**. You have to gather **digital artefacts and evidence**, and a **search warrant** is the document needed before performing any legal search.

Before imaging drives, check them for **drive encryption**. To ensure and maintain the integrity of original files in the Chain of Custody, **hash and copy** them. Before sending obtained artefacts to the Forensics Laboratory, **bag, seal, and tag** them.

At the scene, the only possible artefact found in the suspect's residence is the **flash drive**. What should be done with it is **taking an image**. The crucial aspect of the Chain of Custody that ensures individual accountability and a transparent, untainted transfer is to **ensure proper documentation**.

Practical rules from the room: pull the power plug (never do a normal shutdown, to avoid anti-forensic triggers), and verify inventory at handover with the Chain of Custody form fully filled in.

### 2. FTK Imager basics (Task 5)

Start the lab VM (RDP user `analyst` / password `DFIR321!`). The device that prevents tampering when acquiring a forensic disk image is a **write-blocking device**. In FTK Imager:

- The **Evidence Tree Pane** displays a hierarchical view of the added evidence sources
- The **File List Pane** displays a list of files and folders

Check the flash drive for EFS encryption: `File > Add Evidence Item` → **Physical Drive** → select **Microsoft Virtual Disk** → `File > Detect EFS Encryption`. The drive is **not encrypted** (NTFS is required for EFS; FAT32/exFAT cannot use it).

**Answer — is the attached flash drive encrypted? `N`**

### 3. Forensic imaging (Task 6)

The **Viewer Pane** displays the content of selected files.

Create the disk image in FTK Imager:

1. `File > Create Disk Image` → **Physical Drive** → Microsoft Virtual Disk
2. Tick **"Verify images after they are created"** and **"Create directory listings of all files in the image after they are created"**
3. `Add` → image type **Raw (dd)** → enter case details → set destination folder/filename → `Start`

FTK Imager hashes the physical drive and the image and confirms they match.

**Answer — SHA1 hash of the physical drive and forensic image: `d82f393a67c6fc87a023b50c785a7247ab1ac395`**

Mount the image: `File > Add Evidence Item` → **Image File** → point at the created image. Inspect the Evidence Tree / File List / Viewer panes. Look for deleted files (marked with an **x**), corrupted files (0-byte size) and obfuscated files (extension vs. header mismatch). Right-click a directory/file → **Export Files** to recover deleted files.

**Answers — files on the flash drive (including hidden files): `8`; files deleted in total: `6`; recovered files corrupted (0-byte): `3`**

### 4. Lab analysis (Task 7)

In `Desktop\tools` the only tool besides FTK Imager is `exiftool-12.47`. Recovered artefacts include `hideout.pdf` and a `warehouse` photo, plus an obfuscated ZIP.

Never trust a file extension — check magic bytes first: JPEG starts `FF D8 FF E1`, ZIP starts `50 4B 03 04`. Then run ExifTool:

```bash
cd C:\tools\exiftool-12.47
exiftool.exe C:\Users\dfir\Desktop\artefacts\[root]\hideout.pdf
```

- `hideout.pdf` is actually a **JPEG** — visible extension `.pdf`, actual extension `.jpg`, photographed with a **ONEPLUS A6013**
- The `warehouse` photo was taken with a **Mi 9 Lite**
- One obfuscated file is really a **ZIP** (signature `50 4B 03 04`); rename it to `.zip` and unpack

Inside the ZIP is a text file with the CSSC Annual Meetup notes (2020–2022 shipment details, profits, meetup GPS coordinates, points of contact, underground-marketplace credentials) and, at the end, the line `DarkVault$Pandora=DONOTOPEN!K1ngCr1ms0n!` — the password for `pandorasbox.zip`.

**Answers — other tool in Desktop\tools: `exiftool-12.47`; hideout visible extension: `.pdf`; hideout actual extension: `.jpg`; hideout phone model: `ONEPLUS A6013`; warehouse phone model: `Mi 9 Lite`; indications of other illegal activity: `Y`; point of contact in 2022: `Karl Renato Abelardo`; 2022 meetup GPS coordinates: `14°26'25.7"N 120°59'00.8"E`; pandorasbox.zip password: `DarkVault$Pandora=DONOTOPEN!K1ngCr1ms0n!`**

Extracting `pandorasbox.zip` reveals the stolen **HFT_Algorithm** source code (`main.py`, author Perry Parsons, **Company: SwiftSpend Financial**), plus an unsigned document naming **Mr. Giovanni Vittorio DeVentura** as beneficiary, and the hidden flag.

**Answers — source code company: `SwiftSpend Financial`; beneficiary: `Mr. Giovanni Vittorio DeVentura`; hidden flag: `THM{sCr0LL_sCr0LL_cL1cK_cL1cK_4TT3NT10N_2_D3T41L5_15_CRUC14L!!}`**

### 5. Post-analysis to court proceedings (Task 8)

- **Pre-search:** preserve data/logs requests to social media + ISPs, obtain the warrant, inspect public profiles — a warrant is obtained for search, seizure and examination of computer data in this phase
- **Search:** obtain data by warrant; search/seize/examine computer data
- **Post-search:** forensic analysis is performed on the acquired digital evidence requested from various sources
- **Trial:** present forensic artefacts and evidence with proper documentation in a court of law

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | I'm ready to investigate the case. | No answer needed — start the case |
| 2 | What is your official role? | `Forensics Lab Analyst` |
| 3 | What role was assigned to you for this specific scenario? | `DFIR First Responder` |
| 4 | What do you have to gather? | `digital artefacts and evidence` |
| 5 | What document is needed before performing any legal search? | `search warrant` |
| 6 | Before imaging drives, what must we check them for? | `drive encryption` |
| 7 | What should be done to ensure and maintain the integrity of original files in the Chain of Custody? | `Hash and copy` |
| 8 | What must be done before sending obtained artefacts to the Forensics Laboratory? | `Bag, Seal, and Tag the obtained artefacts` |
| 9 | What is the only possible artefact found in the suspect's residence? | `flash drive` |
| 10 | Based on the scenario and the previous task, what should be done with that acquired suspect artefact? | `Taking an image` |
| 11 | What is the crucial aspect of the Chain of Custody that ensures individual accountability and guarantees a transparent and untainted transfer of artefacts and evidence? | `Ensure proper documentation` |
| 12 | Start the attached VM, work on the subsequent tasks, and experiment with FTK Imager through a case example. | No answer needed — start the lab VM |
| 13 | What device will prevent tampering when acquiring a forensic disk image? | `write-blocking device` |
| 14 | What is the UI element of FTK Imager which displays a hierarchical view of the added evidence sources? | `Evidence Tree Pane` |
| 15 | Is the attached flash drive encrypted? (Y/N) | `N` |
| 16 | What is the UI element of FTK Imager which displays a list of files and folders? | `File List Pane` |
| 17 | What is the UI element of FTK Imager which displays the content of selected files? | `Viewer Pane` |
| 18 | What is the SHA1 hash of the physical drive and forensic image? | `d82f393a67c6fc87a023b50c785a7247ab1ac395` |
| 19 | Including hidden files, how many files are currently stored on the flash drive? | `8` |
| 20 | How many files were deleted in total? | `6` |
| 21 | How many recovered files are corrupted (e.g., 0 file size)? | `3` |
| 22 | Aside from FTK Imager, what is the directory name of the other tool located in the tools directory under Desktop? | `exiftool-12.47` |
| 23 | What is the visible extension of the "hideout" file? | `.pdf` |
| 24 | View the metadata of the "hideout" file. What is its actual extension? | `.jpg` |
| 25 | A phone was used to photograph the "hideout". What is the phone's model? | `ONEPLUS A6013` |
| 26 | A phone was used to photograph the "warehouse". What is the phone's model? | `Mi 9 Lite` |
| 27 | Are there any indications that the suspect is involved in other illegal activity? (Y/N) | `Y` |
| 28 | Who was the point of contact of Mr William S. McClean in 2022? | `Karl Renato Abelardo` |
| 29 | A meetup occurred in 2022. What are the GPS coordinates during that time? | `14°26'25.7"N 120°59'00.8"E` |
| 30 | What is the password to extract the contents of pandorasbox.zip? | `DarkVault$Pandora=DONOTOPEN!K1ngCr1ms0n!` |
| 31 | From which company did the source code in the pandorasbox directory originate? | `SwiftSpend Financial` |
| 32 | In one of the documents that the suspect has yet to sign, who was listed as the beneficiary? | `Mr. Giovanni Vittorio DeVentura` |
| 33 | What is the hidden flag? | `THM{sCr0LL_sCr0LL_cL1cK_cL1cK_4TT3NT10N_2_D3T41L5_15_CRUC14L!!}` |
| 34 | In which phase is a warrant obtained for search, seizure, and examination of the suspect's computer data due to violations of domestic and international laws? | `Pre-search` |
| 35 | In which phase is a forensic analysis performed on the acquired digital evidence requested from various sources? | `Post-search` |
| 36 | Which phase involves presenting forensic artefacts and evidence with proper documentation in a court of law? | `Trial` |

## Key takeaways

- Evidence integrity is the whole case: hash + copy, work only on the forensic image, and verify matching hashes (SHA1 `d82f393a…`) before presenting anything in court.
- Never trust a file extension: `hideout.pdf` was a JPEG (magic bytes `FF D8 FF E1`) and another "document" was really a ZIP (`50 4B 03 04`) hiding the meetup notes and the `pandorasbox.zip` password.
- EXIF metadata is decisive evidence: camera models (ONEPLUS A6013, Mi 9 Lite), GPS coordinates and dates tie the suspect to the 2022 meetup and to the wider criminal enterprise (CSSC: 0days, Trojans, ransomware, backdoors, rootkits; over $1B profits in 2022).
- The stolen asset is the SwiftSpend Financial high-frequency-trading algorithm — the trade secret at the heart of the corporate-espionage charge — and the unsigned document names Mr. Giovanni Vittorio DeVentura as beneficiary.
- Chain of Custody is what makes digital evidence admissible: documentation, bagging, sealing, tagging and verified hashes at every handover.

## Sources

- Official room: https://tryhackme.com/room/caseb4dm755
