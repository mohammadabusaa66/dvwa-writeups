# JavaScript (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | JavaScript |
| **OWASP** | A04:2021 – Insecure Design |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | Why you can never trust a check that runs in the browser |

## The idea

The form will only be accepted with the right secret **token**, and that token is worked out by JavaScript running in your browser. But anything your browser can compute, **you** can compute — so a check that runs on your own machine protects nothing. You just have to read the page's JavaScript and copy what it does.

The goal is to submit the word `success` with a matching token. Log in as `admin` / `password`, set the level in **DVWA Security**.

## Low

The page's script sets the token to `md5(rot13(phrase))`:

```js
document.getElementById("token").value = md5(rot13(phrase));
```

So work it out yourself for the word `success`. `rot13("success")` = `fhpprff`, and `md5("fhpprff")` = `38581812b435834ebf84ebcc2c6424d6`. Submit `phrase=success` with that token:

```
Well done!
```

## Medium

The token here is just the string `XXsuccessXX` **reversed**:

```js
function do_something(e){ var t=""; for(var n=e.length-1;n>=0;n--) t+=e[n]; return t }   // reverse
// token = do_something("XX" + phrase + "XX")
```

Reverse `XXsuccessXX` → `XXsseccusXX`. Submit `phrase=success`, `token=XXsseccusXX`:

```
Well done!
```

## High

High hides the logic in a big obfuscated file, but it comes down to two rounds of SHA-256:

```
token = sha256( sha256("XX" + reverse("success")) + "ZZ" )
```

Compute that (for example in Python) and submit it with `phrase=success`:

```
Well done!
```

The code is harder to read, but it still runs in your browser, so the token is still yours to make.

## The fix — Impossible

The only real fix is to **not keep the secret on the client**. Check something only the server can verify (a server-side token tied to the session), so there is no formula in the page for an attacker to copy.

The whole module is one lesson: **never trust a check that runs in the browser** — validation, price, "you are an admin", a CAPTCHA result, anything. The user controls their own browser.

## Common mistakes

- **Trying to brute-force the token.** You don't need to — read the JavaScript and reproduce it.
- **Missing the `.js` files at Medium/High.** The logic is in `source/medium.js` and `source/high.js`, not only on the page.

## Practice

Open the Low page, read the small `<script>` at the top, and point to the exact line that builds the token. Being able to find that line is the whole skill.

---

[← CSP Bypass](../csp-bypass/README.md) | [All DVWA writeups](../README.md) | [Authorisation Bypass →](../authorisation-bypass/README.md)
