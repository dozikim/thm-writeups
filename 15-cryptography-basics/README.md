# Cryptography Basics

![15 Cryptography Basics](../assets/cryptography-basics.jpg)

- **Room:** https://tryhackme.com/room/cryptographybasics
- **Difficulty:** Easy
- **Type:** Walkthrough — theory plus short terminal maths practice (Python), no VM
- **Official description:** "Learn the basics of cryptography and symmetric encryption."

## Learning objectives

- Understand what cryptography is for — secure communication in the presence of adversaries, protecting confidentiality, integrity and authenticity
- Learn the core vocabulary: plaintext, ciphertext, cipher, key, encryption and decryption
- Break a Caesar cipher by brute force and understand why its 25-key space makes it insecure
- Compare symmetric encryption (DES, 3DES, AES) with asymmetric encryption (RSA, Diffie-Hellman, ECC) and know when each is used
- Practise the two maths operations behind modern cryptography: XOR and modulo

## Tools used

`python3` (for XOR and modulo calculations in the terminal). No VM is deployed in this room.

## Diagrams

### Plaintext to ciphertext — and back again

```mermaid
flowchart LR
    A[Plaintext\nreadable message] --> B[Encryption\ncipher + key]
    B --> C[Ciphertext\nscrambled, unreadable]
    C --> D[Decryption\ncipher + key]
    D --> E[Plaintext\noriginal message]
```

*Diagram: encryption turns plaintext into ciphertext with a cipher and a key; decryption reverses the process with the same cipher and key. The cipher is public knowledge — only the key must stay secret. Diagram created for this writeup.*

### Symmetric vs asymmetric encryption

```mermaid
flowchart TB
    subgraph SYM[Symmetric encryption]
        S1[One shared key] --> S2[Same key encrypts\nand decrypts]
        S2 --> S3[Fast, good for bulk data\nKey distribution is hard]
    end
    subgraph ASYM[Asymmetric encryption]
        A1[Key pair] --> A2[Public key encrypts\nPrivate key decrypts]
        A2 --> A3[Solves key distribution\nSlower, larger keys]
    end
```

*Diagram: symmetric encryption shares one secret key between both sides, while asymmetric encryption splits the job across a public key anyone may hold and a private key only the owner keeps. In practice the two are combined — asymmetric to agree on a key, symmetric to protect the data. Diagram created for this writeup.*

## Methodology

### 1. Introduction

Cryptography is what lets two parties who have never met talk over an untrusted network and still be sure that nobody read or changed the data, and that they are talking to the right server. Networking connects the devices; cryptography makes the conversation trustworthy. This is the first of three introductory rooms (followed by Public Key Cryptography Basics and Hashing Basics) and needs only basic command-line comfort.

**Answer — I'm ready to start learning about cryptography!: `No answer needed`**

### 2. Importance of Cryptography

Cryptography's ultimate purpose is secure communication in the presence of adversaries — protecting the confidentiality and integrity of the data, and confirming authenticity. You use it constantly without noticing: logging in over HTTPS, an SSH session, your browser checking a bank's certificate, a hash confirming a downloaded file is intact.

Regulation backs this up. Organisations handling payment cards must follow the Payment Card Industry Data Security Standard (PCI DSS), which requires card data to be encrypted both at rest and in transit. Medical records have their own rules depending on the country — HIPAA and HITECH in the USA, GDPR in the EU, DPA in the UK.

**Answer — standard required for handling credit card information: `PCI DSS`**

### 3. Plaintext to Ciphertext

The core vocabulary:

| Term | Meaning |
|------|---------|
| Plaintext | The original, readable message or data before encryption — a document, an image, any binary data |
| Ciphertext | The scrambled, unreadable version of the message after encryption; ideally it leaks nothing about the plaintext except its approximate size |
| Cipher | An algorithm to convert plaintext into ciphertext and back again |
| Key | A string of bits the cipher uses to encrypt or decrypt; the cipher is public, the key must stay secret |
| Encryption | Converting plaintext into ciphertext using a cipher and a key |
| Decryption | The reverse process — converting ciphertext back into plaintext using a cipher and a key |

The guiding principle: recovering the plaintext without the key should be infeasible, even though the cipher itself is public knowledge.

**Answers — what do you call the encrypted plaintext: `Ciphertext`; what do you call the process that returns the plaintext: `Decryption`**

### 4. Historical Ciphers — breaking the Caesar cipher

The Caesar cipher (first century BCE) shifts each letter by a fixed number of places, wrapping from Z back to A. With a right shift of 3, `TRYHACKME` becomes `WUBKDFNPH` (T → W, R → U, Y → B, and so on). To decrypt, shift left by the same amount.

The weakness is the tiny key space: a shift of 26 returns the original text, so there are only **25** useful keys. An attacker simply tries all of them. The challenge ciphertext `XRPCTCRGNEI` falls to the same brute force — a short script tries every shift:

```bash
python3 -c '
ct = "XRPCTCRGNEI"
for k in range(26):
    print(k, "".join(chr((ord(c) - 65 - k) % 26 + 65) for c in ct))
'
```

Only one line is readable English — shift 15 gives `ICANENCRYPT`:

```
...
14  JDBOFODSZQU
15  ICANENCRYPT
16  HBZMDMBQXOS
...
```

Other historical ciphers worth knowing: the Vigenère cipher (16th century), the Enigma machine (World War II) and the one-time pad (Cold War).

**Answer — original plaintext of `XRPCTCRGNEI`: `ICANENCRYPT`**

### 5. Types of Encryption

**Symmetric encryption** uses the same key to encrypt and decrypt — it is also called private key cryptography. It is fast and good for bulk data, but sharing the key securely is the hard part: email an encrypted document and its password through the same channel and anyone reading that mailbox gets both.

| Cipher | Standard | Key size | Status |
|--------|----------|----------|--------|
| DES | 1977 | 56 bits | Broken — a key was recovered in under 24 hours in 1999 |
| 3DES | Stop-gap for DES | 168-bit key, ~112 bits effective | Deprecated in 2019; legacy systems only |
| AES | 2001 | 128, 192 or 256 bits | The current standard |

**Asymmetric encryption** uses a key pair: a public key anyone may hold, and a private key only the owner keeps. Data encrypted with the public key can only be decrypted with the private key, so two strangers can set up secrecy without first sharing a secret. Examples are RSA, Diffie-Hellman (strictly a key-exchange protocol, not an encryption cipher) and elliptic curve cryptography (ECC). It is slower and uses larger keys — RSA needs 2048-bit keys at minimum, while a 256-bit ECC key gives security comparable to a 3072-bit RSA key. Alice and Bob are the conventional fictional parties in every example.

**Answers — is DES still considered secure enough to protect data today: `Nay`; when was AES adopted as an encryption standard: `2001`**

### 6. Basic Math — XOR and modulo

**XOR** (exclusive OR, written ⊕ or `^`) outputs 1 when its two input bits differ:

| A | B | A ⊕ B |
|---|---|-------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Applied bit by bit, `1010 ⊕ 1100 = 0110`. XOR has three properties that make it useful in cryptography: `A ⊕ A = 0`, `A ⊕ 0 = A`, and it is commutative and associative. Together they give a working toy cipher: with plaintext P and key K, the ciphertext is `C = P ⊕ K`, and applying the key again recovers the plaintext — `C ⊕ K = (P ⊕ K) ⊕ K = P ⊕ (K ⊕ K) = P ⊕ 0 = P`. One operation both encrypts and decrypts. In practice the key must be as long as the plaintext.

```bash
python3 -c "print(0b1001 ^ 0b1010)"
# 3  — i.e. 0011 in binary
```

**Answer — what's 1001 ⊕ 1010: `0011`**

**Modulo** (`X % Y`) is the remainder after dividing X by Y, always in the range 0 to Y − 1. Examples: `25 % 5 = 0`, `23 % 6 = 5`, `23 % 7 = 2`. A clock is a good picture — 10 o'clock plus 5 hours is 3, because 15 % 12 = 3. Modulo is not reversible: `x % 5 = 4` is satisfied by infinitely many values of x, and that one-way, wrap-around behaviour is exactly what asymmetric algorithms like RSA and Diffie-Hellman exploit. For large numbers, use a language with arbitrary-precision integers — Python is ideal:

```bash
python3 -c "print(118613842 % 9091)"
# 3565
python3 -c "print(60 % 12)"
# 0
```

**Answers — what's 118613842 % 9091: `3565`; what's 60 % 12: `0`**

### 7. Summary

The room closes by recapping the ground covered: why cryptography matters, the key terms, symmetric and asymmetric ciphers, and the XOR and modulo operations. The next room, Public Key Cryptography Basics, visits the asymmetric cryptosystems in depth.

**Answer — before proceeding to the next room, make sure you have taken note of all the key terms and concepts introduced in this room: `No answer needed`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | I'm ready to start learning about cryptography! | `No answer needed` |
| 2 | What is the standard required for handling credit card information? | `PCI DSS` |
| 3 | What do you call the encrypted plaintext? | `Ciphertext` |
| 4 | What do you call the process that returns the plaintext? | `Decryption` |
| 5 | Knowing that `XRPCTCRGNEI` was encrypted using Caesar Cipher, what is the original plaintext? | `ICANENCRYPT` |
| 6 | Is DES still considered secure enough to protect data today? (Yea/Nay) | `Nay` |
| 7 | When was AES adopted as an encryption standard? | `2001` |
| 8 | What's 1001 ⊕ 1010? | `0011` |
| 9 | What's 118613842%9091? | `3565` |
| 10 | What's 60%12? | `0` |
| 11 | Before proceeding to the next room, make sure you have taken note of all the key terms and concepts introduced in this room. | `No answer needed` |

Note on question 8: the XOR result is `0011` in binary, which is `3` in decimal. The room asks for the binary value, so `0011` is given here; both the official room text (`1010 ⊕ 1100 = 0110` worked example) and the walkthrough consulted agree on the binary form.

## Key takeaways

- Cryptography provides confidentiality, integrity and authenticity; the cipher is public and only the key is secret — security rests entirely on keeping the key secret.
- A small key space means brute force wins instantly: Caesar has only 25 keys, and DES fell for the same reason on a larger scale with its 56-bit key broken in under 24 hours.
- Use AES for symmetric encryption; treat DES and 3DES as legacy to be replaced.
- Symmetric encryption is fast but has a key-distribution problem; asymmetric solves distribution but is slower, so real protocols combine both — asymmetric to agree on a key, symmetric to protect the data.
- XOR (self-inverse) and modulo (one-way) are the maths that keep reappearing, from stream ciphers to RSA and Diffie-Hellman.

## Sources

- Official room: https://tryhackme.com/room/cryptographybasics
