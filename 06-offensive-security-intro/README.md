# Offensive Security Intro

![06 Offensive Security Intro](../assets/offensive-security-intro.jpg)

- **Room:** https://tryhackme.com/room/introtooffensivesecurity
- **Difficulty:** Easy
- **Type:** Walkthrough — hands-on lab, hack your first website (FakeBank)
- **Official description:** "Understand what Offensive Security entails, and practice breaking into computer systems by exploiting applications and networks."

## Learning objectives

- Understand the offensive security mindset — simulate a hacker's actions to find weaknesses before malicious actors do
- Perform directory enumeration to discover hidden, unlinked web pages
- Identify and exploit broken access control — an unauthenticated admin page that anyone can use
- Follow the basic penetration-testing workflow: reconnaissance → enumeration → exploitation → reporting

## Tools used

dirb (directory brute-forcing), web browser, TryHackMe AttackBox / Kali VM, FakeBank (the room's simulated bank application at `http://fakebank.thm`)

## Diagrams

### The attack chain — enumeration finds the page, the page is the vulnerability

```mermaid
flowchart LR
    A[Deploy FakeBank\naccount 8881] --> B[dirb\nbrute-force dirs]
    B --> C[Hidden page\n/bank-transfer]
    C --> D[Unauthenticated\ntransfer form]
    D --> E[Transfer $2000\nto 8881]
    E --> F[Balance positive\nBANK-HACKED]
```

*Diagram: enumeration finds the hidden page; the missing access control on that page is the vulnerability. Diagram created for this writeup.*

### Broken access control — the admin function has no login check

```mermaid
flowchart TD
    A[Any visitor] -->|no login required| B[/bank-transfer\nadmin form]
    B --> C[Choose any account\n+ any amount]
    C --> D[Money moves\nno authorisation]
    D --> E[Fix: require login\n+ check ownership]
```

*Diagram: the transfer page never checks who you are or whether the account is yours — that missing check is the whole vulnerability. Diagram created for this writeup.*

## Methodology

### 1. Think like a hacker

Offensive security means simulating a hacker's actions to find weaknesses in a system before a real attacker does. It is the opposite of defensive security, which protects and monitors. The mindset: "to outsmart a hacker, you need to think like one."

**Answer — the term for simulating a hacker's actions to find weaknesses: `Offensive Security`**

### 2. Start the lab and find your account

Deploy the machine. TryHackMe opens a split-screen lab with the FakeBank web application. Open your account dashboard and note your bank account number.

**Answer — bank account number: `8881`**

### 3. Find hidden pages with dirb

The bank's site only links to a few pages, but web applications often have unlinked pages — admin panels, transfer forms, backups. Brute-force the directory structure with `dirb`:

```bash
dirb http://fakebank.thm
```

`dirb` fires a wordlist of common paths at the site and reports the response codes. Lines marked with `+` are discovered pages. Alongside `/images`, it reveals one more hidden URL.

**Answer — the other hidden URL: `http://fakebank.thm/bank-transfer`**

### 4. Attack the admin page

Open `http://fakebank.thm/bank-transfer` in the browser. It is an administrative transfer form — and it asks for no login or authentication at all. Anyone who finds the URL can use it.

1. Select your account number: **8881**
2. Set an amount to deposit — at least **$2000** — and submit
3. Go back to your account page: the balance turns positive and a pop-up appears with green text

**Answer — the green words in the pop-up (ALL CAPS): `BANK-HACKED`**

That is the whole exploit: an unauthenticated function that moves money. In a real engagement this would be reported as broken access control — the fix is to require authentication on the transfer page and to check that the logged-in user actually owns the account being credited.

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Which term describes simulating a hacker's actions to find weaknesses? | `Offensive Security` |
| 2 | Deploy the machine and open the FakeBank application | No answer needed — deploy and open the lab |
| 3 | What is the bank account number in the FakeBank application? | `8881` |
| 4 | Dirb found one URL, `http://fakebank.thm/images`. What is the other hidden URL? | `http://fakebank.thm/bank-transfer` |
| 5 | When your balance turns positive, a pop-up with green text appears. Enter the green words as the answer (ALL CAPS) | `BANK-HACKED` |

## Key takeaways

- Directory enumeration is a first step on almost every web test: unlinked pages like `/bank-transfer` are where the interesting functionality hides, and tools like `dirb`/`gobuster` find them in seconds.
- Broken access control needs no clever exploit — the transfer form simply never checked who was using it. Missing authentication on a sensitive function is a complete vulnerability on its own.
- The room's workflow is the penetration-testing workflow in miniature: recon (find the app), enumeration (dirb), vulnerability discovery (unauthenticated admin page), exploitation (the $2000 transfer), and the implied final step — reporting it so it gets fixed.
- Note: this room was reworked in 2026 — the current version uses `dirb` and the `/bank-transfer` page. Older walkthroughs show `gobuster` and a `/bankdeposit` page; the account number (`8881`) and final answer (`BANK-HACKED`) are the same in both versions.

## Sources

- Official room: https://tryhackme.com/room/introtooffensivesecurity
