# HTTP in Detail

![11 HTTP in Detail](../assets/http-in-detail.jpg)

- **Room:** https://tryhackme.com/room/httpindetail
- **Difficulty:** Easy
- **Type:** Walkthrough — theory plus an in-browser practical, no VM
- **Official description:** "Learn about how you request content from a web server using the HTTP protocol."

## Learning objectives

- Understand what HTTP and HTTPS are, and why the S in HTTPS matters
- Learn how a URL is structured: scheme, user, host, port, path, query string and fragment
- Learn how HTTP requests and responses are built — the request line, headers, a blank line, and the body
- Learn the four main HTTP methods: GET, POST, PUT and DELETE, and what each one is for
- Learn the common HTTP status codes and the five ranges they fall into
- Learn the key request and response headers: Host, User-Agent, Content-Length, Content-Type and more
- Understand cookies and the Set-Cookie header
- Practise building real requests in the room's in-browser HTTP request/response simulator

## Tools used

The room's in-browser HTTP request/response simulator (no VM is deployed in this room). The simulator lets you pick a method, set a URL and parameters, and shows the raw request and response it produces. `curl` commands are shown below as the equivalent of each simulator step, so the same requests can be reproduced from a terminal.

## Diagrams

### A URL, taken apart

```mermaid
flowchart LR
    A[Scheme\nhttp / https] --> B[User\nusername:password]
    B --> C[Host\ndomain or IP]
    C --> D[Port\n80 HTTP, 443 HTTPS]
    D --> E[Path\n/resource]
    E --> F[Query string\n?id=1]
    F --> G[Fragment\n#section]
```

*Diagram: every part of a URL tells the browser something — the scheme picks the protocol, the host and port pick the server, the path picks the resource, and the query string and fragment add detail. Diagram created for this writeup.*

### An HTTP request and its response

```mermaid
flowchart LR
    A[Client\nbrowser] -->|Request line: GET / HTTP/1.1\nHeaders: Host, User-Agent...\nBlank line, then body| B[Web server]
    B -->|Status line: HTTP/1.1 200 OK\nHeaders: Server, Content-Type...\nBlank line, then body| A
```

*Diagram: a request is a method, a path and a protocol version, followed by headers and an optional body; the response mirrors it with a status line, headers and a body. The blank line in each message is what separates the headers from the body. Diagram created for this writeup.*

## Methodology

### 1. What is HTTP(S)?

HTTP — HyperText Transfer Protocol — is the set of rules your browser uses to talk to a web server, developed by Tim Berners-Lee and his team between 1989 and 1991. Every time you view a website, your browser makes HTTP requests and the server answers with HTTP responses, carrying HTML, images, videos and more.

HTTPS is the same protocol with encryption added (the S stands for secure). It stops anyone in the middle from reading the data you send and receive, and it gives you assurance that you are talking to the real web server and not an impostor.

The room's mock webpage shows the difference in practice: the padlock icon next to the address has a red line through it, meaning the page is served over plain HTTP with no valid certificate. Clicking the crossed-out lock reveals the flag.

**Answers — what does HTTP stand for: `HyperText Transfer Protocol`; what does the S in HTTPS stand for: `secure`; challenge flag: `THM{INVALID_HTTP_CERT}`**

### 2. Requests and Responses

A URL (Uniform Resource Locator) tells the browser exactly where to look for a resource. Its parts are the scheme (`http`, `https`, `ftp`), an optional user login, the host (domain or IP), the port (usually 80 for HTTP and 443 for HTTPS, but any port from 1 to 65535), the path, the query string (extra data such as `?id=1`), and the fragment (the part of the page to jump to).

The room's example request and response show the shape of every HTTP exchange:

```http
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/
```

The first line — `GET / HTTP/1.1` — is the only line truly required. It says which method to use, which resource to fetch, and which protocol version. The headers that follow add detail: which host, which browser, and where the request came from. A blank line ends the request.

```http
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
    <title>TryHackMe</title>
</head>
<body>
    Welcome To TryHackMe.com
</body>
</html>
```

The response starts with its own first line — the protocol version and a status code (`200 OK`, the request succeeded) — then headers describing the server and the content, a blank line, and finally the body itself. The `Content-Length` header tells the browser exactly how many bytes of body to expect: 98 here.

**Answers — HTTP protocol used in the example: `HTTP/1.1`; response header that tells the browser how much data to expect: `Content-Length`**

### 3. HTTP Methods

HTTP methods tell the server what the client wants it to do:

| Method | Purpose |
|--------|---------|
| GET | Get information from the server — fetching a page or an article |
| POST | Submit data to the server — creating a new record, such as a new user account, or logging in |
| PUT | Submit data to update information on the server — changing an email address or a username |
| DELETE | Delete information or a record from the server — removing an uploaded picture |

Picking the right method matters in security testing too: a `GET` request should never change server state, while `POST`, `PUT` and `DELETE` do — so an endpoint that deletes data on a `GET` request is a design flaw worth flagging.

**Answers — method to create a new user account: `POST`; method to update your email address: `PUT`; method to remove an uploaded picture: `DELETE`; method to view a news article: `GET`**

### 4. HTTP Status Codes

The status code in the first line of a response tells you what happened to your request. The codes fall into five ranges:

| Range | Meaning |
|-------|---------|
| 100–199 | Information — the first part of the request was accepted, keep going |
| 200–299 | Success — the request worked |
| 300–399 | Redirection — the resource has moved, go elsewhere |
| 400–499 | Client error — something is wrong with the request |
| 500–599 | Server error — something is wrong on the server's side |

The common codes in this room:

| Code | Meaning |
|------|---------|
| 200 OK | The request was successful |
| 201 Created | A new resource has been created |
| 301 Permanent Redirect | This resource has moved |
| 400 Bad Request | Something is incorrect or missing |
| 401 Not Authorised | You are not allowed to view this resource until you have authorised, most commonly with a username and password |
| 403 Forbidden | You cannot access this resource |
| 404 Page Not Found | The page or resource you requested does not exist |
| 405 Method Not Allowed | This method can't be used with the referenced resource |
| 500 Internal Server Error | The server has encountered an error |
| 503 Service Unavailable | The server cannot handle your request — it is overloaded or down for maintenance |

Note the difference between 401 and 403: 401 means you have not proven who you are yet, while 403 means the server knows who you are and still refuses. And 500 vs 503: 500 is an unexpected crash, 503 is the server deliberately saying it cannot cope right now.

**Answers — code for creating a new user or blog post: `201`; code for a page that doesn't exist: `404`; code when the server cannot reach its database and the application crashes: `503`; code for editing your profile without logging in first: `401`**

### 5. Headers

Headers carry extra information in requests and responses. The ones in this room:

| Header | Direction | Purpose |
|--------|-----------|---------|
| Host | Request | Servers can host multiple websites, so this tells the server which one you are trying to access |
| User-Agent | Request | Tells the server your browser and version, so it can format the site to be compatible |
| Content-Length | Response | Tells the browser how much data to expect |
| Accept-Encoding | Request | Informs the server which compression methods the browser supports |
| Cookie | Request | Data to help the server remember information about you |
| Set-Cookie | Response | Information that gets stored on your computer and sent back to the server |
| Cache-Control | Response | Tells the browser how long to store the content in its cache before requesting it again |
| Content-Type | Response | Lets the browser know what kind of content to expect |
| Content-Encoding | Response | The type of compression the server used |

**Answers — header that tells the server what browser is being used: `User-Agent`; header that tells the browser what type of data is being returned: `Content-Type`; header that tells the server which website is being requested: `Host`**

### 6. Cookies

Servers are stateless — they cannot remember you between requests on their own. Cookies fix that: the server sends a `Set-Cookie` header in its response, your browser stores the data, and it sends it back in a `Cookie` header on later requests. That is how a site remembers that you are logged in, what is in your shopping cart, or which language you prefer.

From a security angle, this is why cookie flags matter: a cookie without the `HttpOnly` flag can be read by JavaScript (which is what makes XSS session theft possible), and one without `Secure` can be sent over plain HTTP.

**Answer — header used to save cookies to your computer: `Set-Cookie`**

### 7. Practical — Making Requests

The room's final task is a hands-on HTTP request/response simulator. Open it with the green "View Site" button, then build each request with the method dropdown, the URL field, and the gear icon for parameters. Each correct request returns a flag in the response. The `curl` equivalents below reproduce the same requests from a terminal (against the simulator's host):

```bash
# 1. GET request to /room
curl http://tryhackme.com/room

# 2. GET request to /blog with the id parameter set to 1
curl "http://tryhackme.com/blog?id=1"

# 3. DELETE request to /user/1
curl -X DELETE http://tryhackme.com/user/1

# 4. PUT request to /user/2 with the username parameter set to admin
curl -X PUT -d "username=admin" http://tryhackme.com/user/2

# 5. POST request to /login with username thm and password letmein
curl -X POST -d "username=thm&password=letmein" http://tryhackme.com/login
```

Notes on the simulator steps:

- For the `/blog` request, use the gear icon to add a URL parameter with key `id` and value `1` — the request line becomes `GET /blog?id=1 HTTP/1.1`.
- For the `/user/1` DELETE, remove the `id` parameter first so the request is a clean `DELETE /user/1 HTTP/1.1`.
- For the PUT and POST, the parameters go in the request body (after the blank line), e.g. the PUT request ends with `Content-Length: 14` and the body `username=admin`.

**Answers — GET /room: `THM{YOU'RE_IN_THE_ROOM}`; GET /blog?id=1: `THM{YOU_FOUND_THE_BLOG}`; DELETE /user/1: `THM{USER_IS_DELETED}`; PUT /user/2 with username=admin: `THM{USER_HAS_UPDATED}`; POST /login with username=thm and password=letmein: `THM{HTTP_REQUEST_MASTER}`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What does HTTP stand for? | `HyperText Transfer Protocol` |
| 2 | What does the S in HTTPS stand for? | `secure` |
| 3 | On the mock webpage on the right there is an issue, once you've found it, click on it. What is the challenge flag? | `THM{INVALID_HTTP_CERT}` |
| 4 | What HTTP protocol is being used in the above example? | `HTTP/1.1` |
| 5 | What response header tells the browser how much data to expect? | `Content-Length` |
| 6 | What method would be used to create a new user account? | `POST` |
| 7 | What method would be used to update your email address? | `PUT` |
| 8 | What method would be used to remove a picture you've uploaded to your account? | `DELETE` |
| 9 | What method would be used to view a news article? | `GET` |
| 10 | What response code might you receive if you've created a new user or blog post article? | `201` |
| 11 | What response code might you receive if you've tried to access a page that doesn't exist? | `404` |
| 12 | What response code might you receive if the web server cannot access its database and the application crashes? | `503` |
| 13 | What response code might you receive if you try to edit your profile without logging in first? | `401` |
| 14 | What header tells the web server what browser is being used? | `User-Agent` |
| 15 | What header tells the browser what type of data is being returned? | `Content-Type` |
| 16 | What header tells the web server which website is being requested? | `Host` |
| 17 | Which header is used to save cookies to your computer? | `Set-Cookie` |
| 18 | Make a GET request to /room | `THM{YOU'RE_IN_THE_ROOM}` |
| 19 | Make a GET request to /blog and set the id parameter to 1 | `THM{YOU_FOUND_THE_BLOG}` |
| 20 | Make a DELETE request to /user/1 | `THM{USER_IS_DELETED}` |
| 21 | Make a PUT request to /user/2 with the username parameter set to admin | `THM{USER_HAS_UPDATED}` |
| 22 | Make a POST request to /login with the username of thm and a password of letmein | `THM{HTTP_REQUEST_MASTER}` |

Note on question 2: the room asks what the S in HTTPS stands for. Three of the four walkthroughs consulted give the answer in lowercase (`secure`); one gives it capitalised (`Secure`). The room accepts the word either way, and lowercase is used here.

## Key takeaways

- HTTP is a plain-text, stateless protocol: every exchange is a request (method, path, version, headers, body) answered by a response (status line, headers, body), separated by a blank line. Reading raw requests and responses is the single most useful skill for web testing.
- Methods carry meaning: GET only fetches, POST creates, PUT updates, DELETE removes. Endpoints that change state on a GET request, or that accept the wrong method, are worth investigating.
- Status codes are a quick diagnostic: 2xx means it worked, 3xx means it moved, 4xx means your request is wrong or unauthorised, 5xx means the server is broken. Knowing 401 vs 403 and 500 vs 503 saves time when triaging a target.
- Headers are where the interesting data lives: User-Agent and Host identify the client and the site, Content-Type and Content-Length describe the response, and Set-Cookie is how a stateless protocol remembers you — which is exactly why cookie flags matter in XSS and session hijacking.
- The simulator's five exercises are the whole HTTP workflow in miniature: build the request line, add parameters in the URL or the body, send it, and read the status line and body of the response.

## Sources

- Official room: https://tryhackme.com/room/httpindetail
