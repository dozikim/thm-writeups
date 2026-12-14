# Offensive Security Intro

![85 Offensive Security Intro](../assets/offensivesecurityintrokKx12.jpg)

- **Room:** https://tryhackme.com/room/offensivesecurityintrokKx12
- **Difficulty:** Easy
- **Duration:** 5 min
- **Type:** Walkthrough — guided hands-on lab, hack your first website (FakeBank) in a virtual desktop
- **Creator:** Not stated on the room page
- **Official description:** "Hack your first website (legally in a safe environment) and experience an ethical hacker's job."

## Learning objectives

- Distinguish offensive security (simulating an attacker) from defensive security (keeping attackers out and responding).
- Start a virtual-desktop lab and read a target web application.
- Use `dirb` to brute-force hidden, unlinked web pages.
- Exploit an unauthenticated hidden admin page — broken access control — and understand why it must require login.

## Tools used

The room's virtual desktop with a simulated browser (FakeBank opens automatically) and a terminal running `dirb` against `http://fakebank.thm`.

## Diagrams

### The attack chain — enumeration finds the page, the page is the vulnerability

```mermaid
flowchart LR
    A[Virtual desktop<br/>FakeBank opens] --> B[Account 8881]
    B --> C[dirb<br/>brute-force dirs]
    C --> D[Hidden page<br/>/bank-transfer]
    D --> E[Unauthenticated<br/>deposit form]
    E --> F[Deposit $2000+<br/>balance positive]
    F --> G[BANK-HACKED]
```

*Diagram: directory enumeration finds the hidden admin page; the missing login check on that page is the whole vulnerability. Diagram created for this writeup.*

### Hidden is not secure

```mermaid
flowchart TD
    A[Any visitor] -->|no login required| B[/bank-transfer<br/>admin form]
    B --> C[Choose account 8881<br/>+ any amount]
    C --> D[Money moves<br/>no authorisation]
    D --> E[Fix: require login<br/>+ check ownership]
```

*Diagram: obscurity is not an access control — the fix is authentication and authorisation, not a harder-to-guess URL. Diagram created for this writeup.*

## Methodology

### 1. Think like a Hacker!

Offensive security is about thinking like an attacker to find weaknesses before real hackers do; defensive security keeps hackers out and responds when something goes wrong. In this room you hack your first website in a safe, legal environment to see how ethical hackers operate.

**Answer: `Offensive Security`.**

### 2. Starting the Lab

Start the virtual desktop. A browser automatically opens displaying **FakeBank**, a fake banking application — the target. Read the account number from the dashboard.

**Answer: `8881`.**

### 3. Find Hidden Pages

The goal is to find a weakness in FakeBank; one common mistake is leaving hidden pages accessible. Open the terminal on the virtual desktop and brute-force the directory structure with `dirb`:

```bash
dirb http://fakebank.thm
```

Output lines starting with `+` are pages that have been found. Dirb finds two URLs: `http://fakebank.thm/images` and one hidden admin page.

**Answer: `http://fakebank.thm/bank-transfer`.**

### 4. Attack the Admin Page

In the simulated desktop's browser, append `/bank-transfer` to the FakeBank URL. The hidden admin panel lets you add money to an account with no login or authentication at all. Use account number **8881**, deposit **$2000** (or more), then return to the account page and confirm the balance is now positive. A pop-up with green text appears.

**Answer: `BANK-HACKED`.**

That is the whole exploit: an unauthenticated function that moves money. In a real engagement this is broken access control — the fix is to require authentication on the transfer page and check that the logged-in user owns the account being credited.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Which term describes simulating a hacker's actions to find weaknesses? | `Offensive Security` |
| 2 | What is the bank account number in the FakeBank application? | `8881` |
| 3 | Dirb found one URL, `http://fakebank.thm/images`. What is the other hidden URL? | `http://fakebank.thm/bank-transfer` |
| 4 | When your balance turns positive, a pop-up with green text appears. Enter the green words as the answer (ALL CAPS) | `BANK-HACKED` |

Note: 4 entries (4 tasks), all scored. Verification: slug `offensivesecurityintrokKx12`, Easy, 5 min, 4 tasks / 4 questions verified against Bharat's completed-list card (2026-12-14) — the progress list's "15 min" for this entry was stale; the completed card and room search both show 5 min. The official room page confirms all four questions in order, the `dirb http://fakebank.thm` command, account `8881`, and the `/bank-transfer` page; the final `BANK-HACKED` text comes from a walkthrough of the identical-content sibling slug (no walkthrough mentions this exact slug). The room text calls the tool `dirbuster` once but instructs `dirb`, which is what the question asks about. This is a distinct room from the earlier `introtooffensivesecurity` writeup in this repo (Gobuster, transfer from another account, careers task) — same FakeBank scenario, different slug and task set.

## Key takeaways

- **Offensive security is an attacker mindset used defensively** — find weaknesses before real hackers do, only with permission or in legal labs.
- **Unlinked does not mean protected** — hidden admin pages fall to directory brute-forcing with common wordlists (`dirb`).
- **The core flaw is broken access control** — a sensitive money-transfer page reachable and usable without authentication; obscurity is not a fix.
- **Enumeration first** — on almost every web test, finding the pages nobody linked to is where the interesting functionality hides.

## Sources

- Official room: https://tryhackme.com/room/offensivesecurityintrokKx12
