# XSS (Stored) (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | XSS (Stored) |
| **OWASP** | A03:2021 – Injection |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | How a saved comment can run a script on every visitor |

## The idea

Stored XSS is the dangerous cousin of reflected XSS. Here your input is **saved** — the guestbook keeps your name and message and shows them to **everyone** who opens the page. So one injection runs in every visitor's browser, not just your own.

Log in as `admin` / `password`, set the level in **DVWA Security**, then use the guestbook form.

> `curl` can't run JavaScript, so below we confirm the payload is **stored unescaped**. (The test entries were deleted afterwards.)

## Low

The message is escaped for the database but never HTML-encoded, so a script tag is stored and served as-is:

```php
$message = mysqli_real_escape_string( ..., $message );   // safe for SQL, not for HTML
$query = "INSERT INTO guestbook ( comment, name ) VALUES ( '$message', '$name' );";
```

Put this in the **message** box:

```
<script>alert(1)</script>
```

It is saved and comes straight back on the page:

```
<script>alert(1)</script>
```

Every person who opens the guestbook now runs it.

## Medium

Medium cleans the **message** properly (`strip_tags` + `htmlspecialchars`) but only half-guards the **name**, where it deletes the literal lower-case `<script>`:

```php
$message = htmlspecialchars( strip_tags( ... ) );   // name is weaker:
$name = str_replace( '<script>', '', $name );
```

So inject through the **name** field with a tag that isn't `<script>`:

```
<img src=x onerror=alert(1)>
```

Stored and served unescaped:

```
<img src=x onerror=alert(1)>
```

The name box has `maxlength="10"` in the page, but that is only in the browser — send the request straight (dev tools, Burp or `curl`) and the limit is gone.

## High

High upgrades the name filter to the same `s…c…r…i…p…t` regex as reflected XSS. The word "script" is dead, so use an event handler again — in the **name** field:

```
<img src=x onerror=alert(2)>
```

```
<img src=x onerror=alert(2)>
```

## The fix — Impossible

```php
$message = htmlspecialchars( $message );
$name    = htmlspecialchars( $name );
$data = $db->prepare( 'INSERT INTO guestbook ( comment, name ) VALUES ( :message, :name );' );
```

Both fields are HTML-encoded, and a prepared statement stops SQL injection too. Your tag is stored as plain text and shown as plain text:

```
&lt;script&gt;alert(1)&lt;/script&gt;
```

## Common mistakes

- **Only attacking the message at Medium/High.** It's cleaned — the weak field is the name.
- **Trusting `maxlength`.** It's a browser hint, not a server check.
- **Forgetting stored XSS hits everyone.** Test it, then delete your entry so you don't leave live script in a shared lab.

## Practice

Set Low, post a harmless `<b>hello</b>` as the message, and watch it render as **bold** instead of text — that is the whole bug in one line. Then remove the entry.

---

[← XSS (Reflected)](../xss-reflected/README.md) | [All DVWA writeups](../README.md) | [CSP Bypass →](../csp-bypass/README.md)
