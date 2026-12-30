# CSRF (DVWA Writeup)

| | |
|---|---|
| **Vulnerability** | CSRF |
| **OWASP** | A01:2021 – Broken Access Control |
| **Levels** | Low, Medium, High, and the Impossible fix |
| **Tools** | A web browser |
| **You will learn** | How to make a logged-in user change their own settings without knowing |

## The idea

CSRF (Cross-Site Request Forgery) abuses something browsers do automatically: when your browser sends a request to a site, it attaches that site's cookies — so you look logged in. If another web page can make your browser fire a request to DVWA, that request runs **as you**.

Here the target is the "change password" form. If an attacker's page can trigger the change, they set your password without knowing it.

Log in as `admin` / `password`, set the level in **DVWA Security**, then open the CSRF page.

> In the examples below the new password is set to `password` (the same one), so nothing really changes — but the **"Password Changed."** message proves the request went through.

## Low

The change is a plain GET with no proof it came from the real form:

```php
if( isset( $_GET[ 'Change' ] ) ) {
    $insert = "UPDATE `users` SET password = '$pass_new' WHERE user = '$current_user';";
```

So this link alone changes the logged-in user's password:

```
/vulnerabilities/csrf/?password_new=hacked&password_conf=hacked&Change=Change
```

Real result:

```
Password Changed.
```

An attacker just hides it on any page you visit, for example an invisible image:

```html
<img src="http://victim-dvwa/vulnerabilities/csrf/?password_new=hacked&password_conf=hacked&Change=Change">
```

Your browser loads the "image", sends your cookies, and your password is changed.

## Medium

Medium checks that the **Referer** header (the page you came from) mentions the site's own name:

```php
if( stripos( $_SERVER[ 'HTTP_REFERER' ], $_SERVER[ 'SERVER_NAME' ] ) !== false ) {
```

This is weak. An attacker whose page sits at a URL that *contains* the target's name passes the check. And on this default Kali build the server name is left blank, so the check passes even with **no Referer at all**:

```
with no Referer:                          Password Changed.
with a Referer that contains the host:    Password Changed.
```

A check that your request "came from the right place" is only as strong as how hard that place is to fake — and a Referer is easy to fake or leave blank.

## High

High needs the anti-CSRF **token** that the real page puts in a hidden field:

```php
checkToken( $token, $_SESSION[ 'session_token' ], 'index.php' );
```

A page on another site can't read that token (the browser's same-origin rule stops it), so a guessed token is bounced:

```
with a wrong token:   302 redirect back to the page (rejected)
with the real token:  Password Changed.
```

So CSRF alone fails at High. It only works if it is **combined with an XSS** bug on the same site, which *can* read the token. One bug protects against CSRF; a second bug (XSS) undoes that protection.

## The fix — Impossible

```php
$data = $db->prepare( 'SELECT password FROM users WHERE user = (:user) AND password = (:password) LIMIT 1;' );
...
if( ( $pass_new == $pass_conf ) && ( $data->rowCount() == 1 ) ) {   // current password matched
```

The change needs the **current password**. An attacker firing a blind request from another site doesn't know it, so the change fails. Add the token and a prepared statement, and CSRF is closed.

## Common mistakes

- **Testing without being logged in.** CSRF rides your existing session — you must be logged in for the request to count.
- **Thinking the Referer check is real security.** It is trivially faked or blank.
- **Expecting High to fall to CSRF alone.** It needs the token, so you need an XSS too.

## Practice

Build the attack page: a tiny HTML file with the hidden `<img>` above, open it while logged in to DVWA (Low), and watch your password change. Then set a password you'll remember and change it back.

---

[← Command Injection](../command-injection/README.md) | [All DVWA writeups](../README.md) | [File Inclusion →](../file-inclusion/README.md)
