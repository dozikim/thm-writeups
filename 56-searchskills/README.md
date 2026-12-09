# Search Skills

![56 Search Skills](../assets/searchskills.jpg)

- **Room:** https://tryhackme.com/room/searchskills
- **Difficulty:** Easy
- **Duration:** 15 min on the room page (the completed-rooms card shows 60 min — the room page value is used here)
- **Type:** Cyber Security 101 — Start Your Cyber Security Journey: using specialised search services and technical documentation, with in-browser simulations and no target machine
- **Creator:** Not stated on the room page
- **Official description:** "Learn to efficiently search the Internet and use specialised services and technical docs for information"

## Learning objectives

- Know where to search, not just what to search for, for offensive and defensive work.
- Use Shodan-style host and banner search with query filters such as `country:`, `port:`, `org:` and `hostname:`.
- Triage a suspicious file with VirusTotal-style multi-vendor consensus, and understand its limits.
- Read a CVE record: the `CVE-YEAR-NUMBER` format, CVSS scoring, and where exploits and proofs of concept live.
- Use official product and tool documentation and Linux `man` pages as the first stop.
- Mine GitHub for proofs of concept and reports, while verifying code before executing it.

## Tools used

The room's own simulations: **TryScanMe** (a Shodan-style host search), **TryDetectMe** (a VirusTotal-style file report), the TryHackMe Vulnerability Database, a simulated Linux terminal for `man` pages, and a simulated GitHub repository. No AttackBox or target machine is needed, and the data inside the simulations is fictional training data — it will not reproduce on the real Shodan or VirusTotal.

## Diagrams

### Pick the search surface that matches the question

```mermaid
flowchart TD
    A[What do I need to know?] --> B[Which hosts expose a service?]
    A --> C[Is this file dangerous?]
    A --> D[How bad is this vulnerability?]
    A --> E[How does this command work?]
    A --> F[Is there a proof of concept?]
    B --> G[Shodan / TryScanMe]
    C --> H[VirusTotal / TryDetectMe]
    D --> I[CVE record + CVSS]
    E --> J[Official docs / man page]
    F --> K[GitHub — verify before running]
```

*Diagram: the skill is choosing the right index for the question, then verifying what it returns. Diagram created for this writeup.*

### The room's five practicals

```mermaid
flowchart LR
    A[TryScanMe\nsearch apache] --> B[TryDetectMe\ninvoice_payment.exe]
    B --> C[Vuln DB\nCVE-2026-1337]
    C --> D[man nc\nEXAMPLES section]
    D --> E[GitHub repo\nREADME + script]
```

*Diagram: each task is one search surface, ending with the script that demonstrates the vulnerability. Diagram created for this writeup.*

## Methodology

This room has been restructured: the live version is six practical tasks built around simulations. Older walkthroughs describe a different, eight-task room (general search operators, social media, news) — those answers do not belong to the current room, so everything below follows the live tasks.

### 1. Introduction

The premise: information is abundant, which is exactly the problem. Security work rewards knowing which specialised service answers which kind of question, and checking a result before trusting it.

**Answer — "I'm ready to begin!": No answer needed — checkbox.**

### 2. Shodan (TryScanMe) — search hosts, not pages

Shodan indexes internet-connected devices and service banners — servers, routers, webcams, industrial systems — rather than web pages. A query like `apache 2.4.1` matches that string in service headers, and filters narrow it down: `country:IE`, `port:22`, `hostname:fakebank.thm`. In the simulation, search:

```text
apache
```

Open the first entry and read the domain associated with the address in the question.

**Answer — "What domain is associated with the IP address `185.243.115.47`?": `tryhackme.thm`**

### 3. VirusTotal (TryDetectMe) — vendor consensus, not proof

VirusTotal checks a file, URL, domain or hash against many antivirus engines at once. The value is consensus: one vendor flagging a file may be a false positive, dozens flagging it is a strong signal — but the room stresses the result is not foolproof, especially for new or targeted malware no vendor has seen yet. In the simulation, search:

```text
invoice_payment.exe
```

The total number of vendors that identified the file as dangerous is shown at the top of the report page.

**Answer — "How many security vendors have identified the file as dangerous?": `52`**

### 4. Vulnerability Databases (CVE) — read the record, check the score

Every known vulnerability gets a CVE identifier in `CVE-YEAR-NUMBER` format, and a CVSS score that summarises severity from impact, complexity and availability. ExploitDB and public proofs of concept are linked from the same ecosystem. In the room's database, search the fictitious record:

```text
CVE-2026-1337
```

Its CVSS score is 10/10, the top of the scale.

**Answer — "What CVSS (Common Vulnerability Scoring System) classification did the vulnerability get?": `Critical`**

### 5. Technical Documentation (MAN) — the manual is the source

Before trusting a blog post about a command, read its official documentation. On Linux that is the `man` page:

```bash
man nc
```

Scroll to the EXAMPLES section at the bottom. The example for opening a connection to a host shows the bare form of the command with the host and port.

**Answer — "What is the example command?": `nc host.example.com 42`**

### 6. GitHub — find the PoC, verify before running

Proofs of concept and researcher reports usually land on GitHub first. The room's simulated repository for the fictitious CVE contains a README describing the vulnerability and one script that demonstrates it. The habit that matters: read the code before executing anything — fake or malicious PoCs are a real attack vector against researchers.

**Answer — "What is the name of the script in the repository that will demonstrate the vulnerability?": `exploit.py`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I'm ready to begin! | No answer needed — checkbox |
| 2 | What domain is associated with the IP address `185.243.115.47`? | `tryhackme.thm` |
| 3 | How many security vendors have identified the file as dangerous? | `52` |
| 4 | What CVSS (Common Vulnerability Scoring System) classification did the vulnerability get? | `Critical` |
| 5 | What is the example command? | `nc host.example.com 42` |
| 6 | What is the name of the script in the repository that will demonstrate the vulnerability? | `exploit.py` |

Note: 6 entries (6 tasks) — 5 scored questions plus 1 no-answer item, matching the live room. **Verify in lab:** the five answers live only inside the room's simulations and are single-sourced from one public walkthrough of the restructured room, so re-run each simulation to confirm them in your own session — search `apache` in TryScanMe, `invoice_payment.exe` in TryDetectMe, `CVE-2026-1337` in the vulnerability database, `man nc` in the terminal, and open the simulated GitHub repository. Two exact forms are the least certain: the CVSS question asks for a "classification" (the record scores 10/10, so `Critical` is the classification; if the checker wants the number, try `10`), and the simulated `man nc` example is the bare `nc host.example.com 42`, whereas real netcat man pages show longer forms such as `nc -p 31337 -w 5 host.example.com 42` — trust the simulation, not the real man page. `CVE-2026-1337` is fictitious in the room; do not import data from any real record with that ID. Difficulty Easy and the 15-minute duration are from the room page; the completed-rooms card shows 60 minutes, a discrepancy noted above.

## Key takeaways

- **Choose the index that matches the question** — hosts on Shodan, files on VirusTotal, severity in the CVE record, usage in the man page, PoCs on GitHub.
- **Consensus is evidence, not proof** — many vendors flagging a file is a strong signal, but a clean VirusTotal result does not make a new file safe.
- **CVSS turns a record into a priority** — a 10/10 Critical score means patch or mitigate before anything else.
- **Official documentation beats summaries** — `man <command>` and vendor docs are the first stop, blog posts the second.
- **Never run a PoC unread** — fake exploits targeting researchers are a known trick; read the script first.
- **Simulated data stays simulated** — the room's IP, file and CVE are fictional; the workflow, not the values, is what transfers to real services.

## Sources

- Official room: https://tryhackme.com/room/searchskills
