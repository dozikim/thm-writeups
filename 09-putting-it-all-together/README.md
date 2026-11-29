# Putting it all together

![09 Putting it all together](../assets/putting-it-all-together.jpg)

- **Room:** https://tryhackme.com/room/puttingitalltogether
- **Difficulty:** Easy
- **Type:** Walkthrough — theory capstone, no machine, browser only
- **Official description:** "Learn how all the individual components of the web work together to bring you access to your favourite web sites."

## Learning objectives

- Recap how a web request works end to end: DNS resolution → TCP/IP protocol stack → HTTP → HTML/CSS/JS rendering
- Understand supporting web components: load balancers (weighted vs round-robin, health checks), CDNs, databases, and WAFs
- Understand how web servers work: web server software (Nginx, Apache, IIS, NodeJS), virtual hosts, static vs dynamic content, front-end vs back-end code
- Put the whole request flow in the correct order via the interactive quiz

## Tools used

None — browser only. No VM, no AttackBox, no command-line tools.

## Diagrams

### The full web request — what happens when you visit a site

```mermaid
flowchart LR
    A[Browser\nrequests URL] --> B[DNS\nname → IP]
    B --> C[TCP/IP\npackets routed]
    C --> D[Load balancer\npicks a server]
    D --> E[Web server\nNginx / Apache]
    E --> F[App + database\nbuild the page]
    F --> G[HTTP response\nHTML / CSS / JS]
    G --> H[Browser renders\nthe page]
```

*Diagram: one page load crosses DNS, the network stack, a load balancer, a web server, an application and a database before the browser renders anything. Diagram created for this writeup.*

### The supporting cast — what sits around the web server

```mermaid
flowchart TD
    A[User] --> B[CDN\nstatic files, cached nearby]
    A --> C[WAF\nfilters attacks]
    C --> D[Load balancer\nhealth checks]
    D --> E[Web server 1]
    D --> F[Web server 2]
    E --> G[Database]
    F --> G
```

*Diagram: the CDN serves static files fast, the WAF filters malicious requests, the load balancer spreads traffic across healthy servers, and the database holds the dynamic data. Diagram created for this writeup.*

## Methodology

### 1. Putting It All Together — the recap

The room recaps the whole "How the Web Works" module: DNS turns a name into an IP, the protocol stack (Ethernet, IP, TCP) moves the packets, HTTP carries the request and response, and HTML, CSS and JavaScript (plus images and video) are what the browser renders.

**Answer: No answer needed — read the recap and tick "I've read this…"**

### 2. Other Components

Four components sit around the basic request:

- **CDN (Content Delivery Network)** — hosts static files on servers close to the user, so pages load faster.
- **Load balancer** — spreads requests across multiple servers. It runs **health checks** to make sure each host is still alive before sending it traffic.
- **Database** — stores the dynamic data (accounts, posts, products) that the application turns into pages.
- **WAF (Web Application Firewall)** — filters incoming requests and helps protect the website against hacking.

**Answers — what hosts static files and speeds up a visit: `CDN`; what a load balancer does to check a host is alive: `health check`; what helps against the hacking of a website: `WAF`**

### 3. How Web Servers Work

Web server software — Nginx, Apache, IIS, NodeJS — serves the site. One server can host many sites using **Virtual Hosts**, which map each domain name to its own site. Content comes in two kinds: **static** content is the same for everyone, **dynamic** content can change (built per user from the database). The front-end code (HTML/CSS/JS) runs in the browser; the back-end code runs on the server — and the client never sees it.

**Answers — what web server software uses to host multiple sites: `Virtual Hosts`; the name for content that can change: `Dynamic`; does the client see the backend code: `Nay`**

### 4. Quiz — order the request

The final task is an interactive drag-and-drop quiz: arrange the blocks describing a web request in the correct order on a timeline. Work from the outside in — the flow starts with the initial request and the DNS lookup, since an IP address is needed before the server can be contacted, and ends with the browser rendering the page. A green border marks a correctly placed block. Completing the order reveals the flag.

**Answer — flag: `THM{YOU_GOT_THE_ORDER}`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Task 1 — I've read this… | No answer needed — read the recap |
| 2 | What can be used to host static files and speed up a clients visit to a website? | `CDN` |
| 3 | What does a load balancer perform to make sure a host is still alive? | `health check` |
| 4 | What can be used to help against the hacking of a website? | `WAF` |
| 5 | What does web server software use to host multiple sites? | `Virtual Hosts` |
| 6 | What is the name for the type of content that can change? | `Dynamic` |
| 7 | Does the client see the backend code? Yay/Nay | `Nay` |
| 8 | Task 4 Quiz — Flag | `THM{YOU_GOT_THE_ORDER}` |

## Key takeaways

- A single page load is a chain, not a step: DNS → TCP/IP → load balancer → web server → application + database → HTTP response → render. Every link in that chain is a place where something can break — or be attacked.
- The supporting components each solve one problem: CDNs solve distance, load balancers solve scale and failure, WAFs filter attacks, databases hold state.
- Virtual hosts and dynamic content are why one server can run many sites and why two users can see different pages from the same URL — and why the back-end code stays hidden from the client.
- This room is the capstone of the "How the Web Works" module: if you can order the request flow, you understand the whole picture the earlier rooms built piece by piece.

## Sources

- Official room: https://tryhackme.com/room/puttingitalltogether
