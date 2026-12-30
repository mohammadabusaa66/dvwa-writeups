# Authorisation Bypass (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | Authorisation Bypass |
| **OWASP** | A01:2021 – Broken Access Control |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser, `curl` |
| **You will learn** | How to reach a page you are not allowed to see |

## The idea

This page says "only the admin can see this." But the page and the **data** are two different things: the user list comes from a separate endpoint, `get_user_data.php`. If that endpoint doesn't check who you are, any logged-in user can call it directly and read admin-only data. This is **Broken Access Control** — the guard is on the door, not on the safe.

To test it properly you need a **non-admin** account. DVWA ships with `gordonb` / `abc123`. Log in as gordonb and try to reach the data.

## Low

There is no access check anywhere. As gordonb, open the data endpoint directly:

```
/vulnerabilities/authbypass/get_user_data.php
```

Real result — the full user table, even though gordonb is not an admin:

```json
[{"user_id":"1","first_name":"admin","surname":"admin"},
 {"user_id":"2","first_name":"Gordon","surname":"Brown"},
 {"user_id":"3","first_name":"Hack","surname":"Me"}, ...]
```

## Medium

Medium adds a check — but only on the **page** (`index.php`), which now blocks non-admins. The **data endpoint is still open**:

```php
// get_user_data.php only denies on high/impossible:
if ((dvwaSecurityLevelGet()=="high" || =="impossible") && dvwaCurrentUser()!="admin") { deny }
```

So gordonb can't open the page, but calling `get_user_data.php` directly still returns everyone's data. Protecting the page but not the API it calls is no protection at all.

## High

Now the **endpoint itself** checks who you are:

```php
if ((...=="high" || =="impossible") && dvwaCurrentUser() != "admin") {
    print json_encode(array("result"=>"fail","error"=>"Access denied"));
    exit;
}
```

As gordonb:

```json
{"result":"fail","error":"Access denied"}
```

The guard is finally where the data is.

## The fix — Impossible

Impossible keeps the same access check **on every endpoint** that returns data, and also HTML-encodes the output. The rule: check authorization **where the data lives**, on every request, not just on the page that shows a button. Never assume "they couldn't reach this" — they can request the URL directly.

## Common mistakes

- **Testing as admin.** You won't see the bug — log in as a normal user (gordonb) to prove the escalation.
- **Only looking at the page.** The weakness is the `get_user_data.php` endpoint behind it.
- **Trusting a hidden or "admin-only" link.** If the URL works when typed directly, it isn't protected.

## Practice

The other endpoint here is `change_user_details.php` (the **write** side). At Low, can a normal user change another user's details through it? What does that mean for a real app that hides an "edit" button but not the save endpoint?

---

[← JavaScript](../javascript/README.md) | [All DVWA writeups](../README.md) | [Open HTTP Redirect →](../open-http-redirect/README.md)
