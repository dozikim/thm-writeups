# Room 404

![120 Room 404](../assets/hh-room404-804573bf.jpg)

- **Room:** https://tryhackme.com/room/hh-room404-804573bf
- **Difficulty:** Easy
- **Duration:** 30 min
- **Type:** Challenge — web directory enumeration, exposed `.git` repository; Hacker Holidays 2026, Day 2
- **Creator:** Not stated on the room page
- **Official description:** "He booked the quiet room. It's not on the floor plan, not in the brochure, not on any door. But port 8080 is wide open, and the rooms it never lists are the ones worth finding."

## Learning objectives

The room's official itinerary: dump the exposed source code, then find the flag. Skills exercised:

- Enumerate unlinked files and directories on a web server (directory enumeration).
- Recognise and confirm an exposed `.git` directory in a web root.
- Dump and reconstruct a Git repository served over HTTP.
- Recover tracked files from Git metadata and search them, including history, for secrets.
- Understand why version-control metadata and committed secrets must never reach production.

## Tools used

Browser or `curl`, `dirb` or `gobuster` for directory enumeration, `wget` (recursive mirror) or `git-dumper` to download the repository, and `git`. Optional: `nmap`.

## Diagrams

### The room that isn't listed

```mermaid
flowchart TD
    A["Byte Lotus brochure site<br/>port 8080"] --> B[Directory enumeration]
    B --> C["/.git/ returns 200<br/>directory listing enabled"]
    C --> D["wget mirror or git-dumper"]
    D --> E["git checkout . restores<br/>README.md, app.js, index.html"]
    E --> F[Staging flag in README.md]
```

*Diagram: nothing links to `/.git/`, but enumeration finds it and Git metadata restores the full source. Diagram created for this writeup.*

### Attack chain

```mermaid
flowchart LR
    A[Visit site :8080] --> B[Probe /.git/HEAD]
    B --> C[200, ref: refs/heads/main]
    C --> D[Dump repository]
    D --> E[Restore working tree]
    E --> F[Read README.md flag]
```

*Diagram: confirm, dump, restore, read. Diagram created for this writeup.*

## Methodology

The Byte Lotus guest-experience platform went live in a hurry, and the night-shift developer shipped more than the website. The lab is at `http://MACHINE_IP:8080`.

### 1. Visit the site

Browse to `http://<MACHINE_IP>:8080`. It is a polished hotel brochure page; navigation and booking links are placeholders and the page source contains no useful hidden route. Optional recon:

```bash
nmap -sC -sV <MACHINE_IP>
```

shows SSH on 22 and HTTP on 8080.

### 2. Directory enumeration finds `/.git/`

```bash
dirb http://<MACHINE_IP>:8080/ /usr/share/dirb/wordlists/common.txt
# or
gobuster dir -u http://<MACHINE_IP>:8080/ -w /usr/share/wordlists/dirb/common.txt -x html,js,php,txt,git
# or a targeted probe
curl -s -o /dev/null -w "%{http_code}\n" http://<MACHINE_IP>:8080/.git/HEAD
```

`/.git/HEAD` and `/.git/config` return **200** while paths like `/robots.txt`, `/.env` and `/admin` return 404. Directory listing is enabled on `/.git/`, exposing `HEAD`, `config`, `logs`, `objects` and `refs`; `/.git/HEAD` contains `ref: refs/heads/main`. The whole repository is in the web root.

### 3. Dump the repository

Mirror it (works because listing is enabled):

```bash
wget -r -np -nH --reject "index.html*" http://<MACHINE_IP>:8080/.git/
```

or reconstruct it with git-dumper, which works even without listing:

```bash
pip install git-dumper
git-dumper http://<MACHINE_IP>:8080/.git/ bytelotusrepo
```

### 4. Restore the working tree

From inside the dumped repository:

```bash
git checkout .     # or: git restore .
git log            # optional
git status         # optional
```

This restores exactly three tracked files: **`README.md`, `app.js` and `index.html`**, which show as deleted-but-not-committed before the restore.

### 5. Read the flag

```bash
cat README.md
```

```text
# Byte Lotus — Guest Experience Platform
Internal staging repository for the guest app and concierge personalization
service. Do not deploy this folder to production.
Staging flag (remove before launch): THM{byt3_l0tus_n3v3r_f0rg3ts}
```

Submit the flag for the room's single question.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 Room 404 | What is the flag? | `THM{byt3_l0tus_n3v3r_f0rg3ts}` |

Note: Verification — slug `hh-room404-804573bf`, Easy difficulty and 30 min duration verified against the completed-room card; briefing, itinerary and the single question verified against the official room page (the room page itself shows Very Easy / 30 points). The flag value, exposed `/.git/`, dump methods and restored file list agree across multiple walkthroughs, with no conflicting flag value. The two itinerary items (dump the source, find the flag) are objectives, not separate questions.

## Key takeaways

- **An exposed `.git` leaks source and history**, not just the live site — deleted files and "removed" secrets stay recoverable from Git objects until history is rewritten and secrets are rotated.
- **Enumeration finds unlinked attack surface:** a clean-looking brochure site can still be critically misconfigured at deployment level. Probe dotfiles like `/.git/HEAD`.
- **Root cause is deployment hygiene:** copying the whole project folder into the web root. Deploy built artifacts only, block dotfile paths (`.git`, `.env`) at the web server, disable directory listing, and scan history for secrets.
- **Blocking listing alone is not enough** — predictable Git object paths still allow reconstruction with tools like git-dumper.
- **"Remove before launch" comments do not remove anything** — the staging flag shipped to production in the README.

## Sources

- Official room: https://tryhackme.com/room/hh-room404-804573bf
