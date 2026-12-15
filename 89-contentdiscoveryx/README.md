# Content Discovery

![89 Content Discovery](../assets/contentdiscoveryx.jpg)

- **Room:** https://tryhackme.com/room/contentdiscoveryx
- **Difficulty:** Easy
- **Duration:** 30 min
- **Type:** Walkthrough — guided web reconnaissance against a lab machine (fictional "Acme IT Support" site), Jr Penetration Tester path
- **Creator:** Not stated on the room page
- **Official description:** "Discover hidden web content using manual techniques, OSINT, and Gobuster enumeration."

## Learning objectives

- Manually discover hidden content using robots.txt, sitemap.xml, favicons, HTTP headers, and framework analysis.
- Use OSINT tools, including Google dorking, Wappalyzer, the Wayback Machine, GitHub, and S3 bucket enumeration.
- Use Gobuster to brute-force directories, subdomains, and virtual hosts.
- Apply a structured content discovery methodology in a penetration test.

## Tools used

Firefox/browser, curl, Gobuster with SecLists wordlists (`Discovery/Web-Content/common.txt`, `Discovery/DNS/subdomains-top1million-5000.txt`), Google dorking, Wappalyzer, Wayback Machine, GitHub search, Amazon S3 naming patterns, `nano` and dnsmasq for local DNS/hosts setup.

## Diagrams

### Three approaches, one map of the target

```mermaid
flowchart LR
    A[Manual<br/>robots.txt / sitemap.xml<br/>headers / framework] --> D[Hidden content map]
    B[OSINT<br/>dorking / Wappalyzer<br/>Wayback / GitHub / S3] --> D
    C[Automated<br/>Gobuster dir / dns / vhost] --> D
    D --> E[Later pentest stages<br/>auth, upload, admin, logs]
```

*Diagram: run all three before exploitation — each finds things the others miss. Diagram created for this writeup.*

### Subdomain vs virtual host

```mermaid
flowchart TD
    A[admin.acmeitsupport.thm] --> B{How is it found?}
    B -->|DNS resolves the name| C[gobuster dns<br/>-d domain -w wordlist]
    B -->|Server picks site by Host header<br/>on one IP| D[gobuster vhost<br/>--domain --append-domain]
    C --> E[Separate host / service]
    D --> F[Hidden site on same IP<br/>filter by response length]
```

*Diagram: dns mode asks DNS what exists; vhost mode asks the web server what it serves. Diagram created for this writeup.*

## Methodology

Setup: start the lab machine and AttackBox (or VPN); the target is `http://MACHINE_IP` (Acme IT Support), and URL placeholders update ~2 minutes after the machine starts. Prerequisites: HTTP in Detail, How Websites Work.

**Task 1 answer — "I am ready to learn about content discovery!": No answer needed — checkbox.**

### 2. Manual Discovery - Common Files

Content is anything hosted on the server — pages, files, directories, admin portals, config files, backup archives. Content discovery finds what was not meant to be publicly accessible or is not linked anywhere obvious.

Browse `http://MACHINE_IP/robots.txt`: it allows `/` but disallows **`/staff-portal`** — robots.txt is a guideline for crawlers, not a security control, and it advertises exactly what the owner wanted hidden. Then `http://MACHINE_IP/sitemap.xml` lists `/news`, `/contact`, `/news/article?id=1,2,3`, `/customers/login`, and the secret **`/s3cr3t-area`**.

**Answers: `/staff-portal`; `/s3cr3t-area`.**

### 3. Manual Discovery - Headers & Framework Stack

```bash
curl http://MACHINE_IP -v
```

The response carries `Server: nginx/1.18.0 (Ubuntu)`, a custom `X-FLAG:` header, `X-Powered-By: THM-Framework`, an HTML comment mentioning `/new-home-beta`, and a footer comment naming THM Framework v1.2 with a link to its site. Following that link to the framework documentation reveals the admin path `/thm-framework-login` and default credentials `admin` / `admin`. Logging in at `http://MACHINE_IP/thm-framework-login` gives the second flag — default credentials on a framework admin portal that fingerprinting exposed.

**Answers: `THM{HEADER_FLAG}`; `THM{CHANGE_DEFAULT_CREDENTIALS}`.**

### 4. OSINT - Search Engines & Web Tools

Google dork operators: **`site:`** limits results to a specific site; also `inurl:`, `filetype:`, `intitle:`, `intext:`, `cache:` (e.g. `site:tryhackme.com filetype:pdf`). **Wappalyzer** — the online tool and browser extension — identifies what technologies a website is running, including versions, which feeds framework analysis like Task 3.

**Answers: `site:`; `Wappalyzer`.**

### 5. OSINT - Repositories & Archives

The **Wayback Machine** at `https://web.archive.org/` recovers removed pages and endpoints. GitHub search by company/domain, including commit history, can leak keys and `.env` files. Amazon S3 buckets follow `https://{name}.s3.amazonaws.com` — the format ends in **`.s3.amazonaws.com`** — so guess patterns like `{company}-assets`, `{company}-backup`, `{company}-www`, `{company}-dev`.

**Answers: `https://web.archive.org/`; `.s3.amazonaws.com`.**

### 6. Automated Discovery - Gobuster Fundamentals

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
```

Key flags: `-u` URL and `-w` wordlist (both required), `-t` threads, `-o` output, `--delay`, `-x` extensions, `-r` follow redirects, `-k` skip TLS validation, `-s` status codes. The scan finds `/assets` (301), `/contact` (200), `/customers` (302 → `/customers/login`), **`/development.log`** (200), **`/monthly`** (200), `/news` (200), `/private` (301), `/robots.txt` (200), and `/sitemap.xml` (200). A log file and a monthly directory in the web root are exactly the kind of unlinked content brute-forcing exists to find.

**Answers: `/monthly`; `/development.log`.**

### 7. Automated Discovery - Subdomains & Virtual Hosts

A subdomain is resolved via DNS; a virtual host is a site the web server selects by the `Host:` header on a single IP. Prepare local resolution first: add `nameserver MACHINE_IP` as the first line of `/etc/resolv-dnsmasq`, restart dnsmasq (`/etc/init.d/dnsmasq restart`), add `MACHINE_IP example.thm` to `/etc/hosts`, and verify with `ping example.thm`.

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --wildcard
gobuster vhost -u "http://MACHINE_IP" --domain acmeitsupport.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320
```

For dns mode, apart from `dns` and `-w`, the required shorthand flag is **`-d`** (domain); `--wildcard` forces past wildcard DNS, `-i` shows IPs, `-r` sets a custom resolver. The vhost scan against `acmeitsupport.thm` finds **3** virtual hosts responding with status 200 — `admin`, `blog`, and `shop` — filtering out the bogus-host baseline response by length with `--exclude-length`.

**Answers: `-d`; `3`.**

### 8. Conclusion

Manual (robots.txt, sitemap.xml, favicon fingerprinting, HTTP headers, framework stack), OSINT (Google dorking, Wappalyzer, Wayback Machine, GitHub, S3 buckets), and automated (Gobuster dir, dns, vhost) discovery together map the target before exploitation. Note favicon fingerprinting is in the objectives and recap but has no dedicated task in the current room.

**Answer — "I have successfully completed the room!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I am ready to learn about content discovery! | No answer needed — checkbox |
| 2 | What is the directory in robots.txt that isn't allowed to be viewed by web crawlers? | `/staff-portal` |
| 2 | What is the path of the secret area found in sitemap.xml? | `/s3cr3t-area` |
| 3 | What is the flag value from the X-FLAG header? | `THM{HEADER_FLAG}` |
| 3 | What is the flag from the framework's administration portal? | `THM{CHANGE_DEFAULT_CREDENTIALS}` |
| 4 | What Google dork operator limits results to a specific site? | `site:` |
| 4 | What online tool and browser extension identifies what technologies a website is running? | `Wappalyzer` |
| 5 | What is the website address for the Wayback Machine? | `https://web.archive.org/` |
| 5 | What URL format do Amazon S3 buckets end in? (Answer starts with a `.`) | `.s3.amazonaws.com` |
| 6 | What is the name of the directory beginning with `/mo` that was discovered? | `/monthly` |
| 6 | What is the name of the log file that was discovered? | `/development.log` |
| 7 | Apart from `dns` and `-w`, which shorthand flag is required for dns mode? | `-d` |
| 7 | How many virtual hosts on `acmeitsupport.thm` respond with status code 200? | `3` |
| 8 | I have successfully completed the room! | No answer needed — checkbox |

Note: 14 entries (8 tasks) — 2 no-answer checkboxes and 12 scored answers. Verification: slug `contentdiscoveryx`, Easy, 30 min verified against Bharat's completed-list card (2026-12-15) — this is the current restructured 8-task room, not the legacy 12-task `contentdiscovery` room (which used ffuf/dirb and asked about favicon framework and Git; those answers are retired and not used here). All 12 answers agree across three current-room walkthroughs except the log-file format: `/development.log` (official Gobuster output) vs bare `development.log` in two walkthroughs — the slashed form is used, matching `/monthly`. The three vhost names (admin/blog/shop) are single-source; the count `3` is confirmed by all three. The official Task 7 text demonstrates with `example.thm` while the question asks about `acmeitsupport.thm`; the working acmeitsupport.thm command is shown above.

## Key takeaways

- **robots.txt and sitemap.xml are treasure maps.** Disallowed paths and "secret" sitemap entries advertise what owners hoped nobody would visit.
- **Headers and framework fingerprints lead somewhere.** A version banner plus framework documentation turned into a default-credential admin login.
- **OSINT finds what the server no longer shows** — archived pages, leaked keys in commit history, and guessable S3 bucket names.
- **Gobuster dir finds the unlinked**: log files and stray directories that no page references.
- **dns and vhost modes answer different questions.** One asks DNS what exists; the other asks the web server what it serves on one IP — filter vhost results against a bogus-host baseline.
- **Run manual, OSINT, and automated discovery together** before exploitation; the directories and files found here feed every later stage.

## Sources

- Official room: https://tryhackme.com/room/contentdiscoveryx
