# How Websites Work

![03 How Websites Work](../assets/how-websites-work.jpg)

- **Room:** https://tryhackme.com/room/howwebsiteswork
- **Difficulty:** Easy
- **Type:** Premium walkthrough — Pre-Security path, "How the Web Works" section
- **Official description:** "To exploit a website, you first need to know how they are created."
- **Official objective:** "By the end of this room, you'll know how websites are created and will be introduced to some basic security issues."
- **Lab / VM needed:** None — all exercises use TryHackMe's in-browser simulated site via the green **"View Site"** button. No terminal tools are required.

## Learning objectives

- Front End (Client-Side) vs Back End (Server-Side)
- HTML structure and attributes (`class`, `id`, `src`)
- JavaScript and the DOM (`getElementById`, `innerHTML`, events)
- Sensitive Data Exposure — secrets left in client-delivered code
- HTML Injection — unsanitized user input rendered as live HTML, a precursor to XSS

## Tools used

Web browser, **View Page Source** (right-click → View Page Source, `Ctrl+U`), **View Frame Source** (right-click on the simulated page frame), browser DevTools (`F12`) as a concept. No Burp, Nmap, curl or terminal command is required by any task.

## Diagrams

### How a website loads

```mermaid
flowchart LR
    A[Browser\nFront End] -->|HTTP request| B[Web server\nBack End]
    B -->|HTML + CSS + JS| A
    A --> C[Browser renders\nthe page]
```

*Diagram: the request/response model — the browser requests, the server responds, the browser renders. Diagram created for this writeup.*

### Front end vs back end

```mermaid
flowchart TD
    A[Website] --> B[Front End - Client-Side]
    A --> C[Back End - Server-Side]
    B --> D[HTML - structure]
    B --> E[CSS - styling]
    B --> F[JavaScript - interactivity]
    C --> G[Processes requests\nReturns a response]
```

*Diagram: the three front-end languages and what each one does. Diagram created for this writeup.*

## Methodology

### 1. Orient — how websites work

Read Task 1 and map the model: browser (client / front end) requests → web server (back end) responds → browser renders HTML/CSS/JS.

**Answer — component rendered by the browser: `Front End` (Client-Side)** — the room defines them as the same thing. Note: walkthroughs report both wordings, so record it as Front End (Client-Side) rather than one spelling alone.

### 2. HTML

In the in-browser editor, inspect the sample document structure (`DOCTYPE → html → head/title → body → h1/p/img`) and note `class` vs `id` vs `src`.

**Broken image:** compare the two cat tags — `<img src='img/cat-1.jpg'>` vs `<img src='img/cat-2'>` — the second is missing the file extension. Fix it and re-render.

**Answer: `HTMLHERO`**

**Add a dog image on line 11** — add `<img src="img/dog-1.png">` below the second cat image and re-render.

**Answer: `DOGHTML`**

### 3. JavaScript

Click "View Site" and add JavaScript that changes the demo element's content to "Hack the Planet":

```js
document.getElementById("demo").innerHTML = "Hack the Planet";
```

**Answer: `JSISFUN`**

Then add a button that changes the element's text to "Button Clicked":

```html
<button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>
```

No answer needed for the button step — it demonstrates wiring a change to a user event with `onclick`.

### 4. Sensitive Data Exposure

Click "View Site" → right-click the simulated page → **View Frame Source** (plain View Source is not enough, because the simulated page is in a frame) → find a multi-line HTML comment near the end of `<body>` containing login credentials. Confirm by entering them in the site login.

**Answer — password hidden in the source code: `testpasswd`**

### 5. HTML Injection

The page's `sayHi()` function reads the "What's your name?" field and writes it with `.innerHTML` — for example `document.getElementById("welcome-msg").innerHTML = "Welcome " + name;` — with no sanitization, so markup is rendered, not displayed as text. Submit HTML instead of a plain name:

```html
<a href="http://hacker.com"></a>
```

The browser renders it as a live link, proving HTML Injection.

**Answer: `HTML_INJ3CTI0N`** — note the zero `0` before the final `N`. One walkthrough spells it `HTML_INJ3CTION` (letter `O`); two of three sources agree on the `0` spelling, so that is the verified form.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What component is rendered by the browser? / How do websites work? | `Front End` (Client-Side) |
| 2 | Fix the broken cat image | `HTMLHERO` |
| 2 | Add a dog image on line 11 | `DOGHTML` |
| 3 | Change demo text to "Hack the Planet" with JavaScript | `JSISFUN` |
| 3 | Add a button that changes the element's text to "Button Clicked" | No answer needed — add `<button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>` |
| 4 | What is the password hidden in the source code? | `testpasswd` |
| 5 | Inject HTML — submit a link to hacker.com instead of a plain name | `HTML_INJ3CTI0N` |

This room's "flags" are short lab answers, not `THM{...}` flags.

## Key takeaways

- **Anything delivered to the browser is public.** HTML, inline JS, CSS, comments and referenced files are all sent to every visitor — never put secrets in client-side code.
- **View Source is a legitimate first recon step** for both pentesting and SOC triage of a defaced/compromised page.
- **`.innerHTML` is the sink.** The same API that makes Task 3 work makes Task 5 exploitable; `.textContent` treats input as text. This is the conceptual bridge from HTML Injection to XSS.
- **"Never trust user input"** is the room's core defensive lesson — it applies to form fields, URL parameters, headers and cookies.
- This is a foundational room, not an exploitation room — no real target, no tooling beyond a browser. DNS and HTTP in detail are in the companion rooms *DNS in Detail* and *HTTP in Detail*, not this one.

## Sources

- Official room: https://tryhackme.com/room/howwebsiteswork
