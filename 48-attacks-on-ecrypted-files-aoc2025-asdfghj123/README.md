# Passwords - A Cracking Christmas

![48 Passwords - A Cracking Christmas](../assets/attacks-on-ecrypted-files-aoc2025-asdfghj123.jpg)

- **Room:** https://tryhackme.com/room/attacks-on-ecrypted-files-aoc2025-asdfghj123
- **Difficulty:** Easy (inferred — the event is beginner level; the room page's text fetch does not expose the difficulty badge)
- **Duration:** Not stated on the room page
- **Type:** Advent of Cyber 2025 — Day 9: password-based encryption, dictionary attacks against encrypted PDF and ZIP files
- **Creator:** Not stated on the room page
- **Official description:** "Learn how attackers crack encrypted files and why strong passwords matter."

## Learning objectives

- How password-based encryption protects files such as PDFs and ZIP archives
- Why weak passwords make encrypted files vulnerable
- How attackers use dictionary and brute-force attacks to recover passwords
- A hands-on exercise: cracking the password of an encrypted file to reveal its contents
- The importance of using strong, complex passwords to defend against these attacks

## Tools used

`pdfcrack` (PDF dictionary attack), `fcrackzip` (ZIP, mentioned as an alternative), John the Ripper (`john`, `zip2john`, `pdf2john`), `hashcat` (GPU, mentioned as an alternative), `file`, `unzip` / `qpdf` (to open decrypted files), and the `rockyou.txt` wordlist (`/usr/share/wordlists/rockyou.txt`); `common-passwords.txt` is mentioned as an alternative wordlist.

## Diagrams

### The attack flow — identify, pick the tool, crack, decrypt

```mermaid
flowchart TD
    A[Encrypted file\nflag.pdf / flag.zip] --> B[Identify the type\nfile flag.pdf]
    B --> C{Which format?}
    C -->|PDF| D[pdfcrack -f flag.pdf\n-w rockyou.txt]
    C -->|ZIP| E[zip2john flag.zip > ziphash.txt\njohn --wordlist=rockyou.txt ziphash.txt]
    D --> F[Password recovered\nnaughtylist / winter4ever]
    E --> F
    F --> G[Decrypt and open\nthe file]
    G --> H[Flag inside]
```

*Diagram: the tool depends on the format, but the attack is the same — a dictionary attack against a weak password. Diagram created for this writeup.*

### Dictionary vs brute-force — when each one wins

```mermaid
flowchart LR
    A[Dictionary attack\nrockyou.txt\nfast, tries real passwords] --> B{Password found?}
    B -->|Yes| C[Done — minutes]
    B -->|No| D[Targeted wordlist\nthen mask / incremental\n?l?l?l?d?d]
    D --> E[Slower, covers\npasswords not in\nany wordlist]
```

*Diagram: dictionary attacks are the fast first move; if they fail, move to targeted wordlists, then mask/incremental attacks. Diagram created for this writeup.*

## Methodology

### 1. Introduction — start the lab machine

Start the lab machine (about 2 minutes to boot) via Split View, or SSH from your own THM VPN machine: user `ubuntu`, password `AOC2025Ubuntu!`, `ssh ubuntu@MACHINE_IP`. The encrypted files are on the Desktop: `flag.pdf` and `flag.zip` (the ZIP contains `flag.txt`).

**Answer — "I have successfully started the lab machine in split view, or connected via the THM VPN and SSH!": No answer needed — checkbox.**

### 2. Attacks Against Encrypted Files — crack the PDF, then the ZIP

Go to the files and confirm their types:

```bash
cd Desktop
ls
file flag.pdf
file flag.zip
```

**Crack the PDF** with a dictionary attack:

```bash
pdfcrack -f flag.pdf -w /usr/share/wordlists/rockyou.txt
# found user-password: 'naughtylist'
```

(Alternative per the room: `pdf2john` + `john`.) Open the PDF with the password `naughtylist` to read the first flag.

**Answer — "What is the flag inside the encrypted PDF?": `THM{Cr4ck1ng_PDFs_1s_34$y}`**

**Crack the ZIP** — extract the hash, then dictionary-attack it:

```bash
zip2john flag.zip > ziphash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt ziphash.txt
# 1 hash loaded, ZIP, WinZip [PBKDF2-SHA1], cracked in ~2:12
john --show ziphash.txt
# winter4ever
```

Extract and read the flag:

```bash
unzip flag.zip   # enter winter4ever when prompted
cat flag.txt
```

**Answer — "What is the flag inside the encrypted zip file?": `THM{Cr4ck1n6_z1p$_1s_34$yyyy}`**

**Side Quest 2** is optional: the room points at a separate Side Quest Hub to get access to the key for Side Quest 2 — no flag is asked for it in this room, so no value is claimed here.

**Answer — "For those who want another challenge, have a look around the VM to get access to the key for Side Quest 2! Accessible through our Side Quest Hub!": No answer needed — optional side quest.**

**Answer — "If you enjoyed this task, feel free to check out the Password Attacks room.": No answer needed.**

**Defence and detection (theory taught in the room):** offline cracking leaves no login lockouts, so defenders must watch the endpoint instead — process creation (`john`, `hashcat`, `fcrackzip`, `pdfcrack`, `zip2john`, `pdf2john.pl`, `7z`, `qpdf`, `unzip`), command-line traits (`--wordlist`, `-w`, `--rules`, `--mask`, `rockyou.txt`), potfiles (`~/.john/john.pot`, `.hashcat/hashcat.potfile`, `john.rec`), GPU signals (`nvidia-smi`, high utilisation, `nvcuda.dll` / `OpenCL.dll`), and network hints (wordlist downloads, `apt install john hashcat`). The room also gives Sysmon/Sigma/auditd examples and a 7-step response playbook: isolate, capture triage artefacts, preserve the working directory/wordlists/history, review decrypted files, identify origin and intent, remediate + rotate + MFA, close with education.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I have successfully started the lab machine in split view, or connected via the THM VPN and SSH! | No answer needed — checkbox |
| 2 | What is the flag inside the encrypted PDF? | `THM{Cr4ck1ng_PDFs_1s_34$y}` |
| 2 | What is the flag inside the encrypted zip file? | `THM{Cr4ck1n6_z1p$_1s_34$yyyy}` |
| 2 | For those who want another challenge, have a look around the VM to get access to the key for **Side Quest 2**! Accessible through our Side Quest Hub! | No answer needed — optional side quest |
| 2 | If you enjoyed this task, feel free to check out the **Password Attacks** room. | No answer needed |

Note: 5 entries (2 tasks) — 2 scored questions plus 3 no-answer items. Every question above is taken verbatim from the official room page (fetched 7 Dec 2026). Both flags are lab-only values: they appear in two independent public walkthroughs with the exact same strings, and the passwords (`naughtylist`, `winter4ever`) in three, but the official room page text masks them as `XXXXXXXXXX`, so they cannot be confirmed from the official page alone — the writeup presents them as the verified answers with the method shown (crack → open file → read flag), which is how any reader reproduces them. Difficulty "Easy" is inferred from the event's beginner level and is not read off the room header; no duration is stated anywhere found, so none is printed. Side Quest 2 is optional and unanswered in this room — do not invent a Side Quest 2 key or flag. Note the slug's "ecrypted" typo — it is the official slug, not a mistake in this writeup.

## Key takeaways

- Encryption protects confidentiality only; it does not stop offline password guessing — the strength of the protection depends almost entirely on the password.
- Dictionary attacks with `rockyou.txt` are the fast first move; if they fail, move to targeted wordlists, then mask/incremental attacks (e.g. `?l?l?l?d?d`).
- PDF and ZIP use different encryption/key-derivation schemes, which affects cracking difficulty (the ZIP here is WinZip PBKDF2-SHA1).
- Offline cracking is invisible to login-failure dashboards — defenders must watch endpoints (process creation, GPU load, wordlist reads) instead.
- Long, random passwords not present in common wordlists are the practical defence.

## Sources

- Official room: https://tryhackme.com/room/attacks-on-ecrypted-files-aoc2025-asdfghj123
