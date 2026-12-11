# C2 Detection - Command & Carol

![70 C2 Detection - Command & Carol](../assets/detecting-c2-with-rita-aoc2025-m9n2b5v8c1.jpg)

- **Room:** https://tryhackme.com/room/detecting-c2-with-rita-aoc2025-m9n2b5v8c1
- **Difficulty:** Medium
- **Duration:** 60 min
- **Type:** Advent of Cyber 2025 — Day 22: command-and-control (C2) detection by analysing Zeek logs with RITA
- **Creator:** Not stated on the room page
- **Official description:** "Explore how to analyze a large PCAP and extract valuable information."

## Learning objectives

- Convert a PCAP to Zeek logs.
- Use RITA to analyze Zeek logs.
- Analyze the output of RITA.

## Tools used

Zeek (via the Active Countermeasures `zeek readpcap` wrapper on the lab VM) to turn packet captures into structured logs, and RITA (Real Intelligence Threat Analytics, by Active Countermeasures) to score those logs for beaconing, tunnelling, long connections, exfiltration, and known-bad destinations. Captures live in `~/pcaps/` and generated logs in `~/zeek_logs/` on the lab machine. Treat the sample captures as hostile: some contain domains and IPs that may still be live, so analyse them only inside the lab.

## Diagrams

### PCAP to verdict pipeline

```mermaid
flowchart LR
    A[PCAP<br/>~/pcaps/*.pcap] -->|zeek readpcap| B[Zeek logs<br/>conn, dns, http, ssl, ...]
    B -->|rita import| C[RITA dataset<br/>beacon, duration,<br/>prevalence, threat intel]
    C -->|rita view| D[Terminal UI<br/>search bar, results,<br/>details pane]
    D --> E[Pivot back to<br/>Zeek logs / PCAP]
```

*Diagram: RITA never reads raw packets — Zeek first translates the capture into metadata logs, then RITA scores connection behaviour. Diagram created for this writeup.*

### Reading a RITA result

```mermaid
flowchart TD
    A[Results row<br/>severity, src, dst, beacon,<br/>duration, subdomains, threat intel] --> B{High beacon or<br/>long duration?}
    B -->|Yes| C[Open details pane]
    B -->|No| D[Still check modifiers<br/>small datasets skew scores]
    D --> C
    C --> E[Threat modifiers<br/>prevalence, first seen,<br/>rare signature, ...]
    C --> F[Connection info<br/>count, bytes sent,<br/>port / protocol / service]
    E --> G[Filter and pivot<br/>dst:..., beacon:>=70,<br/>sort:duration-desc]
    F --> G
```

*Diagram: a row is a lead, not a verdict — the details pane explains why it scored, and search filters narrow the hunt. Diagram created for this writeup.*

## Methodology

### 1. Introduction

The scenario: after a run of attacks, the defenders have collected network traffic and want to hunt for command-and-control channels in it without reading every packet by hand. The plan is to convert a capture to Zeek logs and let RITA surface the suspicious connections. Start the target machine (split view; give it a couple of minutes to boot) and open a terminal.

**Answer — "I have successfully started my target machine!": No answer needed — checkbox.**

### 2. Detecting C2 with RITA

#### Why RITA, and why Zeek first

RITA looks for behaviour rather than signatures. It correlates fields such as addresses, ports, timestamps, and connection durations to flag periodic beacon intervals, excessive or random-looking DNS subdomains, very long hostnames, large data volumes over HTTPS/DNS/non-standard ports, self-signed or short-lived certificates, and destinations already known to threat-intel feeds. It also reports how many internal hosts talk to a given external host and when that host was first seen.

RITA only ingests Zeek logs, so Zeek does the translation. Zeek is a passive network security monitoring tool: it observes traffic (SPAN port, tap, or an imported PCAP), blocks nothing, and emits structured transaction logs (for example `conn.log`, `dns.log`, `http.log`, `ssl.log`) plus extracted-content records.

#### Worked example: AsyncRAT capture

List the home directory to confirm the layout, then parse the example capture with the lab's Zeek wrapper — syntax `zeek readpcap <pcapfile> <outputdirectory>`:

```bash
ls
zeek readpcap pcaps/AsyncRAT.pcap zeek_logs/asyncrat
cd /home/ubuntu/zeek_logs/asyncrat/ && ls
```

The output directory fills with logs including `conn.log`, `dns.log`, `http.log`, `ssl.log`, `files.log`, `known_hosts.log`, `notice.log`, `weird.log`, and `x509.log`. You do not need to read them by hand for this room, but `cat` works if you want to see the structure.

Import the logs into RITA under a database name, then open the viewer:

```bash
rita import --logs ~/zeek_logs/asyncrat/ --database asyncrat
rita view asyncrat
```

During import RITA parses the relevant logs (conn, http, ssl, dns), updates its threat-intel feed, and runs its analytics. Small datasets give weaker context and more false positives, and modifiers such as First Seen lose meaning over a short capture window — keep that in mind before trusting a severity score.

#### Navigating the viewer

The terminal UI has three parts:

- **Search bar** — press `/` to search with field filters, `?` in search mode for the field help (press `?` again to leave help), and `esc` to exit search.
- **Results pane** — one row per connection: severity, source and destination IP/FQDN, beacon likelihood, connection duration (most application protocols close quickly; SSH/RDP/VNC are the usual long-lived exceptions), subdomain count for the destination domain, and any threat-intel matches.
- **Details pane** — for the selected row, two groups:
  - *Threat Modifiers*: MIME type/URI mismatch, rare signature (an uncommon pattern such as a unique user agent or TLS handshake), **prevalence** (how many internal hosts communicate with that external host — a low share is suspicious), first seen, missing host header, large amount of outgoing data, and no direct connections.
  - *Connection info*: connection count (a very high count hints at beaconing), total bytes sent (a very high total hints at exfiltration), and port–protocol–service (non-standard ports, or a service without SSL where you would expect it, deserve a closer look).

In the example dataset two rows stand out immediately: a long `trycloudflare.com` hostname and an external IP, both already flagged as malicious by external reputation checks. The hostname row also carries the rare-signature modifier, consistent with a TLS handshake that does not look like a normal browser's. The IP row combines a long connection duration with non-standard ports. Known-bad hits are the easy case; when infrastructure rotates, the behavioural signals above are what remain. From here an analyst would pivot into the Zeek logs and the original PCAP.

#### Challenge: `rita_challenge.pcap`

Repeat the same three steps on the challenge capture, using your own database name:

```bash
zeek readpcap pcaps/rita_challenge.pcap zeek_logs/rita_challenge
rita import --logs ~/zeek_logs/rita_challenge/ --database rita_challenge
rita view rita_challenge
```

Then answer from the viewer:

1. Filter or scan for destinations under `malhare.net` and count the distinct internal hosts talking to it — the prevalence view of that destination. Six hosts are communicating with it.
2. The modifier that reports how many internal hosts reach a destination is prevalence (shown capitalised as "Prevalence" in the details pane; submit it lowercase as `prevalence`).
3. Select each `rabbithole.malhare.net` row in turn (arrow keys) and read Connection count in the details pane; the largest value is 40 connections.
4. Build the search from three field filters — destination, minimum beacon score, and duration sort — and enter it after pressing `/`:

   ```text
   dst:rabbithole.malhare.net beacon:>=70 sort:duration-desc
   ```

5. Select the row where the source is `10.0.0.13` and the destination is `rabbithole.malhare.net`, then read the port in Connection info: port 80 — ordinary-looking web traffic, which is exactly why the beacon pattern matters more than the port.

**Answers: `6`; `prevalence`; `40`; `dst:rabbithole.malhare.net beacon:>=70 sort:duration-desc`; `80`.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I have successfully started my target machine! | No answer needed — checkbox |
| 2 | How many hosts are communicating with malhare.net? | `6` |
| 2 | Which Threat Modifier tells us the number of hosts communicating to a certain destination? | `prevalence` |
| 2 | What is the highest number of connections to rabbithole.malhare.net? | `40` |
| 2 | Which search filter would you use to search for all entries that communicate to rabbithole.malhare.net with a beacon score greater than 70% and sorted by connection duration (descending)? | `dst:rabbithole.malhare.net beacon:>=70 sort:duration-desc` |
| 2 | Which port did the host 10.0.0.13 use to connect to rabbithole.malhare.net? | `80` |

Note: 6 entries (2 tasks) — 1 no-answer checkbox and 5 scored answers, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, the AsyncRAT worked example with its exact Zeek/RITA commands, the viewer layout, every threat modifier, and the challenge instruction to analyse `~/pcaps/rita_challenge.pcap`; the fetched room text does not state a difficulty, duration, or creator, so those fields say so rather than guessing. The five challenge answers agree across three independent walkthroughs. Two wording conflicts to be aware of: the modifier is capitalised "Prevalence" in the room text and one walkthrough, while two walkthroughs give the accepted answer in lowercase as `prevalence`, which is what the table uses; and the filter question says "greater than 70%" while every walkthrough's accepted filter uses `beacon:>=70` (greater-than-or-equal), so the table keeps `>=70` exactly. Minor source noise that does not affect answers: one walkthrough misspells the example capture as `AysncRAT.pcap`, and the example-PCAP collector's first name is spelled both "Brad" (official room) and "Bradly" (one walkthrough).

## Key takeaways

- **Behaviour beats signatures for C2** — regular beacon intervals, long durations, and odd subdomains expose channels that reputation lists have never seen, even inside encrypted traffic.
- **Zeek translates, RITA judges** — RITA cannot read a PCAP; the pipeline is always capture → Zeek logs (`zeek readpcap`) → import (`rita import`) → inspect (`rita view`).
- **Prevalence inverts intuition** — a destination only a handful of internal hosts talk to is more suspicious than one everybody uses; low prevalence is the signal.
- **A standard port proves nothing** — the challenge C2 ran over port 80; connection count, beacon score, and duration are what gave it away.
- **Scores need dataset context** — small captures skew severity and first-seen logic, so treat every row as a lead and pivot into the Zeek logs and PCAP before concluding.
- **Filters compound** — `dst:`, `beacon:>=`, and `sort:` together turn a long results list into the few rows worth an analyst's time.

## Sources

- Official room: https://tryhackme.com/room/detecting-c2-with-rita-aoc2025-m9n2b5v8c1
