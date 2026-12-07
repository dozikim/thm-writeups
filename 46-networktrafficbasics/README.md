# Network Traffic Basics

![46 Network Traffic Basics](../assets/networktrafficbasics.jpg)

- **Room:** https://tryhackme.com/room/networktrafficbasics
- **Difficulty:** Not stated on the room page
- **Duration:** Not stated on the room page
- **Type:** SOC Level 1 — Network Security and Traffic Analysis: theory walkthrough with a hands-on static-site exercise (no VM to deploy)
- **Creator:** Not stated on the room page
- **Official description:** "Learn the basics of network traffic analysis."
- **Prerequisites:** Pre Security, Networking Essentials

## Learning objectives

- Know what network traffic analysis is
- Know what can be observed
- Know how to observe network traffic
- Know typical network traffic sources and flows

## Tools used

Wireshark, TCPdump, Snort, Suricata, and Zeek (packet-analysis tools); AbuseIPDB and VirusTotal (checking malicious domains and IPs); Cisco SPAN / port mirroring for capture placement. No tool installation is required to complete the room — the only hands-on element is the Task 5 static site, opened from the room page with the "View Site" button.

## Diagrams

### What network traffic analysis is — more than just Wireshark

```mermaid
flowchart TD
    A[Network traffic] --> B{Three ways to observe it}
    B --> C[Logs\nSyslog, Windows Event Logs\nApache access logs]
    B --> D[Full packet capture\nnetwork TAP or SPAN\nport mirroring]
    B --> E[Flow statistics\nNetFlow, IPFIX]
    C --> F[Correlate with a goal:\nheaders and metadata only]
    D --> F
    E --> F
    F --> G[Detect: DNS tunneling\nmalicious downloads\nsession hijacking\nIDS evasion]
```

*Diagram: logs show headers and metadata; only full packets reveal payloads — which is how DNS tunneling and a malicious ZIP hidden in an HTTP 200 response are caught. Diagram created for this writeup.*

### The two flows a SOC analyst must recognise

```mermaid
flowchart LR
    subgraph NS["North-South — through the firewall"]
        A1[HTTPS, DNS, SSH\nVPN, SMTP, RDP] --> B1[Firewall / proxy\nTLS inspection splits\none session into two]
    end
    subgraph EW["East-West — inside the LAN"]
        A2[Kerberos / LDAP\nSMB / CIFS, DHCP, ARP\ninternal DNS, SQL] --> B2[Host authenticates to\nthe Kerberos KDC first\nthen opens the SMB session]
    end
```

*Diagram: North-South traffic crosses the perimeter; East-West traffic stays inside the LAN — and Kerberos authentication always precedes an SMB session. Diagram created for this writeup.*

## Methodology

### 1. Introduction — what network traffic analysis is

Network traffic analysis (NTA) is the capturing, inspecting, and analysing of network data. It is **not** a synonym for Wireshark: it combines log correlation, deep packet inspection, and flow statistics, all driven by a question you are trying to answer. The room sits in the SOC Level 1 path (Network Security and Traffic Analysis module) and points forward to the Wireshark rooms.

**Answer — "Continue to discover the purpose of network traffic analysis": No answer needed — do-it task.**

### 2. What is the Purpose of Network Traffic Analysis? — DNS tunneling

The room's scenario: host WIN-016 (`192.168.1.16`) sends many DNS queries to the same top-level domain with varying subdomains, including TXT queries (`cmd01.malicious-tld.com`, QTYPE=TXT). The DNS reply carries a TXT record with a Base64-encoded command — a classic command-and-control channel smuggled through DNS, because DNS is rarely blocked. Decode the record to confirm what it carries:

```bash
echo 'SSBsb3ZlIHlvdXIgY3VyaW91c2l0eQ==' | base64 -d
# I love your curiosity
```

The analyst workflow is: spot the unusual query pattern (high volume, odd subdomains, TXT records), check the domain and IP against AbuseIPDB or VirusTotal, and build a timeline from the query timestamps.

**Answer — "What is the name of the technique used to smuggle C2 commands via DNS?": `DNS tunneling`**

### 3. What Network Traffic Can We Observe? — layers, fragments, and sequence numbers

This task walks the TCP/IP layers and what each one betrays:

- **Application layer (HTTP):** the room's example HTTP response carries a ZIP attachment. Its size is read straight from the response header — `Content-Length: 10485760` — i.e. 10,485,760 bytes.
- **Network layer (IP):** an attacker can create **tiny, overlapping IP fragments** to evade an intrusion detection system, because the IDS may not reassemble them the same way the target host does. Watch the fragment offsets (the example repeats offset 1480 with different lengths).
- **Transport layer (TCP):** session hijacking is detected by analysing the **sequence numbers** in the TCP header — in the room's capture, packet 6 from `192.168.99.200` jumps to `Seq=34567232` against the established `Seq=1`.

Useful Wireshark display filters for practising this: `http`, `tcp.seq`, `ip.flags.mf == 1`, `ip.frag_offset`.

**Answer — "What is the size of the ZIP attachment included in the HTTP response? Note down the answer in bytes.": `10485760`**

**Answer — "Which attack do attackers use to try to evade an IDS?": `Fragmentation attack`**

**Answer — "What field in the TCP header can we use to detect session hijacking?": `Sequence numbers`**

### 4. Network Traffic Sources and Flows — endpoints, Kerberos, TLS

- **Sources:** endpoint devices (workstations, servers, phones) generate the bulk of network traffic; intermediary devices (firewalls, switches, proxies, IDS/IPS) mostly forward it.
- **SMB flow:** before an SMB session can be established, the host authenticates to **Kerberos** — it contacts the Key Distribution Center (KDC) on the Domain Controller, receives a Ticket Granting Ticket, requests a service ticket, and only then opens the SMB session.
- **HTTPS flow:** a web proxy performing TLS inspection creates two sessions (client ↔ proxy, proxy ↔ server), so the traffic you see on each side is not the same session.

**Answer — "Which category of devices generates the most traffic in a network?": `Endpoint`**

**Answer — "Before an SMB session can be established, which service needs to be contacted first for authentication?": `Kerberos`**

**Answer — "What does TLS stand for?": `Transport Layer Security`**

### 5. How Can We Observe Network Traffic? — the tap-placement exercise

Three observation sources, and the capture placement decides what you see:

- **Logs** — Syslog, Windows Event Logs, Apache common log format.
- **Full packet capture** — a physical network TAP, or port mirroring (SPAN). Cisco SPAN example from the room:

```
Switch(config)# monitor session 1 source interface fastEthernet0/1
Switch(config)# monitor session 1 destination interface fastEthernet0/2
```

- **Network statistics** — NetFlow, IPFIX.

Click **View Site** on Task 5 to open the static site (split-screen; "Full Screen" for the full view). In each scenario, drag and place the network tap on the link that carries the target traffic — between the client and the server/firewall — so the HTTP traffic in scenario 1 and the DNS traffic in scenario 2 pass through it, then start the capture and read the `THM{...}` flag from the captured packet contents. Placement matters: a tap on the wrong link sees nothing. Storage note from the room: capturing 1 Gbps for a day produces roughly 10.8 TB.

**Answer — "What is the flag found in the HTTP traffic in scenario 1? The flag has the format THM{}.": Verify in lab — the flag exists only inside the Task 5 static-site exercise; open the site, place the tap on the link carrying the HTTP traffic, start the capture, and read the flag from the captured packets.**

**Answer — "What is the flag found in the DNS traffic in scenario 2? The flag has the format THM{}.": Verify in lab — same method as scenario 1, with the tap on the link carrying the DNS traffic.**

### 6. Conclusion — on to Wireshark

A recap of the room: NTA is logs + full packet capture + flow statistics, correlated with a goal; capture placement is everything; and the next step is the Wireshark rooms.

**Answer — "I am ready to do some traffic analysis!": No answer needed — do-it task.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Continue to discover the purpose of network traffic analysis | No answer needed — do-it task |
| 2 | What is the name of the technique used to smuggle C2 commands via DNS? | `DNS tunneling` |
| 3 | Look at the HTTP example in the task and answer the following question: What is the size of the ZIP attachment included in the HTTP response? Note down the answer in bytes. | `10485760` |
| 3 | Which attack do attackers use to try to evade an IDS? | `Fragmentation attack` |
| 3 | What field in the TCP header can we use to detect session hijacking? | `Sequence numbers` |
| 4 | Which category of devices generates the most traffic in a network? | `Endpoint` |
| 4 | Before an SMB session can be established, which service needs to be contacted first for authentication? | `Kerberos` |
| 4 | What does TLS stand for? | `Transport Layer Security` |
| 5 | What is the flag found in the HTTP traffic in scenario 1? The flag has the format THM{}. | Verify in lab (see Task 5) |
| 5 | What is the flag found in the DNS traffic in scenario 2? The flag has the format THM{}. | Verify in lab (see Task 5) |
| 6 | I am ready to do some traffic analysis! | No answer needed — do-it task |

Note: 11 questions (6 tasks). Every question above is taken verbatim from the official room page (fetched 7 Dec 2026). No public walkthrough exists for this room — it is new (content dated Oct 2025) — so the answers above rest on the official room text itself, and no second source corroborates them. The two Task 5 flags are lab-only values inside the static-site exercise and are not published anywhere public; do not invent flag values for them — run the exercise and read the flags from the captured traffic. Two answers have uncertain exact-match strings because no walkthrough confirms what the answer box accepts: Task 3's IDS-evasion answer is given as `Fragmentation attack` (the room text says "detect fragmentation attacks"; "IP fragmentation" or "tiny fragments" are possible alternatives), and Task 4's SMB-authentication answer is given as `Kerberos` (the flow names Kerberos first, then the Key Distribution Center / KDC — either is a possible accepted answer). Difficulty and duration are not stated on the room page, so neither is printed here. This room is NOT Traffic Analysis Essentials (`/room/trafficanalysisessentials`) — do not mix in that room's answers.

## Key takeaways

- NTA is more than Wireshark: logs + full packet capture + flow statistics, correlated with a goal.
- Logs show headers and metadata; only full packets reveal payloads — which is how DNS tunneling (TXT records carrying C2) and a malicious ZIP hidden in an HTTP 200 response are caught.
- TCP sequence numbers expose session hijacking; IP fragment offsets expose IDS-evasion/fragmentation attacks; conflicting ARP replies expose ARP poisoning.
- Endpoint devices generate the bulk of traffic; intermediary devices (firewalls, switches, proxies, IDS/IPS) mostly forward it.
- Kerberos/KDC authentication precedes any SMB session; TLS inspection by a proxy splits one HTTPS flow into two sessions.
- Capture placement is everything: a TAP or SPAN mirror only sees traffic on its own link, and full capture is storage-expensive (1 Gbps for a day ≈ 10.8 TB).

## Sources

- Official room: https://tryhackme.com/room/networktrafficbasics
