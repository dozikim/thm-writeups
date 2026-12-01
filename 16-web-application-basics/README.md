# Web Application Basics

![16 Web Application Basics](../assets/web-application-basics.jpg)

- **Room:** https://tryhackme.com/room/webappbasics
- **Difficulty:** Easy
- **Type:** Walkthrough — theory plus a hands-on practical task against a deployed machine
- **Official description:** "Learn the basics of web applications: HTTP, URLs, request methods, response codes, and headers."

## Learning objectives

- Understand what a web application is and how it runs in a web browser
- Break down the components of a URL and see how it helps access web resources
- Learn how HTTP requests and responses work
- Get familiar with the different types of HTTP request methods
- Understand what different HTTP response codes mean
- Check out how HTTP headers work and why they matter for security

## Tools used

A web browser and `curl` (for the practical task in section 10). The room deploys a machine for the final task — connect to it over the TryHackMe VPN or use the AttackBox, and replace `<MACHINE_IP>` with the deployed machine's IP address.

## Diagrams

### How a web application delivers content

```mermaid
flowchart LR
    A[Web Browser\nthe client] --> B[Web Application Firewall\nfilters malicious traffic]
    B --> C[Web Server\nhosts and delivers content]
    C --> D[Database\nstores users and data]
    D --> C
    C --> B
    B --> A
```

*Diagram: the browser asks for a page, the WAF filters the request, the web server builds the response (pulling data from the database when needed) and sends it back to the browser. The front end — HTML, CSS and JavaScript — is what you see; the back end — server, database and WAF — is the engine underneath. Diagram created for this writeup.*

### Anatomy of an HTTP message

```mermaid
flowchart TB
    subgraph REQ[HTTP Request — client to server]
        R1[Request Line\nMethod + Path + Version] --> R2[Headers\nHost, User-Agent, Cookie ...]
        R2 --> R3[Empty Line]
        R3 --> R4[Body\nform data, JSON, XML ...]
    end
    subgraph RES[HTTP Response — server to client]
        S1[Status Line\nVersion + Status Code + Reason] --> S2[Headers\nContent-Type, Server, Set-Cookie ...]
        S2 --> S3[Empty Line]
        S3 --> S4[Body\nHTML page, JSON data ...]
    end
```

*Diagram: every HTTP message — request or response — has the same shape: a start line, headers, one empty line that marks the end of the headers, and an optional body. The start line is a request line in a request and a status line in a response. Diagram created for this writeup.*

## Methodology

### 1. Introduction

A web application is a program you use without installing anything, as long as you have a modern web browser. This room is the opening of the Web Hacking module in Cyber Security 101, and it covers the building blocks every later web room assumes you know: what the pieces of a web application are, how URLs are structured, how HTTP requests and responses are put together, and which headers keep a web application safe.

**Answer — I am ready to learn about Web Applications!: `No answer needed`**

### 2. Web Application Overview

Delivering a web application takes several components working together:

| Component | Role |
|-----------|------|
| Front end (HTML, CSS, JavaScript) | What runs in the browser — structure, styling and interactivity |
| Web server | Hosts and delivers the application's content |
| Web browser | The tool used to access and interact with web applications |
| Database | Stores the application's data — accounts, preferences, content |
| Web Application Firewall (WAF) | A protective layer that filters incoming traffic and blocks malicious attacks |

**Answers — which component hosts and delivers content for web applications: `web server`; which tool is used to access and interact with web applications: `web browser`; which component filters incoming traffic to block malicious attacks: `web application firewall`**

### 3. Uniform Resource Locator

A URL is a web address that guides your browser to the right resource — a page, a video, a photo. Its parts each do a different job:

| Part | Example | What it does |
|------|---------|--------------|
| Scheme | `https://` | The protocol used to access the site — HTTP, or HTTPS for encrypted communication |
| User | `user@` | Optional login details in the URL — rare and unsafe nowadays |
| Host / Domain | `tryhackme.com` | Which website you are accessing; must be unique and registered |
| Port | `:443` | Which service on the server to talk to — 80 for HTTP, 443 for HTTPS |
| Path | `/room/webappbasics` | The specific file or page on the server |
| Query String | `?search=cyber` | Extra information after `?`, such as search terms or form inputs |
| Fragment | `#section2` | Jumps to a section of the page; starts with `#` |

Two security points worth remembering: HTTPS encrypts the connection between browser and server, and attackers register misspelt look-alike domains — **typosquatting**, e.g. `g00gle.com` — to catch typing mistakes and phish users. Query strings and fragments are user-controlled, so servers must validate and sanitise them to stop injection attacks.

**Answers — which protocol provides encrypted communication between browser and server: `HTTPS`; what is registering misspelt variations of popular domains called: `Typosquatting`; what part of a URL passes additional information such as search terms to the server: `Query String`**

### 4. HTTP Messages

HTTP messages are packets of data exchanged between the client (you) and the web server, and there are two kinds:

- **HTTP Request** — sent by the user to trigger an action on the web application.
- **HTTP Response** — returned by the web server after processing the client's request.

Both follow the same structure from the diagram above: a start line, headers, an **empty line** that separates the headers from the body, and the body itself. That empty line matters — without it, neither side can tell where the headers end and the body begins.

**Answers — which HTTP message is returned by the web server after processing a client's request: `HTTP response`; what follows the headers in an HTTP message: `Empty Line`**

### 5. HTTP Request: Request Line and Methods

A request starts with the **request line**, made of three parts: the HTTP method, the URL path, and the HTTP version — for example `GET /login HTTP/1.1`.

**HTTP/1.1** is the version that became widely adopted and is still the most commonly used: it introduced persistent connections (reusing one connection for several requests) and chunked transfer encoding. HTTP/1.0 came before it (1996); HTTP/2 (2015) added multiplexing and HTTP/3 (2022) runs over QUIC, but 1.1 remains the compatibility baseline.

The common methods, and what each does:

| Method | Purpose | Security note |
|--------|---------|---------------|
| GET | Retrieve data | Never put sensitive data in the URL — it lands in logs, history and referrers |
| POST | Send data, e.g. a form submission or login | Validate and sanitise input — XSS and SQL injection live here |
| PUT | Replace a resource entirely | Enforce authorisation before allowing changes |
| DELETE | Remove a resource | Enforce strict authorisation, like PUT |
| PATCH | Partially update a resource | Data still needs validation |
| HEAD | Retrieve headers only, no body | Useful for checking metadata |
| OPTIONS | Describe the communication options for the target resource — which methods the server supports | Informational, but can reveal more than intended |
| TRACE | Echo the request back | Can be abused (Cross-Site Tracing); best disabled |
| CONNECT | Establish a secure tunnel | Used for HTTPS |

The **URL path** in the request line names the specific resource or endpoint on the server — in `https://tryhackme.com/api/users/123` the path is `/api/users/123`.

**Answers — which HTTP version is the most widely adopted, with persistent connections and chunked transfer encoding: `HTTP/1.1`; which method describes the communication options for the target resource: `OPTIONS`; which component specifies the resource or endpoint being requested: `URL Path`**

### 6. HTTP Request: Headers and Body

Request headers carry extra information about the request as key–value pairs:

| Header | Example | What it does |
|--------|---------|--------------|
| `Host` | `Host: tryhackme.com` | The domain name of the web server the request is for |
| `User-Agent` | `User-Agent: Mozilla/5.0` | Information about the browser making the request |
| `Referer` | `Referer: https://www.google.com/` | The URL the request came from |
| `Cookie` | `Cookie: user_type=student; room=introtowebapplication; room_status=in_progress` | Data the server previously asked the browser to store — sessions, personalisation |
| `Content-Type` | `Content-Type: application/json` | The format of the data in the request body |

When a request sends data — POST and PUT, for example — the data sits in the **request body**. Common body formats are URL Encoded (`application/x-www-form-urlencoded`, the default for form submissions: `key=value` pairs joined by `&`, e.g. `name=Aleksandra&age=27&country=US`), Form Data (`multipart/form-data`, for file uploads), JSON (`application/json`) and XML (`application/xml`).

**Answers — which request header specifies the domain name of the web server: `Host`; what is the default content type for form submissions encoded as key=value pairs: `application/x-www-form-urlencoded`; which part of a request contains host, user agent and content type: `Request Headers`**

### 7. HTTP Response: Status Line and Status Codes

A response starts with the **status line**: HTTP version, a three-digit status code, and a short reason phrase — e.g. `HTTP/1.1 200 OK`. Status codes fall into five categories:

| Range | Category | Meaning |
|-------|----------|---------|
| 100–199 | Informational | The server got part of the request and is waiting for more |
| 200–299 | Success | The request worked — 200 OK, 201 Created |
| 300–399 | Redirection | The resource has moved; a new URL is given |
| 400–499 | Client Error | Something is wrong with the request — 401 unauthorised, 404 not found |
| 500–599 | Server Error | The request was valid but the server failed to complete it — 500 Internal Server Error |

**Answers — which part of a response gives the HTTP version, status code and reason: `Status Line`; which category of codes means the server hit an internal issue: `Server Error Responses`; which status code means the requested resource could not be found: `404`**

### 8. HTTP Response: Headers and Body

Response headers are key–value pairs telling the browser how to handle the response:

| Header | Example | What it does |
|--------|---------|--------------|
| `Date` | `Date: Fri, 23 Aug 2024 10:43:21 GMT` | When the response was created; helps caching and debugging |
| `Content-Type` | `Content-Type: text/html; charset=utf-8` | The type of content in the body and how to interpret it |
| `Server` | `Server: nginx` | Reveals the web server software and version — useful for diagnostics, but it leaks information to attackers, so it is often removed in production |
| `Set-Cookie` | `Set-Cookie: sessionId=38af1337es7a8` | Asks the browser to store a cookie |
| `Cache-Control` | `Cache-Control: max-age=600` | How long the browser may cache the response |
| `Location` | `Location: /index.html` | The new URL for a redirect (3xx) |

Cookies set with `Set-Cookie` take two flags that matter for security: **Secure** means the cookie is only ever sent over HTTPS, so it cannot leak in an unencrypted transmission; **HttpOnly** means JavaScript cannot read the cookie, which blunts cross-site scripting (XSS) attacks that try to steal sessions. The response body holds the actual content — an HTML page, a JSON object, an image — and any user-generated content in it must be sanitised and escaped, again to stop XSS.

**Answers — which response header can reveal the server's software and version: `Server`; which cookie flag ensures the cookie is only sent over HTTPS: `Secure`; which cookie flag prevents JavaScript access to the cookie: `HttpOnly`**

### 9. Security Headers

HTTP security headers are response headers that add a layer of defence against XSS, clickjacking and data leaks. The four covered here:

- **Content-Security-Policy (CSP)** — limits where content may load from. The `script-src` directive defines where scripts can be loaded from, e.g. `Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.tryhackme.com`.
- **Strict-Transport-Security (HSTS)** — forces the browser to always use HTTPS, stopping downgrade attacks. `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` — the `includeSubDomains` directive applies the policy to every subdomain as well.
- **X-Content-Type-Options** — `X-Content-Type-Options: nosniff` stops the browser guessing (sniffing) a file's MIME type, so a file is never executed as something it is not.
- **Referrer-Policy** — controls how much referrer information is sent when following a link (`no-referrer`, `same-origin`, `strict-origin`, `strict-origin-when-cross-origin`).

A site like securityheaders.io will scan any domain and grade its security headers — a quick way to audit a real site after this room.

**Answers — in a CSP, which property defines where scripts can be loaded from: `script-src`; which HSTS directive applies the policy to subdomains too: `includeSubDomains`; which header directive stops browsers interpreting files as a different MIME type: `nosniff`**

### 10. Practical Task: Making HTTP Requests

Time to use everything above against the room's deployed machine. The machine runs a small user-management API; the same requests can be made from the browser-based request tool in the room, or from a terminal with `curl` once you are on the TryHackMe network.

First, list the users with a GET request:

```bash
curl http://<MACHINE_IP>/api/users
```

The response lists the users and contains the flag.

**Answer — make a GET request to `/api/users`, what is the flag: `THM{YOU_HAVE_JUST_FOUND_THE_USER_LIST}`**

Next, update Bob (user 2) — change his country from UK to US with a POST request:

```bash
curl -X POST http://<MACHINE_IP>/api/user/2 \
  -H "Content-Type: application/json" \
  -d '{"country": "US"}'
```

The response confirms the update and returns the flag.

**Answer — make a POST request to `/api/user/2` and update Bob's country from UK to US, what is the flag: `THM{YOU_HAVE_MODIFIED_THE_USER_DATA}`**

Finally, delete user 1 with a DELETE request:

```bash
curl -X DELETE http://<MACHINE_IP>/api/user/1
```

**Answer — make a DELETE request to `/api/user/1` to delete the user, what is the flag: `THM{YOU_HAVE_JUST_DELETED_A_USER}`**

### 11. Conclusion

That is the full tour: the components of a web application, the anatomy of a URL, the structure of HTTP requests and responses, the methods, the status codes, and the headers — including the security headers that turn a working web application into a defended one. The next rooms in the Web Hacking module build directly on this: the same requests, methods and headers are the tools used to find and exploit real web vulnerabilities.

**Answer — I'm ready to move forward and learn more about web application security: `No answer needed`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | I am ready to learn about Web Applications! | `No answer needed` |
| 2 | Which component on a computer is responsible for hosting and delivering content for web applications? | `web server` |
| 3 | Which tool is used to access and interact with web applications? | `web browser` |
| 4 | Which component acts as a protective layer, filtering incoming traffic to block malicious attacks, and ensuring the security of the the web application? | `web application firewall` |
| 5 | Which protocol provides encrypted communication to ensure secure data transmission between a web browser and a web server? | `HTTPS` |
| 6 | What term describes the practice of registering domain names that are misspelt variations of popular websites to exploit user errors and potentially engage in fraudulent activities? | `Typosquatting` |
| 7 | What part of a URL is used to pass additional information, such as search terms or form inputs, to the web server? | `Query String` |
| 8 | Which HTTP message is returned by the web server after processing a client's request? | `HTTP response` |
| 9 | What follows the headers in an HTTP message? | `Empty Line` |
| 10 | Which HTTP protocol version became widely adopted and remains the most commonly used version for web communication, known for introducing features like persistent connections and chunked transfer encoding? | `HTTP/1.1` |
| 11 | Which HTTP request method describes the communication options for the target resource, allowing clients to determine which HTTP methods are supported by the web server? | `OPTIONS` |
| 12 | In an HTTP request, which component specifies the specific resource or endpoint on the web server that the client is requesting, typically appearing after the domain name in the URL? | `URL Path` |
| 13 | Which HTTP request header specifies the domain name of the web server to which the request is being sent? | `Host` |
| 14 | What is the default content type for form submissions in an HTTP request where the data is encoded as key=value pairs in a query string format? | `application/x-www-form-urlencoded` |
| 15 | Which part of an HTTP request contains additional information like host, user agent, and content type, guiding how the web server should process the request? | `Request Headers` |
| 16 | What part of an HTTP response provides the HTTP version, status code, and a brief explanation of the response's outcome? | `Status Line` |
| 17 | Which category of HTTP response codes indicates that the web server encountered an internal issue or is unable to fulfil the client's request? | `Server Error Responses` |
| 18 | Which HTTP status code indicates that the requested resource could not be found on the web server? | `404` |
| 19 | Which HTTP response header can reveal information about the web server's software and version, potentially exposing it to security risks if not removed? | `Server` |
| 20 | Which flag should be added to cookies in the Set-Cookie HTTP response header to ensure they are only transmitted over HTTPS, protecting them from being exposed during unencrypted transmissions? | `Secure` |
| 21 | Which flag should be added to cookies in the Set-Cookie HTTP response header to prevent them from being accessed via JavaScript, thereby enhancing security against XSS attacks? | `HttpOnly` |
| 22 | In a Content Security Policy (CSP) configuration, which property can be set to define where scripts can be loaded from? | `script-src` |
| 23 | When configuring the Strict-Transport-Security (HSTS) header to ensure that all subdomains of a site also use HTTPS, which directive should be included to apply the security policy to both the main domain and its subdomains? | `includeSubDomains` |
| 24 | Which HTTP header directive is used to prevent browsers from interpreting files as a different MIME type than what is specified by the server, thereby mitigating content type sniffing attacks? | `nosniff` |
| 25 | Make a GET request to `/api/users`. What is the flag? | `THM{YOU_HAVE_JUST_FOUND_THE_USER_LIST}` |
| 26 | Make a POST request to `/api/user/2` and update the country of Bob from UK to US. What is the flag? | `THM{YOU_HAVE_MODIFIED_THE_USER_DATA}` |
| 27 | Make a DELETE request to `/api/user/1` to delete the user. What is the flag? | `THM{YOU_HAVE_JUST_DELETED_A_USER}` |
| 28 | I'm ready to move forward and learn more about web application security. | `No answer needed` |

Note on question numbering: one walkthrough numbers its questions 1–9, then jumps to 11, skipping "10" — a numbering typo in that writeup. The per-task question counts (1 + 3 + 3 + 2 + 3 + 3 + 3 + 3 + 3 + 3 + 1) agree across two independent walkthroughs and add up to 28, so the table above is numbered 1–28 with no question missing.

Note on the Task 10 flags: two recent walkthroughs give the flags with underscores (`THM{YOU_HAVE_JUST_FOUND_THE_USER_LIST}` etc.), while an older walkthrough from August 2025 shows the same words without underscores. The underscore form is used here, matching the more recent sources.

## Key takeaways

- A web application is a front end (HTML, CSS, JavaScript) in the browser talking to a back end (web server, database) through a WAF — knowing which piece does what is the first step to testing any of them.
- A URL is scheme, user, host, port, path, query string and fragment; HTTPS encrypts the conversation, and typosquatted look-alike domains are a phishing staple.
- Every HTTP message is start line, headers, empty line, body — requests ask, responses answer with a status line and a code in one of five families (1xx informational, 2xx success, 3xx redirect, 4xx client error, 5xx server error).
- Methods are verbs with meaning: GET reads, POST creates, PUT replaces, DELETE removes, OPTIONS asks what is allowed — and sensitive data never belongs in a GET URL.
- Headers are both a debugging tool and an attack surface: `Server` leaks version information, cookies need `Secure` and `HttpOnly`, and CSP, HSTS, `nosniff` and `Referrer-Policy` are the cheap wins that stop whole classes of attack.
- The practical task proves the point of the whole room: the same GET, POST and DELETE requests from the theory, aimed at a real API, are enough to read, change and delete data.

## Sources

- Official room: https://tryhackme.com/room/webappbasics
