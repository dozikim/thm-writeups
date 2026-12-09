# Containers - DoorDasher's Demise

![60 Containers - DoorDasher's Demise](../assets/container-security-aoc2025-z0x3v6n9m2.jpg)

- **Room:** https://tryhackme.com/room/container-security-aoc2025-z0x3v6n9m2
- **Difficulty:** Medium
- **Duration:** 60 min
- **Type:** Advent of Cyber 2025 — Day 14: Docker container security and escaping through an exposed Docker socket
- **Creator:** Not stated on the room page
- **Official description:** "Continue your Advent of Cyber journey and learn about container security."

## Learning objectives

- Learn how containers and Docker work, including images, layers, and the container engine.
- Explore Docker runtime concepts (sockets, daemon API) and common container escape/privilege-escalation vectors.
- Apply these skills to investigate image layers, escape a container, escalate privileges, and restore the DoorDasher service.
- DO NOT order "Santa's Beard Pasta".

## Tools used

The Docker CLI (`docker ps`, `docker exec -it`) on the target machine as user `mrbombastic`, shells inside the containers (`sh` in uptime-checker, `bash` in deployer), standard commands (`ls -la`, `whoami`, `cat`, `sudo`), and a browser for the defaced site on port 5001 and the news site on port 5002.

## Diagrams

### Containers share a kernel; VMs carry a whole OS

```mermaid
flowchart TD
    A[Host hardware] --> B[Hypervisor]
    B --> C[Guest OS + app]
    B --> D[Guest OS + app]
    A --> E[Host OS kernel]
    E --> F[Container engine]
    F --> G[App + dependencies]
    F --> H[App + dependencies]
    F --> I[App + dependencies]
```

*Diagram: containers isolate applications and dependencies on the shared host kernel, which is why they are lightweight — and why kernel-level access breaks the isolation. Diagram created for this writeup.*

### The socket is the escape hatch

```mermaid
flowchart LR
    A[mrbombastic shell\non target VM] -->|docker exec| B[uptime-checker\nmonitoring container]
    B --> C{/var/run/docker.sock\nmounted inside?}
    C -->|Yes| D[Host Docker daemon API\nfull control]
    D -->|docker exec| E[deployer container\nrecovery script + flag]
    E -->|sudo recovery script| F[DoorDasher restored\non port 5001]
```

*Diagram: one mounted socket turns a monitoring container into host-level control. Diagram created for this writeup.*

## Methodology

The story: DoorDasher, Wareville's food-delivery site, was seized by King Malhare's bandit bunnies and rebranded as "Hopperoo", serving fragments of Santa's beard as noodles. A security engineer wrote a restoration script, but Sir CarrotBaine locked him out before he could run it. The SOC team still has access through its monitoring pod — the uptime-checker container. Escape, escalate, restore.

### 1. Introduction — start the machine

Start the lab machine (full-screen works better than split view here; switching tabs in split view can kick you out of a container) and take the `mrbombastic` shell.

**Answer — "Tell me more!": No answer needed — checkbox.**

### 2. Container Security

Containers solve the classic deployment pains — installation quirks, environment-dependent troubleshooting, version conflicts — by packaging an application with its dependencies in one isolated unit. Unlike a VM, which runs a full guest OS on a hypervisor, a container shares the host OS kernel and isolates only the application, so it is lightweight and fast to start. Docker is the container engine: images are built in layers from a Dockerfile, and the CLI talks to a daemon that builds, runs and manages the containers.

That client–daemon split is where the danger lives. The daemon exposes an API over a Unix socket, `/var/run/docker.sock`. If that socket is mounted inside a container, code in the container can command the host daemon — create privileged containers, exec into any other container, effectively root on the host. Docker's Enhanced Container Isolation blocks socket mounting by default, but test and monitoring containers are often given it anyway.

**Enumerate.** List what is running:

```bash
docker ps
```

The services tell the story: the main app on port 5001 (browse `http://MACHINE_IP:5001` to see the Hopperoo defacement), `uptime-checker` the monitoring pod, `deployer` where the recovery script lives, and a news site on port 5002.

**Enter the monitoring container and check the socket:**

```bash
docker exec -it uptime-checker sh
ls -la /var/run/docker.sock
```

The socket is there. Confirm the escape by listing the host's containers from inside:

```bash
docker ps
```

Seeing every container from inside uptime-checker proves the isolation is already broken — this container speaks to the host daemon.

**Pivot to deployer and restore:**

```bash
docker exec -it deployer bash
whoami
ls -la /
sudo /recovery_script.sh
cat /flag.txt
```

Refresh `http://MACHINE_IP:5001` and DoorDasher is back. The flag sits in the root directory alongside the recovery script.

**Answer — "What exact command lists running Docker containers?": `docker ps`**

**Answer — "What file is used to define the instructions for building a Docker image?": `Dockerfile`**

**Answer — "What's the flag?": `THM{DOCKER_ESCAPE_SUCCESS}`**

**Bonus.** The news site on port 5002 (`http://MACHINE_IP:5002`) contains a secret code, highlighted on the page — and it doubles as the deployer user's password, which they should definitely change.

**Answer — "Bonus Question: There is a secret code contained within the news site running on port `5002`; this code also happens to be the password for the deployer user! They should definitely change their password. Can you find it?": `DeployMaster2025!`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Tell me more! | No answer needed — checkbox |
| 2 | What exact command lists running Docker containers? | `docker ps` |
| 2 | What file is used to define the instructions for building a Docker image? | `Dockerfile` |
| 2 | What's the flag? | `THM{DOCKER_ESCAPE_SUCCESS}` |
| 2 | Bonus Question: There is a secret code contained within the news site running on port `5002`; this code also happens to be the password for the deployer user! They should definitely change their password. Can you find it? | `DeployMaster2025!` |
| 2 | Liked the content? We have plenty more where this came from! Try our Container Vulnerabilities room. | No answer needed — checkbox |

Note: 6 entries (2 tasks) — 4 scored questions plus 2 no-answer items. All four answers agree across at least four independent walkthroughs. The final Container Vulnerabilities checkbox is attested in one full reproduction of the room. The official text places the flag in deployer's root directory (`/`); the exact filename `flag.txt` comes from walkthroughs. No walkthrough reports `sudo` prompting for a password, so the bonus code is not claimed as the sudo password. Difficulty Medium and 60 minutes are from the completed-rooms card.

## Key takeaways

- **A mounted Docker socket is host root** — whoever can write to `/var/run/docker.sock` commands the daemon and every container on the host.
- **Monitoring pods are privileged by accident** — uptime-checker looked harmless but held the keys to the whole deployment.
- **Containers isolate apps, not kernels** — sharing the host kernel is what makes them fast, and what makes runtime access so powerful.
- **Enumerate before you escape** — `docker ps` mapped the app, the weak link, the target and the bonus in one command.
- **Secrets in page content are still secrets** — the deployer password sat highlighted on a public news page.
- **Defence is configuration** — keep the socket out of containers, drop privileges, and treat daemon API access as the crown jewels.

## Sources

- Official room: https://tryhackme.com/room/container-security-aoc2025-z0x3v6n9m2
