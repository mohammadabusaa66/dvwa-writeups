# XSS (DOM) (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | XSS (DOM) |
| **OWASP** | A03:2021 – Injection |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | How the page's own JavaScript can be tricked into running your script |

## The idea

DOM XSS happens **entirely in the browser**. The page's own JavaScript takes something from the URL and writes it into the page. The server may never even see the dangerous part. Here the language box reads `?default=...` from the address and writes it straight into the page with `document.write`.

Log in as `admin` / `password`, set the level in **DVWA Security**, then change `default` in the address bar.

> This one is client-side, so the proof is the **alert box in your browser** — `curl` can't show it. Each payload below is what you put after `?default=`.

## Low

No checks at all — the JavaScript writes your value into the page:

```
?default=<script>alert(1)</script>
```

The script is written into the page and runs.

## Medium

The server bounces you back to English if it sees `<script`:

```php
if (stripos ($default, "<script") !== false) { header("location: ?default=English"); exit; }
```

So don't use a script tag. The value is written inside a `<select>`, so close that first and use an event handler:

```
?default=</select><img src=x onerror=alert(1)>
```

The `</select>` ends the dropdown, then your `<img>` runs its `onerror`.

## High

High only allows four languages, checked on the server:

```php
switch ($_GET['default']) { case "French": case "English": case "German": case "Spanish": break;
  default: header("location: ?default=English"); exit; }
```

The trick: everything after a `#` (the **fragment**) is **never sent to the server**, but the browser's JavaScript still reads it from the address. So the server sees a valid "English" and is happy, while the browser writes your payload:

```
?default=English#<script>alert(1)</script>
```

The allowlist checks the part before the `#`; the JavaScript uses the whole thing.

## The fix — Impossible

```php
# Don't need to do anything, protection handled on the client side
```

The Impossible page fixes it in the JavaScript: it decodes the value and puts it in as **text**, not as HTML, so the browser never treats it as a tag. The lesson: a DOM bug is fixed in the client code that writes the value — encode or set it as text, never `document.write` raw input.

## Common mistakes

- **Testing with `curl`.** DOM XSS runs in the browser — open the URL in a real browser to see it.
- **Using `<script>` at Medium.** It's blocked; break out of the `<select>` and use `onerror`.
- **Forgetting the `#` at High.** The fragment is the whole point — it hides your payload from the server.

## Practice

Open the Low page, view the page source, and find the small `<script>` that reads `default` and `document.write`s it. Seeing the exact line that trusts the URL is the fastest way to understand DOM XSS.

---

[← Weak Session IDs](../weak-session-ids/README.md) | [All DVWA writeups](../README.md) | [XSS (Reflected) →](../xss-reflected/README.md)
