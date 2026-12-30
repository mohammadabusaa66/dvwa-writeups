# API (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | API |
| **OWASP** | A01:2021 – Broken Access Control |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser, `curl` |
| **You will learn** | How to find and abuse a hidden API endpoint |

## The idea

This module is a small REST API — the kind a modern front-end calls in the background. The front-end uses **version 2** of the API, but older versions and endpoints are still switched on, and the old ones hand back things the new one was fixed to hide.

> **Setup note:** on this Kali build the API ships without its `vendor/` folder (the PHP dependencies aren't installed) and the web server has no route to it, so the live endpoints return 404 until you run `composer install` inside `vulnerabilities/api/` and wire the route. Everything below comes straight from the module's own source, so the bug is exact even where I can't paste a live response.

## Low — the old version leaks passwords

Every user in the API carries a password hash. The code decides what to return per version:

```php
public function toArray($version) {
    switch ($version) {
        case 1:
            $a = array("id"=>$this->id, "name"=>$this->name,
                       "level"=>$this->level, "password"=>$this->password);  // leaks it
            break;
        default:
        case 2:
            $a = array("id"=>$this->id, "name"=>$this->name,
                       "level"=>$this->level);                               // no password
            break;
    }
    return $a;
}
```

The app calls `/vulnerabilities/api/v2/user/` and gets no passwords. But nobody turned **v1** off, so:

```
GET /vulnerabilities/api/v1/user/
```

returns the same users **with the `password` field**. The fix went into v2; the hole stayed open at v1. This is the classic "old API version still live" bug.

There's a second one in the same module: you fetch a user by number, `GET /v2/user/2`, and there's no check that you're allowed to see user 2. Walk the ids (`/1`, `/2`, `/3`) and you read every account — a **BOLA** (broken object-level authorization) flaw.

## Medium / High

The harder levels put the endpoints behind a login token. But look at how the token is signed (`Login.php`):

```php
private const ACCESS_TOKEN_SECRET  = "12345";
private const REFRESH_TOKEN_SECRET = "98765";
```

The signing secret is hard-coded in the source, so a token "protected" this way can be read and forged — same lesson as the crypto module: a secret in the code is not a secret. The id-walking (BOLA) still applies once you have any valid token.

## The fix — Impossible

- **Retire old versions.** If v2 removed the password, v1 must be gone, not just unused.
- **Check authorization per object**, not just authentication — the caller must own (or be allowed to see) the id they ask for.
- **Never return sensitive fields** like password hashes from any version.
- **Sign tokens with a real secret** kept out of the code, and verify it on every request.

## Common mistakes

- **Leaving old API versions enabled** after fixing the new one. Attackers enumerate `/v1/`, `/v0/`, `/beta/`.
- **Trusting the id in the URL.** Authentication ("who are you") is not authorization ("are you allowed this record").
- **Hard-coding token secrets**, so every token is forgeable.

## Practice

Once the API is running, request the user list at `/v1/` and at `/v2/` and diff the two responses — the extra field in v1 is the whole bug. Then try fetching a user id that isn't yours.

---

[← Cryptography](../cryptography/README.md) | [All DVWA writeups](../README.md)
