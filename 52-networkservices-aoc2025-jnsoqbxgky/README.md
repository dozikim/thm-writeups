# Network Discovery - Scan-ta Clause

![52 Network Discovery - Scan-ta Clause](../assets/networkservices-aoc2025-jnsoqbxgky.jpg)

- **Room:** https://tryhackme.com/room/networkservices-aoc2025-jnsoqbxgky
- **Difficulty:** Easy (walkthroughs describe it as beginner-level; the room page's text fetch does not expose the difficulty badge)
- **Duration:** Not stated on the room page
- **Type:** Advent of Cyber 2025 — Day 7: network discovery and port scanning with Nmap
- **Creator:** Not stated on the room page
- **Official description:** "Discover how to scan network ports and uncover what is hidden behind them."

## Learning objectives

- Learn the basics of network service discovery with Nmap
- Learn core network protocols and concepts along the way
- Apply your knowledge to find a way back into the server

## Tools used

Nmap (port scanning and banner grabbing), the `ftp` client (anonymous FTP on a non-standard port), Netcat (`nc`, to talk to a custom TCP service), `dig` (DNS TXT queries), `ss` (on-host listening-port listing), and the `mysql` client — plus a web browser in the AttackBox. No exploitation framework is needed; every step is service discovery and talking to the services you find.

## Diagrams

### The discovery chain — three hidden services, three key parts

```mermaid
flowchart TD
    A[Start target VM + AttackBox\ntbfc-devqa01 at MACHINE_IP] --> B["nmap MACHINE_IP\ntop 1000 ports:\n22 SSH, 80 HTTP"]
    B --> C[Visit http://MACHINE_IP\ndefaced: "Pwned by HopSec"\nadmin panel needs a key]
    C --> D["nmap -p- --script=banner\nall 65535 ports:\n21212 FTP, 25251 TBFC maintd"]
    D --> E["ftp MACHINE_IP 21212\nanonymous login\ntbfc_qa_key1"]
    E --> F["KEY1: 3aster_"]
    F --> G["nc -v MACHINE_IP 25251\nTBFC maintd v0.2\nGET KEY"]
    G --> H["KEY2: 15_th3_"]
    H --> I["nmap -sU MACHINE_IP\n53/udp open — DNS\ndig @MACHINE_IP TXT key3.tbfc.local"]
    I --> J["KEY3: n3w_xm45"]
    J --> K["Combined passphrase:\n3aster_15_th3_n3w_xm45\nunlocks the admin console"]
    K --> L["ss -tunlp in the console\n127.0.0.1:3306 MySQL"]
    L --> M["mysql -D tbfcqa01\nselect * from flags;\nTHM{4ll_s3rvice5_d1sc0vered}"]
```

*Diagram: each scan only finds the next service — the full picture comes from chaining TCP, UDP, and on-host discovery. Diagram created for this writeup.*

### Why the basic scan missed the keys

```mermaid
flowchart LR
    A["nmap MACHINE_IP\ntop 1000 TCP ports"] --> B{What did it find?}
    B -->|22 SSH, 80 HTTP| C[Only the obvious doors]
    B -->|Missed| D[21212 FTP — non-standard port]
    B -->|Missed| E[25251 TBFC app — custom service]
    B -->|Missed| F[53/udp DNS — UDP, not TCP]
    C --> G[Scan the whole range:\n-p- scans all 65535 ports]
    D --> G
    E --> G
    F --> H[Switch protocol:\n-sU scans UDP ports]
    G --> I[Banner scripts tell you\nwhat each port really is]
    H --> I
```

*Diagram: a default scan answers "what is open on the usual ports" — the interesting services were deliberately moved off the defaults. Diagram created for this writeup.*

## Methodology

The story: HopSec has breached the TBFC QA environment and locked the team out of the `tbfc-devqa01` server. The server is still up and its IP is known, so the job is to counterattack through service discovery — scan it, find every open port, talk to each service, recover three hidden key parts, and use them to get back into the admin console and read the flag from the database.

### 1. Introduction — start the machines

Start the target machine (about 2 minutes to boot) and the AttackBox. The room is beginner-level: no prior Nmap experience is assumed, and every command is introduced as you go.

**Answer — "I have successfully launched the target machine and the AttackBox.": No answer needed — checkbox.**

### 2. Discover Network Services — scan, then talk to what you find

**Step 1 — the simplest port scan.** From the AttackBox terminal, scan the top 1000 most common TCP ports:

```bash
nmap MACHINE_IP
```

```
Nmap scan report for MACHINE_IP
Host is up (0.061s latency).
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
```

Only SSH (remote access, needs a password we don't have) and HTTP (a website) show up. Visiting `http://MACHINE_IP` shows the defaced site — the evil bunnies' message at the top of the page.

**Answer — "What evil message do you see on top of the website?": `Pwned by HopSec`**

**Step 2 — scan the whole range.** There are 65535 ports, not 1000, and services can hide on any of them. Add `-p-` to scan all ports and `--script=banner` to grab a banner from each one:

```bash
nmap -p- --script=banner MACHINE_IP
```

```
PORT      STATE SERVICE
22/tcp    open  ssh
|_banner: SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.14
80/tcp    open  http
21212/tcp open  trinket-agent
|_banner: 220 (vsFTPd 3.0.5)
25251/tcp open  unknown
|_banner: TBFC maintd v0.2
Type HELP for commands.
```

Two hidden services appear: an FTP server (vsFTPd 3.0.5) running on non-standard port 21212 instead of 21, and a custom "TBFC maintd" application on port 25251. The banner is what tells you what a port really is — the service name `trinket-agent` on 21212 would not have told you it was FTP.

**Step 3 — key part 1, from the FTP server.** FTP in anonymous mode and list the files:

```bash
ftp MACHINE_IP 21212
# Name: anonymous
ftp> ls
# -rw-r--r--  1  ftp  ftp  13 Oct 22 16:27 tbfc_qa_key1
ftp> get tbfc_qa_key1 -
```

The file contains the first key part. There is nothing else on the FTP server.

**Answer — "What is the first key part found on the FTP server?": `3aster_`**

**Step 4 — key part 2, from the custom TBFC app.** Port 25251 is not a well-known service, so no browser or FTP client knows how to talk to it. Netcat is the universal tool for that — it just opens a raw TCP connection and lets you type:

```bash
nc -v MACHINE_IP 25251
```

```
TBFC maintd v0.2
Type HELP for commands.
HELP
Commands: HELP, STATUS, GET KEY, QUIT
GET KEY
```

`HELP` lists the commands; `GET KEY` returns the second key part. Press `CTRL+C` to exit Netcat.

**Answer — "What is the second key part found in the TBFC app?": `15_th3_`**

**Step 5 — key part 3, from DNS over UDP.** So far only TCP ports have been scanned, but UDP has 65535 ports too. Switch protocols with `-sU`:

```bash
nmap -sU MACHINE_IP
```

```
PORT   STATE SERVICE
53/udp open  domain
```

Port 53 is DNS. Ask the target's DNS server directly for the key record with `dig`:

```bash
dig @MACHINE_IP TXT key3.tbfc.local +short
```

The TXT record returns the third key part.

**Answer — "What is the third key part found in the DNS records?": `n3w_xm45`**

**Step 6 — unlock the admin console.** Combine the three parts in order to get the passphrase:

```
3aster_ + 15_th3_ + n3w_xm45 = 3aster_15_th3_n3w_xm45
```

Visit `http://MACHINE_IP` again and submit the combined passphrase to reach the Secret Admin Console — a terminal inside the web app, running as `tbfcapp@tbfc-devqa01`.

**Step 7 — on-host service discovery.** From inside the host there is no need to scan: just ask the OS which ports are listening:

```bash
ss -tunlp
```

```
tcp    LISTEN  0       50                 0.0.0.0:25251
tcp    LISTEN  0       32                 0.0.0.0:21212
tcp    LISTEN  0       4096               0.0.0.0:22
tcp    LISTEN  0       511                0.0.0.0:80
tcp    LISTEN  0       2048               127.0.0.1:8000
tcp    LISTEN  0       151              127.0.0.1:3306
tcp    LISTEN  0       4096             127.0.0.1:7681
```

The services found by scanning are all there on `0.0.0.0`, plus several listening only on `127.0.0.1` — reachable only from the host itself, which is why no external scan could ever see them. The interesting one is **3306**, the default MySQL port.

**Answer — "Which port was the MySQL database running on?": `3306`**

**Step 8 — read the flag from the database.** Databases usually demand a password from remote clients but allow unauthenticated logins from localhost — and we are already inside the host:

```bash
mysql -D tbfcqa01 -e "show tables;"
# Tables_in_tbfcqa01
# flags

mysql -D tbfcqa01 -e "select * from flags;"
```

The `flags` table holds the final flag.

**Answer — "Finally, what's the flag you found in the database?": `THM{4ll_s3rvice5_d1sc0vered}`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I have successfully launched the target machine and the AttackBox. | No answer needed — checkbox |
| 2 | What evil message do you see on top of the website? | `Pwned by HopSec` |
| 2 | What is the first key part found on the FTP server? | `3aster_` |
| 2 | What is the second key part found in the TBFC app? | `15_th3_` |
| 2 | What is the third key part found in the DNS records? | `n3w_xm45` |
| 2 | Which port was the MySQL database running on? | `3306` |
| 2 | Finally, what's the flag you found in the database? | `THM{4ll_s3rvice5_d1sc0vered}` |
| 2 | If you enjoyed today's room, feel free to check out the **Nmap: The Basics** room. | No answer needed |

Note: 8 entries (2 tasks) — 6 scored questions plus 2 no-answer items. The question wording is taken from the room as mirrored in the walkthroughs (the official room page's text fetch shows the full task content but not the question blocks). All six scored answers agree across three independent walkthroughs (CrackingStation, a Medium writeup, and a dev.to writeup), and the flag `THM{4ll_s3rvice5_d1sc0vered}` plus the three key parts are confirmed by all three. The official room page itself masks the key values as `[GET HIDDEN KEY n FROM HERE]` and the flag as `[GET YOUR FLAG HERE]` — they are lab-only values, so re-run the lab (FTP on 21212, `GET KEY` on 25251, `dig` TXT, then the MySQL query) to confirm them on a fresh deployment. The combined passphrase is `3aster_15_th3_n3w_xm45` (the three parts joined in order). Difficulty "Easy" is inferred from walkthroughs describing the room as beginner-level — the room page does not expose a difficulty badge in its text fetch, and no duration is stated anywhere found, so none is printed. The follow-up "check out the Nmap: The Basics room" item is listed by one walkthrough only and should be verified in the lab.

## Key takeaways

- **A default scan only finds the defaults** — `nmap` without arguments checks the top 1000 TCP ports; the FTP server on 21212, the custom app on 25251, and DNS on 53/udp were all invisible until the scan range and protocol changed.
- **Banners identify services, port numbers don't** — port 21212 was labelled `trinket-agent`, but its banner (`220 (vsFTPd 3.0.5)`) said FTP; never trust the port number alone.
- **Services can run on any port** — FTP is not obliged to live on 21, and a custom service can live anywhere; that is exactly why the keys were hidden there.
- **TCP is only half the picture** — UDP port 53 held the third key, and only `nmap -sU` could see it.
- **Netcat talks to anything** — when a service has no dedicated client, a raw TCP connection plus its own `HELP` text is enough to interact with it.
- **On-host discovery beats scanning** — `ss -tunlp` from inside the host revealed localhost-only services (MySQL on 3306) that no external scan could ever reach, and localhost services often trust local connections without a password.
- **Discovery is a chain, not a single scan** — each service found pointed at the next one; the flag came from the database, but only after FTP, Netcat, and DNS each gave up a key part.

## Sources

- Official room: https://tryhackme.com/room/networkservices-aoc2025-jnsoqbxgky
