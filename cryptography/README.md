# Cryptography (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | Cryptography |
| **OWASP** | A02:2021 – Cryptographic Failures |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser, `python3` |
| **You will learn** | How weak encryption leaks the secret it is meant to protect |

## The idea

This module is about **misused cryptography** — code that encrypts things but gets a detail wrong. Three classic mistakes show up, one per level: a key you can read, a block mode that leaks structure, and a cipher with no integrity check. Each has a matching attack.

Log in as `admin` / `password`, set the level in **DVWA Security**.

## Low

Low "encrypts" with XOR and a fixed key — and the key, `wachtwoord`, is sitting in the source:

```php
$key = "wachtwoord";
function xor_this($text, $key) { /* XOR each byte with the key */ }
```

XOR is its own inverse: encrypting twice with the same key gives you back the original. So with the key you decode anything:

```
encode "the secret is 1337" -> AwkGSAcSDB0XEFcIEEhFRFxY
decode it with the same key -> the secret is 1337
```

A key that ships in the code is not a secret, and XOR with a known key is not encryption.

## Medium

Medium uses **AES-128-ECB**, and again the key (`ik ben een aardbei`) is hard-coded. You are given three session tokens and asked to forge one for user `sweep` at level `admin`. Because the key is in the source, you can just encrypt your own token:

```
plaintext: {"user":"sweep","ex":9999999999,"level":"admin"}
encrypt with AES-128-ECB + the hard-coded key, hex-encode, submit as the token
```

Real result:

```
Welcome administrator Sweep
```

Even **without** the key, ECB has its own flaw: it encrypts identical 16-byte blocks to identical ciphertext, so you can cut and paste blocks from the tokens you were given to build a new valid one (DVWA ships an `ecb_attack.php` helper for this).

## High

High uses **AES-128-CBC**, but the token carries its own **IV**, and you control it. In CBC the first plaintext block is `Decrypt(C1) XOR IV`, so flipping a byte of the IV flips the matching byte of the decrypted text — **no key needed**.

The token decrypts to `userid:2` (a normal user). User 1 is the admin. The `2` is at position 7, so change IV byte 7 by `'2' XOR '1' = 0x03`, keep the same ciphertext, and submit:

```
unchanged IV -> {"status":200,"user":"Bungle","level":"user"}
flipped  IV -> {"status":200,"user":"Geoffery","level":"admin"}
```

One byte of the IV turned a user into the admin.

## The fix — Impossible

The Impossible level uses **authenticated encryption** (AES-GCM, which produces a tag). If you change a single byte of the ciphertext or the IV, the tag no longer matches and decryption is **rejected** — the bit-flip and cut-and-paste tricks both fail. And the key is not hard-coded.

The lessons: never ship the key in the code, never use ECB for anything with structure, and always use authenticated encryption so tampering is detected.

## Common mistakes

- **Treating XOR or ECB as "encryption".** Both leak; neither hides structure or stops forgery.
- **Letting the user supply the IV** (High). If they control the IV, they control the first block.
- **Encrypting without authenticating.** Without a tag, you can't tell if the ciphertext was changed.

## Practice

At High, which byte of the IV would you flip to turn `userid:2` into `userid:3`? Work out the XOR value first (`'2' XOR '3'`), then test it.

---

[← Open HTTP Redirect](../open-http-redirect/README.md) | [All DVWA writeups](../README.md) | [API →](../api/README.md)
