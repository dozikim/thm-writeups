# YARA Rules - YARA mean one!

![51 YARA Rules - YARA mean one!](../assets/yara-aoc2025-q9w1e3y5u7.jpg)

- **Room:** https://tryhackme.com/room/yara-aoc2025-q9w1e3y5u7
- **Difficulty:** Easy (beginner level per walkthroughs; the room page's text fetch does not expose the difficulty badge)
- **Duration:** Not stated on the room page
- **Type:** Advent of Cyber 2025 — Day 13: writing YARA rules to detect malware patterns and extract a hidden message
- **Creator:** Not stated on the room page
- **Official description:** "Learn how YARA rules can be used to detect anomalies."

## Learning objectives

- Understand the basic concept of YARA.
- Learn when and why we need to use YARA rules.
- Explore different types of YARA rules.
- Learn how to write YARA rules.
- Practically detect malicious indicators using YARA.

## Tools used

The YARA command-line tool (`yara`) in the target VM / AttackBox, plus a text editor (`nano`) to write the rule files. The challenge data lives in `/home/ubuntu/Downloads/easter`. Useful flags: `-r` (scan directories recursively) and `-s` (print the strings that matched). `man yara` documents the rest. No nmap, SSH, or web exploitation is needed.

## Diagrams

### A YARA rule — three parts, one decision

```mermaid
flowchart TD
    A[rule name] --> B[meta\nwho wrote it, why, when]
    A --> C[strings\ntext, hex, or regex\nclues to search for]
    A --> D[condition\nwhen the rule fires:\nany of them, all of them,\nlogic, filesize ...]
    C --> E[Modifiers shape the match:\nnocase, wide, ascii,\nxor, base64]
    D --> F[Match = file flagged\nNo match = file ignored]
```

*Diagram: meta documents the rule, strings describe the evidence, the condition decides. Diagram created for this writeup.*

### From hidden code words to McSkidy's message

```mermaid
flowchart LR
    A[Images in\n/home/ubuntu/Downloads/easter] --> B["Rule: $code = /TBFC:[A-Za-z0-9]+/"]
    B --> C["yara -r -s rule.yar\neaster/"]
    C --> D[5 images match\none TBFC: code word each]
    D --> E[Order the code words\nin ascending order]
    E --> F[Decoded message:\nFind me in HopSec Island]
```

*Diagram: one regex dragnet pulls a code word out of each matching image, and the ordering turns the fragments into the message. Diagram created for this writeup.*

## Methodology

The story: McSkidy has gone missing, but she is still helping The Best Festival Company (TBFC) blue team. She sent a folder of images that look like Easter preparations, but they hide a message sent through the crisis communication process: a YARA rule must trigger on a keyword followed by a code word, and after extracting all the code words in ascending order the message can be decoded.

### 1. Introduction — start the machine

Start the target VM (about 2 minutes to boot). In the VM, the folder McSkidy sent is already downloaded to `/home/ubuntu/Downloads/easter` — that is the directory every YARA rule in this room runs against.

**Answer — "Let's go!": No answer needed — checkbox.**

### 2. YARA Rules — learn the language, then hunt with it

YARA is a pattern-matching tool defenders use to identify and classify malware by searching for unique patterns — the digital fingerprints left behind by attackers. Instead of waiting for antivirus vendors to update signatures, you write your own rules describing what "bad" looks like.

**The anatomy of a rule.** Every rule has three parts:

```
rule TBFC_KingMalhare_Trace
{
    meta:
        author = "Defender of SOC-mas"
        description = "Detects traces of King Malhare's malware"
        date = "2025-10-10"
    strings:
        $s1 = "rundll32.exe" fullword ascii
        $s2 = "msvcrt.dll" fullword wide
        $url1 = /http:\/\/.*malhare.*/ nocase
    condition:
        any of them
}
```

- **meta** — documentation: author, description, date. Optional but strongly recommended when you maintain hundreds of rules.
- **strings** — the clues: text strings, hex byte sequences, or regular expressions.
- **condition** — the trigger logic: a single string, `any of them`, `all of them`, boolean logic (`($s1 or $s2) and not $benign`), or file properties such as `filesize < 700KB`.

**String types and modifiers.** Text strings are ASCII and case-sensitive by default; modifiers change that: `nocase` (ignore case), `wide` / `ascii` (Unicode vs single-byte), `xor` (check all single-byte XOR variations), `base64` / `base64wide` (match the encoded form). Hex strings match raw bytes, e.g. `{ 4D 5A 90 00 }` for the MZ header of a Windows executable. Regex strings match flexible patterns, e.g. `/powershell.*-enc\s+[A-Za-z0-9+/=]+/ nocase` — powerful, but a broad regex can slow a scan.

**Study use case — IcedID.** The room walks through a worked example: Malhare's IcedID credential-stealing trojan shares the MZ header and a small size across its loaders, so the analysts wrote:

```
rule TBFC_Simple_MZ_Detect
{
    meta:
        author = "TBFC SOC L2"
        description = "IcedID Rule"
        date = "2025-10-10"
        confidence = "low"
    strings:
        $mz   = { 4D 5A }                        // "MZ" header (PE file)
        $hex1 = { 48 8B ?? ?? 48 89 }            // malicious binary fragment
        $s1   = "malhare" nocase                 // story / IOC string
    condition:
        all of them and filesize < 10485760     // < 10MB size
}
```

Run on a host it flags one file: `C:\Users\WarevilleElf\AppData\Roaming\TBFC_Presents\malhare_gift_loader.exe`. The two flags that matter for the practical task come from `man yara`: `-r` scans directories recursively, `-s` prints the strings found in matching files.

**The practical task — extract McSkidy's message.** The blue team must search for the keyword `TBFC:` followed by an ASCII alphanumeric keyword across `/home/ubuntu/Downloads/easter`. Static string matching is not enough — the code word changes per image — so the rule needs a regex:

```
rule Extract_McSkidy_Message
{
    meta:
        author = "TBFC Blue Team"
        description = "Extracts McSkidy's message fragments"
        date = "2025-10-10"
    strings:
        $code = /TBFC:[A-Za-z0-9]+/ ascii
    condition:
        $code
}
```

Run it recursively and print the matches:

```bash
cd ~/Downloads
nano extract_message.yar        # paste the rule above, save and exit
yara -r -s extract_message.yar /home/ubuntu/Downloads/easter/
```

A first, simpler pass with just the literal string answers the count question:

```bash
# detect_tbfc.yar — strings: $keyword = "TBFC" ascii, condition: $keyword
yara -r detect_tbfc.yar /home/ubuntu/Downloads/easter/
```

Five images match. The `-s` output of the regex rule gives one `TBFC:<code>` fragment per matching image. Arrange the code words in ascending order (the room's crisis communication process) and they decode to McSkidy's message.

**Answer — "How many images contain the string TBFC?": `5`**

**Answer — "What regex would you use to match a string that begins with `TBFC:` followed by one or more alphanumeric ASCII characters?": `/TBFC:[A-Za-z0-9]+/`**

**Answer — "What is the message sent by McSkidy?": `Find me in HopSec Island`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Let's go! | No answer needed — checkbox |
| 2 | How many images contain the string TBFC? | `5` |
| 2 | What regex would you use to match a string that begins with `TBFC:` followed by one or more alphanumeric ASCII characters? | `/TBFC:[A-Za-z0-9]+/` |
| 2 | What is the message sent by McSkidy? | `Find me in HopSec Island` |

Note: 4 entries (2 tasks) — 3 scored questions plus 1 no-answer item. Every question above is taken verbatim from the official room page (fetched 8 Dec 2026) and the room text reproduced in the walkthroughs. All three scored answers agree across three independent walkthroughs (CrackingStation, Narayan Regmi on Medium, fazal-sec on Medium), with motasem-notes and a dev.to writeup agreeing on the regex. **Regex spelling:** two walkthroughs print the answer with the surrounding slashes (`/TBFC:[A-Za-z0-9]+/`); one prints it bare (`TBFC:[a-zA-Z0-9]+`) — the character class is identical either way, but submit the slashed form the room expects. **Ordering:** the room's story says to extract the code words "in ascending order"; one walkthrough instead orders them by the images' creation order — both give the same decoded message. The individual `TBFC:<code>` fragments are not published in any walkthrough, only the decoded message, so re-run `yara -r -s extract_message.yar /home/ubuntu/Downloads/easter/` to list them in your own lab if you want to see each fragment. Difficulty "Easy" is the beginner level stated by a walkthrough; the room page's text fetch does not expose the difficulty badge, and no duration is stated anywhere found, so none is printed.

## Key takeaways

- **Write your own signatures** — waiting for antivirus vendors to update theirs is a losing strategy against custom malware; YARA lets defenders define what "bad" looks like.
- **A rule is meta + strings + condition** — documentation, evidence, and the trigger logic that decides when a file is flagged.
- **Regex turns a fixed string into a dragnet** — `TBFC:` alone finds the images, but `/TBFC:[A-Za-z0-9]+/` extracts the changing code word from each one.
- **Modifiers defeat simple obfuscation** — `nocase`, `wide`, `xor`, and `base64` catch the same indicator disguised by case tricks, encoding, or Unicode.
- **Conditions control false positives** — `any of them` casts wide, `all of them` plus a `filesize` bound narrows the net to the real loader.
- **`-r` and `-s` are the working pair** — recurse through a directory, then print the matching strings so the evidence, not just the filenames, comes back.

## Sources

- Official room: https://tryhackme.com/room/yara-aoc2025-q9w1e3y5u7
