# CSP Bypass (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | CSP Bypass |
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | How a weak Content-Security-Policy still lets a script run |

## The idea

A **Content-Security-Policy (CSP)** is a header that tells the browser which sources of JavaScript it is allowed to run. It's a strong defence against XSS — but only if the policy is tight. A loose policy still lets your script run. This page lets you add a script source and shows you the CSP, so you can see exactly where it leaks.

Log in as `admin` / `password`, set the level in **DVWA Security**. CSP is enforced in the browser, so the proof here is an alert box popping up.

## Low

The policy allows scripts from a long list of sites:

```
Content-Security-Policy: script-src 'self' https://pastebin.com hastebin.com
  www.toptal.com example.com code.jquery.com https://ssl.google-analytics.com https://digi.ninja ;
```

Every site on that list is trusted. So host your script on one of them and include it — DVWA even provides one on an allowed domain:

```
include = https://digi.ninja/dvwa/alert.js
```

The page adds `<script src="https://digi.ninja/dvwa/alert.js">`, the browser sees an allowed source, and it runs. A CSP allowlist is only as safe as the **least** trustworthy site on it.

## Medium

The policy allows inline scripts, as long as they carry a fixed secret value called a **nonce** — but the nonce never changes and is right there in the header:

```
Content-Security-Policy: script-src 'self' 'unsafe-inline' 'nonce-TmV2ZXIgZ29pbmcgdG8gZ2l2ZSB5b3UgdXA=';
```

Whatever you submit is dropped straight into the page, so add an inline script with that exact nonce:

```html
<script nonce="TmV2ZXIgZ29pbmcgdG8gZ2l2ZSB5b3UgdXA=">alert(1)</script>
```

A nonce has to be **random and new every time**. A fixed one printed in the header is just a password everyone can read.

## High

The policy is tight — `script-src 'self'` only. But the page loads its own helper, `source/jsonp.php`, and that helper wraps its answer in a **callback function whose name you choose**:

```
jsonp.php?callback=alert    ->    alert({"answer":"15"})
```

Point the callback at your own function. The response comes from `jsonp.php`, which is `'self'`, so the CSP happily runs it. A JSONP endpoint that reflects your callback name turns a strict CSP into an open door.

## The fix — Impossible

```
Content-Security-Policy: script-src 'self';
```

Plus the JSONP call uses a **hard-coded** callback — you can't choose the function name — and there is no `'unsafe-inline'` and no outside allowlist. Nothing you supply can become code: no friendly domain to abuse, no fixed nonce, no callback to hijack.

## Common mistakes

- **Trying inline script at Low/High.** Those policies don't allow inline — use an allowed *source* (Low) or the JSONP callback (High).
- **Forgetting the exact nonce at Medium.** It must match the header character for character.
- **Testing with `curl`.** CSP is a browser rule — open it in a browser to see the alert (or not).

## Practice

Look at the Low allowlist and ask: if an attacker could post a file to any one of those sites, would the whole CSP fall? That is why short, self-only policies are safer.

---

[← XSS (Stored)](../xss-stored/README.md) | [All DVWA writeups](../README.md) | [JavaScript →](../javascript/README.md)
