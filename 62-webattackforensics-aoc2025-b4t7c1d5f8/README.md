# Web Attack Forensics - Drone Alone

![62 Web Attack Forensics - Drone Alone](../assets/webattackforensics-aoc2025-b4t7c1d5f8.jpg)

- **Room:** https://tryhackme.com/room/webattackforensics-aoc2025-b4t7c1d5f8
- **Difficulty:** Medium
- **Duration:** 30 min
- **Type:** Advent of Cyber 2025 — Day 15: web attack forensics in Splunk, pivoting from Apache logs to Sysmon
- **Creator:** Not stated on the room page
- **Official description:** TBFC's drone scheduler web UI is getting strange, long HTTP requests containing Base64 chunks, and Splunk raises an alert: "Apache spawned an unusual process."

## Learning objectives

- Detect and analyse malicious web activity through Apache access and error logs.
- Investigate OS-level attacker actions using Sysmon data.
- Identify and decode suspicious or obfuscated attacker payloads.
- Reconstruct the full attack chain using Splunk for Blue Team investigation.

## Tools used

Splunk (Search & Reporting, on the target machine at `http://MACHINE_IP:8000`) over three indexes — `windows_apache_access`, `windows_apache_error`, and `windows_sysmon` — plus a Base64 decoder (the room suggests a Base64 decode site; CyberChef works the same way). The AttackBox browser is used to reach Splunk. No payload is executed: this is a read-only log investigation.

## Diagrams

### Pivoting from the front door to the host

```mermaid
flowchart TD
    A[Apache access logs\nwindows_apache_access] -->|cmd / powershell in uri_query| B[Suspicious request\n+ Base64 chunk]
    B --> C[Apache error logs\nwindows_apache_error]
    C -->|500 / not recognised| D[Attempt reached\nthe backend]
    B --> E[Sysmon\nwindows_sysmon]
    E -->|ParentImage = httpd.exe| F[httpd.exe spawned\ncmd.exe]
    F --> G[cmd.exe ran whoami\nrecon confirmed]
```

*Diagram: one suspicious URL proves little on its own; the error log and Sysmon parent-child relationship prove execution. Diagram created for this writeup.*

### The attack chain reconstructed

```mermaid
flowchart LR
    A[Command injection\nvia web UI / CGI] --> B[powershell.exe -enc\nBase64 payload]
    B -->|UTF-16LE Base64 decode| C[This is now Mine!\nMUAHAAHAA]
    A --> D[Apache httpd.exe]
    D -->|spawns| E[cmd.exe]
    E -->|runs| F[whoami.exe\nenumeration]
```

*Diagram: the injected PowerShell attempt and the successful shell spawn are two views of the same intrusion. Diagram created for this writeup.*

## Methodology

The story: TBFC's drone scheduler web UI is receiving strange, long HTTP requests containing Base64 chunks, and Splunk has alerted that Apache spawned an unusual process. As the Blue Teamer, triage the incident, identify compromised hosts, extract and decode the payloads, and determine the scope by pivoting between web (Apache) logs and host-level (Sysmon) telemetry.

### 1. Introduction — start the machines

Start both the AttackBox (or use a VPN) and the target machine, and allow about 3 minutes for the target to fully boot.

**Answer — "I have successfully started the AttackBox and the target machine!": No answer needed — checkbox.**

### 2. Web Attack Forensics – drone alone

**Log into Splunk.** From Firefox on the AttackBox, open `http://MACHINE_IP:8000` and sign in with the lab credentials given in the room — username `Blue`, password `Pass1234` (lab credentials from the walkthrough; use the values shown in your room if they differ). Set the time range to **Last 7 days** or **All time**; a narrow default range returns "No results found" for these historical events.

**Step 1 — Detect suspicious web commands.** Search the Apache access logs for command-execution strings in requests — the signature of command injection through a vulnerable CGI script such as `hello.bat`:

```spl
index=windows_apache_access (cmd.exe OR powershell OR "powershell.exe" OR "Invoke-Expression") | table _time host clientip uri_path uri_query status
```

The interesting field is `uri_query`. One request carries an encoded PowerShell payload:

```text
cmd=powershell.exe+-enc+VABoAGkAcwAgAGkAcwAgAG4AbwB3ACAATQBpAG4AZQAhACAATQBVAEEASABBAEEASABBAEEA
```

`-enc` is PowerShell's `-EncodedCommand`: the argument is Base64 of UTF-16LE text. Decoding that string gives:

```text
This is now Mine! MUAHAAHAA
```

So the attacker was not just probing — they were announcing ownership of the host. (See the verification note on the decoded wording.)

**Step 2 — Check Apache error logs.** Access logs show the attempt arrived; error logs show whether it reached the backend:

```spl
index=windows_apache_error ("cmd.exe" OR "powershell" OR "Internal Server Error")
```

Use **View: Raw** above the Event field. A request such as `/cgi-bin/hello.bat?cmd=powershell` returning a 500 "Internal Server Error", with a program reported as "not recognized as an internal or external command", means the input was processed server-side but failed during execution — evidence of exploitation, not just scanning. The executable named in this attempt is `powershell.exe`.

**Answer — "What executable did the attacker attempt to run through the command injection?": `powershell.exe`**

**Step 3 — Trace process creation from Apache.** Now pivot to Sysmon and ask what the web server spawned:

```spl
index=windows_sysmon ParentImage="*httpd.exe"
```

Use **View: Table**. Apache should spawn worker threads, not system shells. Results showing `ParentImage = C:\Apache24\bin\httpd.exe` with `Image = C:\Windows\System32\cmd.exe` prove successful command injection: the web attack penetrated the operating system and achieved remote code execution.

**Step 4 — Confirm attacker enumeration.** Attackers who land a shell almost immediately check whose account they are running as:

```spl
index=windows_sysmon *cmd.exe* *whoami*
```

Events showing `cmd.exe` running `whoami` confirm post-exploitation reconnaissance and interactive control of the host. The reconnaissance executable is `whoami.exe`.

**Answer — "What is the reconnaissance executable file name?": `whoami.exe`**

**Step 5 — Hunt for encoded PowerShell payloads.** Finally, check whether any encoded PowerShell actually ran on the host:

```spl
index=windows_sysmon Image="*powershell.exe" (CommandLine="*enc*" OR CommandLine="*-EncodedCommand*" OR CommandLine="*Base64*")
```

`-EncodedCommand` and Base64 in a command line are a common way to hide the real command from log review. If defences worked, this returns no results — the encoded "MUAHAAHAA" message was attempted through the web layer but never executed as a host process. Any results that do appear should be Base64-decoded (UTF-16LE) to recover the attacker's intent.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I have successfully started the AttackBox and the target machine! | No answer needed — checkbox |
| 2 | What is the reconnaissance executable file name? | `whoami.exe` |
| 2 | What executable did the attacker attempt to run through the command injection? | `powershell.exe` |

Note: 3 entries (2 tasks) — 2 scored questions plus 1 no-answer checkbox. Both answers and their question wording agree across two independent walkthroughs, in the order shown (reconnaissance first, injected executable second). Casing: both answers are lowercase with the `.exe` extension — `whoami.exe` and `powershell.exe` — even though the logs and prose also show `PowerShell` capitalised; submit the lowercase filenames. Decoded-message variant: one walkthrough renders the decoded payload as "This is now Mine! MUHAHAHAAAA", but decoding the quoted Base64 string `VABoAGkAcwAgAGkAcwAgAG4AbwB3ACAATQBpAG4AZQAhACAATQBVAEEASABBAEEASABBAEEA` as UTF-16LE actually gives "This is now Mine! MUAHAAHAA", which is the version used above — verify it yourself in your decoder rather than copying either rendering. Single-source details, flagged as lab-verifiable rather than quoted: the Splunk lab credentials (`Blue` / `Pass1234`) are stated in text by one walkthrough and shown only in a screenshot by the other; the final encoded-PowerShell Sysmon query and its "no results if defences worked" interpretation come from one walkthrough; and the exact error-log wording ("not recognized as an internal or external command") is paraphrased by one walkthrough. The five Splunk queries, the `hello.bat` CGI path, the `httpd.exe` → `cmd.exe` parent-child finding, and the Base64 string itself are corroborated across both. Difficulty Medium and 30 minutes are from the completed-rooms card; Day 15 is the Advent of Cyber 2025 placement.

## Key takeaways

- **Correlate, don't just collect** — an odd URL in the access log is a lead; the error log plus Sysmon parent-child data turn it into proof of execution.
- **A web server spawning a shell is a smoking gun** — `httpd.exe` → `cmd.exe` in Sysmon is one of the strongest command-injection indicators there is.
- **`whoami` means interactive control** — enumeration right after code execution shows the attacker is operating the host, not just probing it.
- **Encoded does not mean hidden** — `powershell.exe -enc` is Base64 UTF-16LE; decoding it recovers the attacker's message in seconds.
- **Time range first** — historical lab events vanish under a narrow Splunk default; widen to Last 7 days or All time before concluding there are no results.
- **Failed attempts still count** — a 500 error naming the attempted executable is forensic evidence even when the payload never ran on the host.

## Sources

- Official room: https://tryhackme.com/room/webattackforensics-aoc2025-b4t7c1d5f8
