# Open HTTP Redirect (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | Open HTTP Redirect |
| **OWASP** | A01:2021 – Broken Access Control |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | How an open redirect sends users to an attacker's site |

## The idea

The page sends you on to another URL taken from the `?redirect=` value. If it doesn't check where that URL points, an attacker sends you a link to the **trusted** site that quietly bounces you to their phishing page. The link looks safe because it starts with the real site.

The redirect endpoint is the source file itself, for example `/vulnerabilities/open_redirect/source/low.php?redirect=...`. Log in as `admin` / `password` and set the level in **DVWA Security**.

## Low

It redirects anywhere, with no checks:

```php
header ("location: " . $_GET['redirect']);
```

```
source/low.php?redirect=https://evil.example.com
->  HTTP/1.1 302 Found    location: https://evil.example.com
```

The server sends the victim straight to `evil.example.com`.

## Medium

Medium blocks absolute URLs that start with `http://` or `https://`:

```php
if (preg_match ("/http:\/\/|https:\/\//i", $_GET['redirect'])) { ... blocked ... }
```

So drop the scheme and use a **protocol-relative** URL — `//host` — which the browser still treats as "go to that host":

```
source/medium.php?redirect=https://evil.example.com   ->  500 (blocked)
source/medium.php?redirect=//evil.example.com         ->  302  location: //evil.example.com
```

## High

High says the target must contain the text `info.php`:

```php
if (strpos($_GET['redirect'], "info.php") !== false) { header("location: ...") }
```

That only checks the text is *somewhere* in the URL — so put it in your own address:

```
source/high.php?redirect=https://evil.example.com/info.php
->  302  location: https://evil.example.com/info.php
```

## The fix — Impossible

```php
if (is_numeric($_GET['redirect'])) {
    switch (intval($_GET['redirect'])) {
        case 1: $target = "info.php?id=1"; break;
        case 2: $target = "info.php?id=2"; break;
        ...
    }
}
```

The `redirect` value is a **number**, and the number is mapped to a fixed list of real targets on the server. A user never gets to put a URL into the `Location` header at all.

## Common mistakes

- **Checking the wrong endpoint.** The redirect happens in `source/low.php` (etc.), not the wrapper page.
- **Using `http://` at Medium.** It's blocked — use `//host`.
- **Forgetting `info.php` at High.** Put it anywhere in your evil URL.

## Practice

Why is an open redirect dangerous even though it "only" sends you to another site? Think about a link in an email that starts with your real bank's domain but ends up somewhere else.

---

[← Authorisation Bypass](../authorisation-bypass/README.md) | [All DVWA writeups](../README.md) | [Cryptography →](../cryptography/README.md)
