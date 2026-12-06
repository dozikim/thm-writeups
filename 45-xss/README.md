# XSS

![45 XSS](../assets/xss.jpg)

- **Room:** https://tryhackme.com/room/axss
- **Difficulty:** Easy
- **Duration:** 120 min
- **Type:** Web Application Pentesting — in-depth XSS: reflected, stored, and DOM-based, with root causes, fixes in four languages/frameworks, and two live labs against real CVEs
- **Creator:** Not stated on the room page
- **Official description:** "Explore in-depth the different types of XSS and their root causes."

> **Correction (2026-12-06):** this writeup was previously filed as the classic "Intro to Cross-site Scripting" room. That was the wrong room — this is the "XSS" room at tryhackme.com/room/axss, which goes deeper into causes, fixes, and two real CVEs. The writeup below has been rewritten for axss.

## Learning objectives

- Understand reflected XSS in depth
- Understand stored XSS in depth
- Understand DOM-based XSS in depth
- Learn how to protect against XSS

## Tools used

TryHackMe AttackBox or your own machine over OpenVPN, a web browser, and the two lab VMs started from the room page: a vulnerable copyparty server on port 3923 (Task 5) and a vulnerable Hospital Management System on port 80 (Task 7)

## Diagrams

### The three XSS types — where the payload lives, and how it dodges the Same-Origin Policy

```mermaid
flowchart TD
    A[Attacker injects\nmalicious JavaScript] --> B{Where does the\npayload live?}
    B -->|Echoed in the response\nnever stored| C[Reflected XSS\ncrafted URL or form\nvictim must click]
    B -->|Saved on the server\nruns for every viewer| D[Stored XSS\ncomment, review\nor contact message]
    B -->|Lives in the browser only\nnever reaches the server| E[DOM-based XSS\nURL fragment or query\npage's own JS writes it]
    C --> F[Payload runs in the\nvictim's browser\nsame origin as the site]
    D --> F
    E --> F
    F --> G[SOP bypassed:\nscript runs as the\ntrusted site itself]
    G --> H[Impact: session theft\nphishing, defacement\ndata theft, malware]
```

*Diagram: all three types end the same way — JavaScript running in the victim's browser as the trusted site — but they differ in where the payload lives and whether the server ever sees it. Diagram created for this writeup.*

### The two lab exploits — one reflected, one stored

```mermaid
flowchart LR
    subgraph Lab1["Task 5 — copyparty, CVE-2023-38501 (reflected)"]
        A1[Attacker crafts URL\n?k304=y + CRLF +\n<img onerror=alert(1)>] --> B1[Server injects input\ninto Set-Cookie header\nCRLF not sanitised]
        B1 --> C1[Browser executes\nthe injected script\nsecond line: go to /?h#cc]
    end
    subgraph Lab2["Task 7 — Hospital Management System, CVE-2021-38757 (stored)"]
        A2[Attacker submits\n<script>alert(document.cookie)</script>\nvia Contact form] --> B2[Message saved\nunsanitised in\nthe database]
        B2 --> C2[Receptionist logs in\n(admin / admin123)\nscript fires, cookie shown\nkey: PHPSESSID]
    end
```

*Diagram: the reflected lab smuggles the payload through a response header, the stored lab saves it in the database — in both cases the fix is the same: sanitise input and encode output. Diagram created for this writeup.*

## Methodology

Start the lab machine from the room page when a task needs it (Tasks 5 and 7); the teaching tasks (1–4, 6, 8–10) are reading and code review. The room builds on the Intro to Cross-site Scripting room and assumes basic HTTP and web knowledge. Code is shown in PHP, JavaScript (Node.js), Python (Flask), and C# (ASP.NET) — the point is the reasoning, not the language.

### 1. Introduction — XSS, then and now

Cross-site scripting remains one of the most common web vulnerabilities: a malicious script injected into a benign website runs in a user's browser, exploiting the user's trust in that site. One of the earliest XSS vulnerabilities was recognised in 1999 and led to CERT advisory CA-2000-02. XSS was ranked seventh in the OWASP Top 10 in 2017; in 2021 it was grouped with other injection attacks and ranked third overall. This room goes deeper than the intro room: root causes, fixes, and two real CVEs.

**Answer — "I completed the Intro to Cross-site Scripting room.": No answer needed — checkbox, mark it once you have completed that room.**

### 2. Terminology and Types — three types, one bypass

XSS lets an attacker inject a script into a page viewed by another user, bypassing the **Same-Origin Policy (SOP)** — the browser rule that stops a script on one origin (protocol + hostname + port) from reading data on another origin. An XSS payload runs from the trusted site's own origin, so SOP does not stop it. Test JavaScript in the browser console (Firefox Ctrl+Shift+K, Chrome Ctrl+Shift+J, Safari Cmd+Option+J): `alert(1)`, `console.log(1)`, `btoa("string")` / `atob("...")` for base64, and `alert(document.cookie)` to read the page's cookies.

The three types:

- **Reflected XSS** — user-controlled input is reflected in the response, e.g. a search term echoed back on the results page. The victim must click a crafted link.
- **Stored XSS** — input is saved (database, comment, review, profile) and executed in the browser of every user who views it.
- **DOM-based XSS** — the vulnerability lives in the Document Object Model: the page's own JavaScript takes attacker-controlled input and writes it to the page, without the payload ever being reflected or stored on the server. The least common of the three.

**Answer — "Which XSS vulnerability relies on saving the malicious script?": `Stored XSS`**

**Answer — "Which prevalent XSS vulnerability executes within the browser session without being saved?": `Reflected XSS`**

**Answer — "What does DOM stand for?": `Document Object Model`**

### 3. Causes and Implications — why XSS still happens

The leading causes are: **insufficient input validation and sanitization** (user data is used to build HTML without checking it), **lack of output encoding** (`<`, `>`, `"`, `'`, `&` must be encoded before output in HTML; `'`, `"`, `\` in JavaScript), **improper use of security headers** (e.g. an overly permissive Content Security Policy, or `unsafe-inline` / `unsafe-eval`), **framework and language vulnerabilities** (older frameworks with no built-in escaping, or unpatched flaws), and **third-party libraries** that introduce XSS even when the core app is clean.

The implications: session hijacking (steal the session cookie and impersonate the victim), phishing and credential theft (a fake login prompt inside a trusted site), social engineering (a convincing pop-up on a trusted site), content manipulation and defacement, data exfiltration (anything shown in the browser, including personal and financial data), and malware installation (drive-by downloads).

**Answer — "Based on the leading causes of XSS vulnerabilities, what operations should be performed on the user input?": `validation and sanitization`**

**Answer — "To prevent XSS vulnerabilities, what operations should be performed on the data before it is output to the user?": `encoding`**

### 4. Reflected XSS — the search box that echoes your input

Reflected XSS is a script reflected to the user's browser, usually via a crafted URL or form submission — e.g. a search for `<script>alert(document.cookie)</script>` echoed verbatim on the results page. The fix is to sanitise or HTML-encode the input (`<script>alert('XSS')</script>` becomes `&lt;script&gt;alert('XSS')&lt;/script&gt;`). The room shows the same vulnerable search in four stacks:

**PHP** — vulnerable: `echo "<p>You searched for: $search_query</p>";` with `$search_query = $_GET['q'];`. Fixed: `$escaped_search_query = htmlspecialchars($search_query);` — `htmlspecialchars()` converts `<`, `>`, `&`, `"`, `'` to HTML entities.

**JavaScript (Node.js / Express)** — vulnerable: `res.send('You searched for: ' + searchTerm);` with `searchTerm = req.query.q;`. Fixed: `sanitizeHtml(searchTerm)` from the `sanitize-html` library, which removes unsafe elements and attributes such as script tags. The room also notes `escapeHtml()` as an alternative that escapes `<`, `>`, `&`, `"`, `'`.

**Python (Flask)** — vulnerable: `return f"You searched for: {query}!";` with `query = request.args.get("q")`. Fixed: `escape(query)` from the `html` module (an alias for `markupsafe.escape()`), which converts `<`, `>`, `"`, `'` to HTML entities.

**C# (ASP.NET)** — vulnerable: `Response.Write("User Input: " + userInput);` with `userInput = Request.QueryString["q"];`. Fixed: `HttpUtility.HtmlEncode(userInput)`, which converts `<`, `>`, `&` (and others) to their HTML entity encodings.

**Answer — "Which one of the following characters do you expect to be encoded? `.`, `,`, `;`, `&`, or `#`?": `&`**

**Answer — "Which one of the following characters do you expect to be encoded? `+`, `-`, `*`, `<`, `=`, or `^`?": `<`**

**Answer — "Which function can we use in JavaScript to replace (unsafe) special characters with HTML entities?": `sanitizeHtml()`**

**Answer — "Which function did we use in PHP to replace HTML special characters?": `htmlspecialchars()`**

### 5. Vulnerable Web Application 1 — copyparty, CVE-2023-38501 (reflected XSS)

Start the lab machine. It runs a vulnerable version of **copyparty** on port 3923 (`http://MACHINE_IP:3923`). The reflected XSS is **CVE-2023-38501**: CRLF injection in the `Set-Cookie` response header — user input from the URL is injected into response headers without sanitising carriage-return / line-feed characters. The published exploit is:

```
?k304=y%0D%0A%0D%0A%3Cimg+src%3Dcopyparty+onerror%3Dalert(1)%3E
```

which URL-decodes to `?k304=y` followed by a blank line and `<img src=copyparty onerror=alert(1)>`. Visiting the crafted URL triggers the vulnerability and the server responds with the injected content.

**Answer — "What type of vulnerability is it?": `Reflected XSS`**

**Answer — "Use the above exploit against the attached VM. What do you see on the second line after `go to`?": `/?h#cc`**

### 6. Stored XSS — the comment that runs for every reader

Stored (persistent) XSS happens when user-supplied input is saved and later embedded in pages served to other users without proper sanitisation or escaping — forum posts, product reviews, comments, profile information. The attacker injects a script in an input field; every user who views the stored content runs it, and the script can steal session cookies or act on the user's behalf. Defences: validate and sanitise input (e.g. only alphanumeric characters in a username, only integers in an age field), use output escaping (encode `<`, `>`, `&` in HTML context), apply context-specific encoding (JavaScript encoding in a JavaScript context, percent-encoding in URLs), and practise defence in depth (server-side validation, not client-side only).

The room repeats the fix in four stacks, this time for a stored comment:

**PHP** — vulnerable: the comment is inserted into the `comments` table and later echoed with `echo $row['comment'];` with no sanitisation. Fixed: `htmlspecialchars($row['comment'])` before display (and `mysqli_real_escape_string()` for the SQL-injection side of the same code, which is out of scope here).

**JavaScript (Node.js)** — vulnerable: comments from the database are concatenated into HTML with `` html += `<li>${comment}</li>` ``. Fixed: `sanitizeHtml(comment)` before inserting it, keeping safe formatting (`<b>`, `<i>`) and removing `<script>` and event handlers.

**Python (Flask)** — vulnerable: the comment is saved verbatim and rendered with `render_template_string(''.join(['<div>' + c.content + '</div>' for c in comments]))`. Fixed: `escape(c.content)` for each comment before rendering, converting `&`, `<`, `>`, `'`, `"` to `&amp;`, `&lt;`, `&gt;`, `&#39;`, `&quot;`.

**C# (ASP.NET)** — vulnerable: the comment is inserted and later written out with `Response.Write(reader["Comment"].ToString());`. Fixed: `HttpUtility.HtmlEncode(comment)` before display (and parameterised SQL queries for the SQL-injection side).

**Answer — "What is the name of the JavaScript function we used to sanitize the user input before saving it?": `sanitizeHtml()`**

**Answer — "Which method did we call in ASP.Net C# to sanitize user input?": `HttpUtility.HtmlEncode()`**

### 7. Vulnerable Web Application 2 — Hospital Management System, CVE-2021-38757 (stored XSS)

Start the lab machine. It runs a vulnerable **Hospital Management System** on port 80 (`http://MACHINE_IP`), uploaded years ago and never updated. The stored XSS is **CVE-2021-38757** (exploit published on Packet Storm). To exploit it, click **Contact**, fill in name, email and phone, and submit `<script>alert("Simple XSS")</script>` in the message field. The message is saved unsanitised in the database (`contact.php` inserts `$_POST['txtMsg']` straight into the `contact` table), and any message sent via the Contact page is shown to the Receptionist when they log in — log in via the corresponding tab with username `admin` and password `admin123`.

**Answer — "What type of vulnerability is it?": `Stored XSS`**

**Answer — "Go to the contact page and submit the following message `<script>alert(document.cookie)</script>`. Next, log in as the Receptionist. What is the name of the key from the displayed key-value pair?": `PHPSESSID`**

### 8. DOM-Based XSS — the payload the server never sees

DOM-based XSS is getting scarce because it is completely browser-based: the payload never goes to the server and back. The DOM is the programming interface that represents a web document as a tree (`document` → `html` → `head`/`body` → …), which JavaScript can read and change (`document.createElement()`, `element.append()`). The room's vulnerable static site reads the name from the URL (`new URLSearchParams(window.location.search).get('name')`) and writes it with `document.write("Hello, " + name)` — so `?name=<script>alert("XSS")</script>` executes, and the DOM gains a new element (`<body>` goes from three children to four). The fix avoids `document.write()` and instead escapes the input with `encodeURIComponent(name)` and writes it with `textContent`, so the script is shown as encoded text and the DOM is unchanged.

**Answer — "DOM-based XSS is reflected via the server. (Yea/Nay)": `Nay`**

**Answer — "DOM-based XSS happens only on the client side. (Yea/Nay)": `Yea`**

**Answer — "Which JavaScript method was used to escape the user input?": `encodeURIComponent()`**

### 9. Context and Evasion — the payload has to fit where it lands

An injected payload will land in one of three places: between HTML tags (`<script>alert(document.cookie)</script>` works as-is), within an HTML tag (break out first, e.g. `"><script>alert(document.cookie)</script>`), or inside JavaScript (close the script with `</script>`, or close the string with `'`, end the command with `;`, run yours, and comment out the rest with `//`, e.g. `';alert(document.cookie)//`). Knowing the context is what makes a payload execute.

Filters can be evaded with encoding tricks: a horizontal tab (hex `9`), new line (hex `A`), or carriage return (hex `D`) can break up a blocked keyword, e.g. `<IMG SRC="jav&#x09;ascript:alert('XSS');">` (and `&#x0A;` / `&#x0D;` variants). Payload lists and tiny-payload collections help when length is limited; there are hundreds of evasion techniques and the choice depends on the target, so trial and error is expected.

**Answer — "Which character does `&#x09` represent?": `Tab`**

### 10. Conclusion — why the internals matter

The room's point is that understanding what happens behind the scenes — causes, encoding, contexts — gives you an edge in finding existing exploits and adapting them. The fictional static site in Task 8 demonstrated DOM-based XSS, the type that operates entirely in the browser and is therefore hardest for server-side defences to see.

**Answer — "This room used a fictional static site to demonstrate one of the XSS vulnerabilities. Which XSS type was that?": `DOM-based XSS`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I completed the Intro to Cross-site Scripting room. | No answer needed — checkbox |
| 2 | Which XSS vulnerability relies on saving the malicious script? | `Stored XSS` |
| 2 | Which prevalent XSS vulnerability executes within the browser session without being saved? | `Reflected XSS` |
| 2 | What does DOM stand for? | `Document Object Model` |
| 3 | Based on the leading causes of XSS vulnerabilities, what operations should be performed on the user input? | `validation and sanitization` |
| 3 | To prevent XSS vulnerabilities, what operations should be performed on the data before it is output to the user? | `encoding` |
| 4 | Which one of the following characters do you expect to be encoded? `.`, `,`, `;`, `&`, or `#`? | `&` |
| 4 | Which one of the following characters do you expect to be encoded? `+`, `-`, `*`, `<`, `=`, or `^`? | `<` |
| 4 | Which function can we use in JavaScript to replace (unsafe) special characters with HTML entities? | `sanitizeHtml()` |
| 4 | Which function did we use in PHP to replace HTML special characters? | `htmlspecialchars()` |
| 5 | What type of vulnerability is it? (copyparty, CVE-2023-38501) | `Reflected XSS` |
| 5 | Use the above exploit against the attached VM. What do you see on the second line after `go to`? | `/?h#cc` |
| 6 | What is the name of the JavaScript function we used to sanitize the user input before saving it? | `sanitizeHtml()` |
| 6 | Which method did we call in ASP.Net C# to sanitize user input? | `HttpUtility.HtmlEncode()` |
| 7 | What type of vulnerability is it? (Hospital Management System, CVE-2021-38757) | `Stored XSS` |
| 7 | Go to the contact page and submit the following message `<script>alert(document.cookie)</script>`. Next, log in as the Receptionist. What is the name of the key from the displayed key-value pair? | `PHPSESSID` |
| 8 | DOM-based XSS is reflected via the server. (Yea/Nay) | `Nay` |
| 8 | DOM-based XSS happens only on the client side. (Yea/Nay) | `Yea` |
| 8 | Which JavaScript method was used to escape the user input? | `encodeURIComponent()` |
| 9 | Which character does `&#x09` represent? | `Tab` |
| 10 | This room used a fictional static site to demonstrate one of the XSS vulnerabilities. Which XSS type was that? | `DOM-based XSS` |

Note: 21 questions (10 tasks). Every question above is taken verbatim from the official room page (fetched 6 Dec 2026). Answers are confirmed by the official page text and the anir0y walkthrough, which reports the room solved 100% with 21 answers. Three answers are single-sourced to that walkthrough and should be re-checked in the lab if they ever fail: Task 5's `/?h#cc` (a lab-output value — the walkthrough is the only public source for it); Task 7's `PHPSESSID` (the walkthrough phrases the question as "the name of the default cookie that a PHP application uses to maintain sessions" — the alert shows the PHP session cookie, whose key is `PHPSESSID`); and Task 4's `sanitizeHtml()` (the walkthrough gives it for the exact question, but the room text also mentions `escapeHtml()` as the function that escapes characters to entities, while `sanitizeHtml()` is the function actually used in the room's fixed Node.js code). Task 8's first two questions and Task 10's question are also paraphrased in the walkthrough, but the answers given here (`Nay`, `Yea`, `DOM-based XSS`) follow directly from the official page text. This room is NOT the classic "Intro to Cross-site Scripting" room — do not mix in that room's answers (e.g. `THM{XSS_MASTER}` or the staff-session cookie).

## Key takeaways

- XSS is one root cause with three shapes: reflected (echoed, needs a click), stored (saved, fires for every viewer), and DOM-based (browser-only, never touches the server) — all three bypass the Same-Origin Policy because the script runs as the trusted site.
- The two root causes are missing input validation/sanitisation and missing output encoding; the defence has to cover both paths, or the other one stays open.
- The fix depends on the stack but the idea is the same: PHP `htmlspecialchars()`, Node.js `sanitizeHtml()`, Flask `escape()`, ASP.NET `HttpUtility.HtmlEncode()` — and `encodeURIComponent()` plus `textContent` on the client side for DOM-based XSS.
- Real CVEs make the point concrete: copyparty CVE-2023-38501 smuggles a payload through a `Set-Cookie` header via CRLF injection, and the Hospital Management System CVE-2021-38757 stores a script in a contact message that fires when the Receptionist logs in.
- The payload must fit its context — between tags, inside a tag, or inside JavaScript — and filters can be evaded by breaking up keywords with encoded whitespace such as `&#x09;` (Tab).
- DOM-based XSS is the hardest to detect server-side, because no payload ever reaches the server: WAFs, CSP, and server-side escaping cannot see it.

## Sources

- Official room: https://tryhackme.com/room/axss
