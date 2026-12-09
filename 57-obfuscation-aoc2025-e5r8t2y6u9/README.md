# Obfuscation - The Egg Shell File

![57 Obfuscation - The Egg Shell File](../assets/obfuscation-aoc2025-e5r8t2y6u9.jpg)

- **Room:** https://tryhackme.com/room/obfuscation-aoc2025-e5r8t2y6u9
- **Difficulty:** Medium
- **Duration:** 30 min
- **Type:** Advent of Cyber 2025 — Day 18: recognising and reversing obfuscation in a PowerShell script
- **Creator:** Not stated on the room page
- **Official description:** "McSkidy keeps her focus on a particular alert that caught her interest: an email posing as northpole-hr."

## Learning objectives

- Learn about obfuscation, why and where it is used.
- Learn the difference between encoding, encryption, and obfuscation.
- Learn about obfuscation and the common techniques.
- Use CyberChef to recover plaintext safely.

## Tools used

CyberChef for decoding and re-encoding, a text editor (Visual Studio Code) to edit `SantaStealer.ps1` on the lab machine's Desktop, and Windows PowerShell to run the edited script inside the isolated VM. The script is only ever run in the lab, after reading what it does.

## Diagrams

### Recognising the technique from its shape

```mermaid
flowchart TD
    A[Unreadable string] --> B{Words look one letter off,\nspaces intact?}
    B -->|Yes| C[ROT1 / ROT13]
    B -->|No| D{Alphanumeric, maybe + or /,\nends in = or ==?}
    D -->|Yes| E[Base64]
    D -->|No| F[Same length as plaintext,\nrandom symbols?]
    F --> G[XOR with a key]
    C --> H[CyberChef: ROT13 / brute force]
    E --> I[CyberChef: From Base64]
    G --> J[CyberChef: XOR with the key]
```

*Diagram: visual clues usually identify the layer before any tool is opened. Diagram created for this writeup.*

### Two flags, two directions

```mermaid
flowchart LR
    A[SantaStealer.ps1] --> B[Base64 C2 URL]
    B -->|From Base64| C[Decoded URL\ninto the script]
    C --> D[Run script\nfirst flag]
    D --> E[Plaintext API key]
    E -->|XOR 0x37, then To Hex| F[Obfuscated hex\ninto the script]
    F --> G[Run script again\nsecond flag]
```

*Diagram: the first half deobfuscates, the second half obfuscates — the same operations in reverse. Diagram created for this writeup.*

## Methodology

The story: an email posing as northpole-hr caught McSkidy's attention. She extracted a PowerShell script from the attachment and put it on an isolated VM; the job is to understand its obfuscation well enough to complete it safely.

### 1. Introduction — start the machine

Start the lab machine (split view, or RDP as `Administrator`) and continue to the next task.

**Answer — "Start the lab machine and continue with the next task.": No answer needed — checkbox.**

### 2. Obfuscation & Deobfuscation

Obfuscation makes data hard to read and analyse so it slips past simple detection — a tool that blocks a file containing a known bad string never sees that string if it is shifted, encoded or XORed. It is not encryption: there is no secret key protecting it, only obscurity, and anyone who recognises the technique can reverse it.

**The common techniques.** ROT1 shifts each letter forward by one (`carrot coins go brr` becomes `dbsspu dpjot hp css`); ROT13 shifts by thirteen, turning `the` into `gur` and `and` into `naq`, with spaces untouched. Base64 turns bytes into alphanumeric text with occasional `+` or `/`, often ending in `=` or `==`. XOR combines each byte with a key byte: the output is the same length as the input but looks like random symbols. CyberChef's Magic operation can guess common layers automatically, but custom XOR keys and unusual stacks still need manual work. Layered obfuscation is reversed in the opposite order it was applied — the room's example is gzip, then XOR with `x`, then Base64, so reversal is From Base64, XOR with `x`, Gunzip.

**Part 1 — deobfuscate the C2 URL.** Open `SantaStealer.ps1` from the Desktop and find the "Start here" section. The script holds a Base64 value:

```powershell
$C2B64 = "aHR0cHM6Ly9jMi5ub3J0aHBvbGUudGhtL2V4Zmls"
```

Put it in CyberChef with a **From Base64** operation:

```text
https://c2.northpole.thm/exfil
```

Assign the decoded URL where the comments direct, save, and run the script from PowerShell:

```powershell
cd .\Desktop\
.\SantaStealer.ps1
```

**Answer — "What is the first flag you get after deobfuscating the C2 URL and running the script?": `THM{C2_De0bfuscation_29838}`**

**Part 2 — obfuscate the API key.** Now the direction flips: the script needs the API key hidden the way an attacker would hide it. The plaintext key is `CANDY-CANE-API-KEY`. In CyberChef, build the recipe **XOR** (key `37`, key format HEX — a single byte `0x37`) followed by **To Hex** (delimiter None):

```text
747679736e1a747679721a76677e1a7c726e
```

That hex goes into the script's decode call, so the plaintext key never appears in the file:

```powershell
$ObfAPIKEY = Invoke-XorDecode -Hex "747679736e1a747679721a76677e1a7c726e" -Key 0x37
```

Save and run the script again:

```powershell
cd .\Desktop\
.\SantaStealer.ps1
```

**Answer — "What is the second flag you get after obfuscating the API key and running the script again?": `THM{API_Obfusc4tion_ftw_0283}`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Start the lab machine and continue with the next task. | No answer needed — checkbox |
| 2 | What is the first flag you get after deobfuscating the C2 URL and running the script? | `THM{C2_De0bfuscation_29838}` |
| 2 | What is the second flag you get after obfuscating the API key and running the script again? | `THM{API_Obfusc4tion_ftw_0283}` |
| 2 | If you want to learn more about Obfuscation, check out our Obfuscation Principles room! | No answer needed — checkbox |

Note: 4 entries (2 tasks) — 2 scored questions plus 2 no-answer items. Both flags and their question wording agree across two independent walkthroughs, and the intermediate values were verified directly: the Base64 decodes to the C2 URL above, and XORing `CANDY-CANE-API-KEY` with `0x37` gives exactly the hex shown (XORing it back returns the key). The exact script lines (`$C2B64`, `Invoke-XorDecode`) are detailed in one walkthrough and corroborated in process by another, so treat the syntax as lab-verifiable rather than quoted. The final Obfuscation Principles checkbox is listed by one walkthrough; the other omits it. Difficulty Medium and 30 minutes are from the completed-rooms card.

## Key takeaways

- **Obfuscation is obscurity, not encryption** — no secret key protects it; recognising the technique is enough to reverse it.
- **Shape gives the technique away** — one-letter-off words mean ROT, `=` padding means Base64, same-length symbol soup means XOR.
- **CyberChef recipes are reversible pipelines** — From Base64 to decode, XOR then To Hex to hide; layered stacks unwind in reverse order.
- **Attackers hide indicators, not just payloads** — a Base64 C2 URL and an XORed API key keep plain strings out of the file where scanners look for them.
- **Read before you run** — the script was completed and executed only inside an isolated lab VM, after understanding each part.

## Sources

- Official room: https://tryhackme.com/room/obfuscation-aoc2025-e5r8t2y6u9
