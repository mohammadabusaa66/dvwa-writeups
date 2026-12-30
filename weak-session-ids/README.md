# Weak Session IDs (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | Weak Session IDs |
| **OWASP** | A07:2021 – Identification and Authentication Failures |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | Why a guessable session id lets someone take over your session |

## The idea

After you log in, the server gives you a session ID in a cookie, and that ID is your proof of being logged in. If the ID is **predictable**, an attacker can guess a valid one and step straight into someone else's session — no password needed.

DVWA has a "Generate" button that hands out a `dvwaSession` cookie. Log in as `admin` / `password`, set the level in **DVWA Security**, and look at the cookie the server gives you.

## Low

The ID is a counter — it just goes up by one each time:

```php
$_SESSION['last_session_id']++;
$cookie_value = $_SESSION['last_session_id'];
```

Real cookies on three clicks:

```
dvwaSession=1   dvwaSession=2   dvwaSession=3
```

If your ID is `50`, someone else's is `49` or `51`. You can guess every session there is.

## Medium

The ID is the current time:

```php
$cookie_value = time();
```

```
dvwaSession=1798489019      (= the Unix time right now)
```

It looks big and random, but it isn't — if you know roughly **when** a session was created, you only have to try a few seconds' worth of numbers.

## High

The ID is the `md5` of the same counter:

```php
$_SESSION['last_session_id_high']++;
$cookie_value = md5($_SESSION['last_session_id_high']);
```

```
dvwaSession=c4ca4238a0b923820dcc509a6f75849b     (= md5 of 1)
dvwaSession=c81e728d9d4c2f636f067f89cc14862c     (= md5 of 2)
```

A hash **looks** random, but the input is still `1, 2, 3…`. Hash the next few integers yourself and you have the next few session IDs. A hash of a predictable value is still predictable.

## The fix — Impossible

```php
$cookie_value = sha1( mt_rand() . time() . "Impossible" );
setcookie( "dvwaSession", $cookie_value, time()+3600, "...", $_SERVER['HTTP_HOST'], true, true );
```

Three real defences:

1. **Real randomness.** `mt_rand()` mixed with the time makes a value you can't guess or count up to.
2. **`HttpOnly`** (the last `true`), so JavaScript — and therefore an XSS bug — can't read the cookie.
3. **`Secure`** (the other `true`), so it is only sent over HTTPS.

A session ID has to be long, random, and unguessable. Counting, timestamps and hashes of small numbers are none of those.

## Common mistakes

- **Thinking a hash is random.** It only hides the value if the input is unguessable.
- **Reading just one cookie.** Click a few times and watch the pattern — that's where the weakness shows.

## Practice

At High, you're given `md5(1)`. Work out the cookie for session 10 without clicking ten times. (Hint: `echo -n 10 | md5sum`.)

---

[← SQL Injection (Blind)](../sql-injection-blind/README.md) | [All DVWA writeups](../README.md) | [XSS (DOM) →](../xss-dom/README.md)
