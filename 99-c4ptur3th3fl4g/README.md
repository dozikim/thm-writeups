# c4ptur3-th3-fl4g

![99 c4ptur3-th3-fl4g](../assets/c4ptur3th3fl4g.jpg)

- **Room:** https://tryhackme.com/room/c4ptur3th3fl4g
- **Difficulty:** Easy
- **Duration:** 45 min
- **Type:** Challenge — encoding, spectrogram, and steganography puzzles with downloadable files; no target VM
- **Creator:** Not stated on the room page
- **Official description:** "A beginner level CTF challenge"

## Learning objectives

- Recognise common encodings by charset, padding, and shape: leetspeak, binary, Base32 vs Base64, hex, decimal ASCII, and Morse code.
- Distinguish ROT13 (letters only) from ROT47 (all printable ASCII), and peel multi-layer encoding chains in order.
- Read hidden text from an audio spectrogram instead of listening to the file.
- Extract steghide-embedded files from images, with `strings`/`file`/`binwalk` triage.
- Spot archive polyglots (a JPG that is also a ZIP) and data appended after image EOF — and understand why security through obscurity fails.

## Tools used

CyberChef (primary tool for Task 1), Audacity (or SoX / Sonic Visualiser) for the spectrogram, steghide, Aperi'Solve, and standard Linux tools: `strings`, `file`, `binwalk`, `unzip`, plus optional Python one-liners.

## Diagrams

### Recognise the encoding before you decode it

```mermaid
flowchart TD
    A[Encoded string] --> B{Charset and shape?}
    B -->|0/1 in 8-bit groups| C[Binary]
    B -->|Uppercase + 2-7,<br/>up to six = padding| D[Base32]
    B -->|Mixed case,<br/>max two = padding| E[Base64]
    B -->|Pairs of 0-9 a-f| F[Hex / Base16]
    B -->|Numbers roughly 32-126| G[Decimal ASCII]
    B -->|Dots and dashes| H[Morse code]
    B -->|Digits and punctuation<br/>also shifted| I[ROT47]
```

*Diagram: format fingerprints identify the encoding; decoding is then mechanical. Diagram created for this writeup.*

### Where the data hides in Tasks 2–4

```mermaid
flowchart LR
    A[Audio file] -->|spectrogram view| B[Text drawn in<br/>frequency plot]
    C[Image file] -->|steghide extract| D[Hidden text file]
    E[meme.jpg] -->|actually a ZIP| F[Inner PNG]
    F -->|strings / tail| G[Text appended<br/>after image data]
```

*Diagram: frequency domain, embedded payload, mislabelled archive, and appended data — inspect bytes, not extensions. Diagram created for this writeup.*

## Methodology

Answers in this room are case sensitive. There are no `THM{...}` flags — answers are plaintext phrases and words.

### 1. Translation & Shifting

"Translate, shift and decode the following." CyberChef is the workhorse: paste the string, add one operation per layer. CLI equivalents are given where they are short.

1. Leetspeak — `c4n y0u c4p7u23 7h3 f149?` (4=a, 0=o, 7=t, 2=r, 3=e, 1=l, 9=g) → `can you capture the flag?`
2. Binary — 8-bit ASCII groups (`01101100 01100101 ...`), CyberChef `From Binary` → `lets try some binary out!` (no apostrophe).
3. Base32 — uppercase A–Z plus 2–7 with six `=` padding (Base64 never has more than two), `From Base32` → `base32 is super common in CTF's`.
4. Base64 — mixed case with `==` padding, `From Base64` or `echo '<b64>' | base64 -d` → `Each Base64 digit represents exactly 6 bits of data.`
5. Hexadecimal / Base16 — space-separated byte pairs using only 0–9 and a–f, `From Hex` or `xxd -r -p` → `hexadecimal or base16?`
6. ROT13 — `Ebgngr zr 13 cynprf!`; the `13` in the string is the hint. Letters only: `echo 'Ebgngr zr 13 cynprf!' | tr 'A-Za-z' 'N-ZA-Mn-za-m'` → `Rotate me 13 places!`
7. ROT47 — `*@F DA:? >6 C:89E C@F?5 323J C:89E C@F?5 Wcf E:>6DX`; digits and punctuation are shifted too, which ROT13 never touches → `You spin me right round baby right round (47 times)`.
8. Morse code — two lines decode to `TELECOMMUNICATION` / `ENCODING` (singular, no trailing S). Exact accepted case/spacing: Verify in lab, since answers are case sensitive and no public walkthrough transcribes the accepted form.
9. Decimal ASCII — `85 110 112 97 99 107 32 116 104 105 115 32 66 67 68`, `From Decimal` or `''.join(chr(int(x)) for x in s.split())` → `Unpack this BCD`.
10. Five-layer chain — the long Base64 string (beginning `LS0tLS0gLi0tLS0g...`) peels as Base64 → Morse → Binary → ROT47 → Decimal ASCII. Each layer's output format identifies the next: dots/dashes, then 0/1 groups, then symbol-heavy ROT text, then numbers in ASCII range. Final text: `Let's make this a bit trickier...` (plain ASCII apostrophe, three dots — verify in lab if the checker is picky).

### 2. Spectrograms

A spectrogram is a visual representation of the spectrum of frequencies of a signal as it varies with time. Download the audio file (`secretaudio.wav`); played normally it is just beeping/noise. Open it in Audacity and switch the track view from Waveform to **Spectrogram** — the answer is text drawn in the frequency plot. Adjust zoom/frequency range if it is faint. Alternatives: `sox secretaudio.wav -n spectrogram -o spectrogram.png`, or Sonic Visualiser (Pane → Add Spectrogram).

**Answer: Verify in lab** — read the text from the spectrogram; it is shown only in screenshots in public walkthroughs and is not transcribed anywhere, so no value is claimed here.

### 3. Steganography

Steganography conceals a file or message within another file. Download the image and triage it:

```bash
file <image>
strings <image>
exiftool <image>
binwalk <image>
steghide info <image>
steghide extract -sf <image>
```

steghide finds a text file embedded in the image; the answer inside it is `SpaghettiSteg`. Aperi'Solve (which runs many stego tools at once) also gets the steghide hit. The passphrase is not stated in any public source — extraction appears to work with an empty passphrase; verify in lab. Capitalisation (`SpaghettiSteg`, capital S in both parts) rests on a single text source, so confirm it in the lab.

**Answer: `SpaghettiSteg` — Verify in lab.**

### 4. Security through obscurity

Download the file, `meme.jpg`. `steghide extract -sf meme.jpg` fails, and brute-forcing its passphrase is a red herring — do not waste time on it. The JPG is actually (also) a ZIP archive, a polyglot:

```bash
file meme.jpg
binwalk meme.jpg
cp meme.jpg meme.zip
unzip -l meme.zip
unzip meme.zip
```

Inside is one PNG image; its filename and extension are the first answer. (`strings meme.jpg` shows the inner image name directly.) Open the PNG: the visible text `H4ck3r Ch4tz` is a decoy and is rejected. The real hidden text is appended after the PNG data:

```bash
strings <inner>.png | tail
tail -c 200 <inner>.png
```

**Answers: Verify in lab** — the inner filename (a `.png`) and the appended hidden text are shown only in screenshots in public walkthroughs, so no values are claimed here; use the commands above. The hidden text is explicitly not `H4ck3r Ch4tz`.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | `c4n y0u c4p7u23 7h3 f149?` | `can you capture the flag?` |
| 1 | `01101100 01100101 01110100 01110011 00100000 01110100 01110010 01111001 00100000 01110011 01101111 01101101 01100101 00100000 01100010 01101001 01101110 01100001 01110010 01111001 00100000 01101111 01110100 00100001` | `lets try some binary out!` |
| 1 | `MJQXGZJTGIQGS4ZAON2XAZLSEBRW63LNN5XCA2LOEBBVIRRHOM======` | `base32 is super common in CTF's` |
| 1 | `RWFjaCBCYXNlNjQgZGlnaXQgcmVwcmVzZW50cyBleGFjdGx5IDYgYml0cyBvZiBkYXRhLg==` | `Each Base64 digit represents exactly 6 bits of data.` |
| 1 | `68 65 78 61 64 65 63 69 6d 61 6c 20 6f 72 20 62 61 73 65 31 36 3f` | `hexadecimal or base16?` |
| 1 | `Ebgngr zr 13 cynprf!` | `Rotate me 13 places!` |
| 1 | `*@F DA:? >6 C:89E C@F?5 323J C:89E C@F?5 Wcf E:>6DX` | `You spin me right round baby right round (47 times)` |
| 1 | `- . .-.. . -.-. --- -- -- ..- -. .. -.-. .- - .. --- -.` / `. -. -.-. --- -.. .. -. --.` (Morse, two lines) | `TELECOMMUNICATION ENCODING` — Verify in lab for exact case/spacing |
| 1 | `85 110 112 97 99 107 32 116 104 105 115 32 66 67 68` | `Unpack this BCD` |
| 1 | Long Base64 string beginning `LS0tLS0gLi0tLS0gLi0tLS0gLS0tLS0g...` (5-layer chain) | `Let's make this a bit trickier...` |
| 2 | Download the file | Verify in lab — text drawn in the audio spectrogram (Audacity Spectrogram view) |
| 3 | Decode the image to reveal the answer. | `SpaghettiSteg` — Verify in lab |
| 4 | Download and get 'inside' the file. What is the first filename & extension? | Verify in lab — inner `.png` filename inside `meme.jpg` (a ZIP polyglot): `unzip -l meme.jpg` |
| 4 | Get inside the archive and inspect the file carefully. Find the hidden text. | Verify in lab — text appended after the inner PNG data: `strings <inner>.png \| tail` (not `H4ck3r Ch4tz`) |

Note: 14 entries (4 tasks) — every prompt is scored; there are no checkbox tasks. Verification: slug `c4ptur3th3fl4g` (no hyphens), Easy, 45 min verified against Bharat's completed-list card; question wording follows the official room. Task 1 answers were decoded independently from the official strings and match public walkthroughs; the five-layer chain order (Base64 → Morse → Binary → ROT47 → Decimal) is confirmed by multiple walkthroughs. Three answers (Task 2 spectrogram text, Task 4 inner filename, Task 4 hidden text) exist only inside screenshots in every public walkthrough found, so they are marked Verify in lab with the exact method rather than guessed. Task 1 Q8's exact accepted case/spacing and Task 3's `SpaghettiSteg` capitalisation (single text source) also need lab confirmation, since the room states answers are case sensitive. Creator is not stated on the room page, so none is claimed.

## Key takeaways

- **Encoding is not encryption.** Every Task 1 layer is keyless and reversible by recognition alone.
- **Fingerprints identify the format.** Padding count separates Base32 from Base64; charset and group size separate hex, binary, decimal, and Morse; shifted digits/punctuation means ROT47, not ROT13.
- **Peel chains layer by layer.** Each decoded output's format tells you the next operation.
- **Data hides in the frequency domain.** A spectrogram turns beeping noise into readable text.
- **Extensions lie.** `meme.jpg` was a ZIP; check magic bytes with `file`/`binwalk` and look for data appended after EOF.
- **Decoys are information.** `H4ck3r Ch4tz` being rejected, and the steghide passphrase dead end, both tell you to change layer or method.
- **Security through obscurity fails** the moment someone inspects the bytes instead of the surface.

## Sources

- Official room: https://tryhackme.com/room/c4ptur3th3fl4g
