# Introduction to OWASP ZAP

![02 Introduction To Owasp Zap](../assets/owasp-zap.jpg)

- **Room:** https://tryhackme.com/room/learnowaspzap
- **Difficulty:** Easy
- **Type:** Walkthrough — tool basics, hands-on with a live lab
- **Target lab:** DVWA (Damn Vulnerable Web Application) at `http://MACHINE_IP`
- **Official tagline:** "Learn how to use OWASP ZAP from the ground up. An alternative to BurpSuite."

## Learning objectives

- Automated Scan
- Directory brute force (forced browsing)
- Authenticated scan
- Login page brute force
- Installing ZAP extensions

Plus: understand ZAP as a free, open-source intercepting proxy / web-app scanner, passive vs active scanning, Traditional Spider vs AJAX Spider, and extending ZAP with add-ons and passive scripts (HUNT).

## Tools used

OWASP ZAP (Automated Scan, Spider, Active/Passive Scanner, Fuzzer, Forced Browse, HTTP Sessions, Scripts, Manage Add-ons), DVWA, Firefox (proxied through ZAP), Kali / AttackBox, Bugcrowd HUNT passive-scan scripts.

## Diagrams

### The ZAP testing workflow

```mermaid
flowchart LR
    A[Automated Scan\n+ Spider] --> B[Manual proxy\nFirefox via ZAP]
    B --> C[Authenticated scan\nPHPSESSID session]
    C --> D[Forced Browse\ndirectory brute force]
    D --> E[Fuzzer\nlogin brute force]
    E --> F[HUNT\npassive rules]
```

*Diagram: the repeatable web-testing workflow — automated scan, spider, manual proxy, authenticated scan, forced browse, login fuzzing, passive extension. Diagram created for this writeup.*

### Proxy setup — browser traffic flows through ZAP

```mermaid
flowchart LR
    A[Firefox] -->|proxy 127.0.0.1| B[OWASP ZAP]
    B -->|forwards| C[DVWA\nMACHINE_IP]
    C -->|response| B
    B -->|records / scans| A
```

*Diagram: Firefox is configured to proxy through ZAP (127.0.0.1) with the ZAP CA certificate imported, so ZAP intercepts and records traffic automatically. Diagram created for this writeup.*

## Methodology

### 0. Deploy and install

Connect to TryHackMe (VPN / AttackBox), deploy the DVWA machine, and visit `http://MACHINE_IP`. Install ZAP from the official ZAP download page — on Kali:

```bash
sudo apt install zaproxy
```

### 1. Automated Scan

In ZAP, click **Automated Scan** and enter `http://MACHINE_IP`. ZAP runs passive + active scans, builds a sitemap and reports vulnerabilities.

Spider types:

- **Traditional Spider:** passive, follows links/HTML, builds a site index without brute-forcing; quieter, less comprehensive, does not execute JavaScript.
- **AJAX Spider:** add-on using Crawljax, crawls AJAX-rich sites via a browser/proxy. Use it together with the Traditional Spider for better coverage. It needs HTMLUnit:

```bash
sudo apt install libjenkins-htmlunit-core-js-java
```

Then select `HtmlUnit` from the AJAX Spider dropdown.

### 2. Manual scanning — proxy setup

1. ZAP: `Tools -> Options -> Local Proxies` — set the local proxy.
2. ZAP: `Tools -> Options -> Dynamic SSL Certificates` — save the ZAP CA certificate.
3. Firefox: Preferences, certificates, View Certificates, import the saved ZAP certificate, selecting both trust options. Do not skip this — without it ZAP cannot handle forwarding/intercepting.
4. Firefox: Preferences, proxy, Settings, Manual Proxy Configuration to match ZAP.
5. Browse DVWA normally through Firefox; ZAP intercepts and records traffic automatically.

**Answer — proxy IP: `127.0.0.1`**

### 3. Authenticated scan

1. Log into DVWA at `http://MACHINE_IP` as `admin` / `password`.
2. DVWA Security tab — set the level to **Low** — Submit.
3. Note the `PHPSESSID` cookie (browser DevTools / Inspect Element).
4. In ZAP, open the **HTTP Sessions** tab and set the authenticated session as **active**.
5. Re-scan — ZAP now sees pages behind the login that were previously inaccessible.

### 4. Directory brute force (forced browse)

1. ZAP Options — **Forced Browse** — add a custom wordlist.
2. Right-click the site in the Sites tree — **Attack — Forced Browse Site**.
3. Select the imported wordlist and hit Play. ZAP brute-forces the site — the equivalent of Gobuster / DirBuster — finding unindexed pages.

### 5. Login brute force with the Fuzzer

1. Go to the DVWA **Brute Force** page (`/vulnerabilities/brute/`), attempt a login as `admin` / `test123`.
2. In ZAP History, find the GET request and open the **Fuzz** menu.
3. Highlight the attempted password (`test123`) as the fuzz location and add a wordlist. For speed, the room suggests:

```
/usr/share/wordlists/fasttrack.txt
```

4. Run the fuzzer; sort the **State** tab to show **Reflected** results first. Ignore false positives — the room hints to ignore passwords under 8 characters.
5. Spot the differing response (size/state).

**Answer — DVWA brute-force password: `password`**

### 6. Extensions — install HUNT

```bash
git clone https://github.com/bugcrowd/HUNT
```

Then in ZAP:

1. **Manage Add-Ons** — Marketplace — install **Python Scripting** and **Community Scripts**.
2. ZAP Options — **Passive Scanner** — ensure "Only scan messages in scope" is enabled.
3. **Scripts** tab — **Passive Rules** — find and enable `HUNT.py`.
4. HUNT now passively scans sites you browse for SQLi, LFI, RFI, SSRF and others.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What does ZAP stand for? | `Zed Attack Proxy` |
| 1 | Connect to the TryHackMe network and deploy the machine. Once deployed, visit the web application | No answer needed — deploy DVWA and visit `http://MACHINE_IP` |
| 2 | I've read the task. | No answer needed — checkbox, mark as read |
| 3 | Install ZAP on an operating system of your choice! | No answer needed — `sudo apt install zaproxy` |
| 3 | Open OWASP ZAP, ready to follow along with this room. | No answer needed — open ZAP |
| 4 | Set up Ajax Spider | No answer needed — install HTMLUnit, select HtmlUnit in AJAX Spider |
| 5 | What IP do we use for the proxy? | `127.0.0.1` |
| 6 | Try scanning the DVWA web application as an authenticated user. | No answer needed — log in as `admin` / `password`, set DVWA security to Low, pass `PHPSESSID` to ZAP HTTP Sessions |
| 7 | Try brute-forcing the DVWA web application. | No answer needed — Forced Browse Site with a wordlist |
| 8 | Use ZAP to bruteforce the DVWA 'brute-force' page. What's the password? | `password` |
| 9 | Set up HUNT on your Zap application to automatically perform passive scans on sites you visit! | No answer needed — install Python Scripting + Community Scripts, enable `HUNT.py` under Passive Rules |
| 10 | Check out the additional reading material. | No answer needed — read the links |

This room has **no `THM{...}` flags** — only these 3 text answers are graded; the other tasks are "do it / I've read it" checkboxes. DVWA credentials used in the room are `admin` / `password`.

## Key takeaways

- Methodology over flags: this is a tool-foundations room. The portfolio value is a repeatable web-testing workflow — automated scan, spider, manual proxy, authenticated scan, forced browse, login fuzzing, passive extension.
- Passive before active: Traditional Spider first (quiet mapping), AJAX Spider for JS-heavy pages, then active scan / forced browse / fuzzing — each step increases noise and coverage.
- Auth changes coverage: unauthenticated scans miss most of DVWA; passing the `PHPSESSID` session into ZAP is the single step that unlocks the authenticated attack surface.
- Fuzzing signal is response difference: the password is found not by a flag, but by sorting reflected results and spotting the outlier response.
- ZAP's limits (no login timing attacks, thinner docs than Burp) should be stated honestly rather than presenting ZAP as a complete replacement. Only scan authorised targets; active scanning is intrusive.

## Sources

- Official room: https://tryhackme.com/room/learnowaspzap
