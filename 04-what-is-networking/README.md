# What is Networking?

![04 What Is Networking](../assets/what-is-networking.jpg)

- **Room:** https://tryhackme.com/room/whatisnetworking
- **Difficulty:** Easy · 60 min
- **Type:** Theory + interactive browser simulations — Pre Security Learning Path, Network Fundamentals module
- **Official description:** "Begin learning the fundamentals of computer networking in this bite-sized and interactive module."
- **Lab / VM needed:** No full VM / AttackBox. Tasks 3 and 4 use a deployable "View Site" simulation.

## Learning objectives

- Define a network and the Internet (private vs public networks)
- Identify devices on a network — IP vs MAC address
- Understand IPv4 structure (octets), public vs private IP, and why IPv6 exists
- Understand MAC spoofing and why MAC-based access control is weak
- Use `ping` / ICMP to test reachability

## Tools used

`ping` (ICMP), `ping -c 4 <IP>`, MAC spoofing via the simulation web UI (copy a MAC address, paste it over another device's field, click "Request Site"), browser "View Site" / deployable interactive lab.

Not used in this room: `nmap`, `traceroute`, `whois`, `dig`, `netstat`, `ifconfig` / `ipconfig`, TCP-port tools. OSI, TCP/IP, encapsulation and ports belong to the follow-on rooms (Introductory Networking, Networking Concepts) — not this one.

## Diagrams

### IP vs MAC — two different identifiers

```mermaid
flowchart TD
    A[Device on a network] --> B[IP address]
    A --> C[MAC address]
    B --> D[Logical, changeable\nRoutes across networks\nIPv4: 4 octets, e.g. 192.168.1.77]
    C --> E[Physical, factory-assigned\n12 hex chars, e.g. a4:c3:f0:85:ac:2d\nFirst 6 = manufacturer]
```

*Diagram: IP is the logical, changeable address; MAC is the physical, factory-assigned one. Diagram created for this writeup.*

### Ping — ICMP echo request and reply

```mermaid
sequenceDiagram
    participant You as Your machine
    participant Target as 8.8.8.8
    You->>Target: ICMP Echo Request (ping)
    Target->>You: ICMP Echo Reply
    Note over You,Target: Reply received = host is reachable
```

*Diagram: ping sends an ICMP echo request and waits for an echo reply. Diagram created for this writeup.*

## Methodology

### 1. What is networking? What is the Internet?

A network is 2 to billions of connected devices (laptops, phones, cameras, traffic lights) sharing data. The Internet is one giant network of many small (private) networks joined together; public networks connect them. First iteration: ARPANET (late 1960s, US Defence Dept). The World Wide Web was created in 1989.

**Answers — key term for connected devices: `Network`; inventor of the World Wide Web: `Tim Berners-Lee`**

### 2. Identifying devices on a network

- **IP address:** logical, changeable identifier. IPv4 = 4 octets, 32-bit, 2³² ≈ 4.29 billion addresses. Example in the room: `192.168.1.77` (private) / `86.157.52.21` (public, shared, issued by ISP).
- **IPv6:** 2¹²⁸ addresses, more efficient — introduced to solve IPv4 exhaustion.
- **MAC address:** physical, factory-assigned, 12-character hex separated by colons, e.g. `a4:c3:f0:85:ac:2d`; first 6 chars = manufacturer, last 6 = unique device. Like a serial number / fingerprint.
- **MAC spoofing:** pretending to be another device by copying its MAC; breaks poorly-implemented MAC-based firewall / hotel Wi-Fi paywalls.

**Answers — "IP" stands for: `Internet Protocol`; each section of an IP address is called: `Octet` (8 bits, 0–255); number of sections in an IP address: `4`; "MAC" stands for: `Media Access Control`**

**MAC-spoofing lab:**

1. Click **View Site** / deploy the interactive lab.
2. Observe: Alice (green packets, paid) passes the router; Bob (blue packets, unpaid) is dropped to the bin.
3. Copy Alice's MAC address shown in the simulation, paste it over Bob's MAC address field.
4. Click **Request Site** — Bob's packet is now forwarded as if from Alice.
5. Collect the flag.

**Answer — flag: `THM{YOU_GOT_ON_TRYHACKME}`**

Methodology point: this demonstrates MAC addresses are identifiers, not authentication — spoofable, so MAC filtering alone is not security.

### 3. Ping (ICMP)

`ping` uses **ICMP (Internet Control Message Protocol)** echo request / echo reply to measure connectivity and latency. Syntax: `ping <IP address or website URL>`. Installed by default on Linux and Windows.

```bash
ping -c 4 8.8.8.8
```

`-c 4` sends 4 packets — otherwise ping runs indefinitely until Ctrl-C. `8.8.8.8` is Google's public DNS, a standard connectivity test target.

**Answers — protocol ping uses: `ICMP`; syntax to ping 10.10.10.10: `ping 10.10.10.10`; flag from pinging 8.8.8.8: `THM{I_PINGED_THE_SERVER}`**

### 4. Continue your learning

Join the **Intro to LAN** room (next room: DHCP, switches, routers, topologies) and mark done. No answer needed.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What is the key term for connected devices? | `Network` |
| 1 | Who invented the World Wide Web? | `Tim Berners-Lee` |
| 2 | What does "IP" stand for? | `Internet Protocol` |
| 2 | Each section of an IP address is called | `Octet` |
| 2 | How many sections does an IP address have? | `4` |
| 2 | What does "MAC" stand for? | `Media Access Control` |
| 2 | MAC-spoofing lab flag | `THM{YOU_GOT_ON_TRYHACKME}` |
| 3 | What protocol does ping use? | `ICMP` |
| 3 | What is the syntax to ping 10.10.10.10? | `ping 10.10.10.10` |
| 3 | Flag from pinging 8.8.8.8 | `THM{I_PINGED_THE_SERVER}` |
| 4 | Continue your learning — join the Intro to LAN room | No answer needed — mark done and continue |

## Key takeaways

- Networking is the foundation of cybersecurity: every attack/defence (scanning, spoofing, MitM, firewall rules) assumes you understand addressing and reachability.
- **IP ≠ MAC:** IP routes across networks and can change; MAC identifies the physical interface and is factory-assigned — but is spoofable, so never trust it as identity.
- **IPv4 exhaustion is real:** 2³² addresses vs billions of devices is why IPv6 (2¹²⁸) exists and why NAT / private ranges (`192.168.x.x`) matter.
- **Ping/ICMP is a first diagnostic, not just a toy:** echo request/reply tells you if a host is reachable before you try anything more complex.
- This room is deliberately bite-sized: it teaches identification + reachability only. OSI/TCP-IP, ports, DNS and packet analysis are the follow-on rooms.

## Sources

- Official room: https://tryhackme.com/room/whatisnetworking
