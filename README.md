# DVWA Writeups: Step-by-Step Solutions for Beginners

Step-by-step solutions for the **Damn Vulnerable Web Application (DVWA)**, the classic app for practising web security. Every writeup shows the real attack, the exact payload and the output — and, just as important, the secure code that fixes it.

DVWA has four security levels. These writeups cover **Low**, **Medium** and **High**, and use the **Impossible** level as the example of correct, secure code. 18 of 18 vulnerabilities are finished so far.

## How to use this repo

1. Install DVWA (on Kali: `sudo apt install dvwa`, then run `dvwa-start`) and log in as `admin` / `password`.
2. Open a vulnerability, set its level in **DVWA Security**, and try it yourself for a few minutes first.
3. If you get stuck, read one step, then try again. Every payload also works by typing it straight into the page.

> **DVWA is insecure on purpose.** Run it only on your own machine, bound to `localhost`. Never put it on the internet.

## The vulnerabilities

| # | Vulnerability | OWASP | You will learn | Writeup |
|---|---|---|---|---|
| 1 | Brute Force | A07 Auth Failures | How to guess a login when nothing limits the number of tries | [Read](brute-force/README.md) |
| 2 | Command Injection | A03 Injection | How a web app can be made to run your shell commands on its server | [Read](command-injection/README.md) |
| 3 | CSRF | A01 Access Control | How to make a logged-in user change their own settings without knowing | [Read](csrf/README.md) |
| 4 | File Inclusion | A03 Injection | How a page that includes files can be pointed at the wrong one | [Read](file-inclusion/README.md) |
| 5 | File Upload | A05 Misconfiguration | How a weak upload form lets you put a script on the server | [Read](file-upload/README.md) |
| 6 | Insecure CAPTCHA | A07 Auth Failures | How a broken "are you human" check can be skipped | [Read](insecure-captcha/README.md) |
| 7 | SQL Injection | A03 Injection | How your input becomes part of a database query, and how to read hidden data | [Read](sql-injection/README.md) |
| 8 | SQL Injection (Blind) | A03 Injection | How to read data when the page never shows it, one yes/no question at a time | [Read](sql-injection-blind/README.md) |
| 9 | Weak Session IDs | A07 Auth Failures | Why a guessable session id lets someone take over your session | [Read](weak-session-ids/README.md) |
| 10 | XSS (DOM) | A03 Injection | How the page's own JavaScript can be tricked into running your script | [Read](xss-dom/README.md) |
| 11 | XSS (Reflected) | A03 Injection | How text from the address bar can run as a script | [Read](xss-reflected/README.md) |
| 12 | XSS (Stored) | A03 Injection | How a saved comment can run a script on every visitor | [Read](xss-stored/README.md) |
| 13 | CSP Bypass | A05 Misconfiguration | How a weak Content-Security-Policy still lets a script run | [Read](csp-bypass/README.md) |
| 14 | JavaScript | A04 Insecure Design | Why you can never trust a check that runs in the browser | [Read](javascript/README.md) |
| 15 | Authorisation Bypass | A01 Access Control | How to reach a page you are not allowed to see | [Read](authorisation-bypass/README.md) |
| 16 | Open HTTP Redirect | A01 Access Control | How an open redirect sends users to an attacker's site | [Read](open-http-redirect/README.md) |
| 17 | Cryptography | A02 Crypto Failures | How weak encryption leaks the secret it is meant to protect | [Read](cryptography/README.md) |
| 18 | API | A01 Access Control | How to find and abuse a hidden API endpoint | [Read](api/README.md) |

⭐ If these writeups help you, please star the repo — it helps other learners find it.

## My other series

- [CTFlearn writeups](https://github.com/pingandprotect/ctflearn-writeups): easy forensics, steganography and web challenges, solved step by step.
- [LLM Red-Teaming CTF writeups](https://github.com/pingandprotect/llm-red-teaming-ctf-writeups): 20 levels of prompt injection against AI models, for beginners.
- [OverTheWire Bandit write-ups](https://github.com/pingandprotect/overthewire-bandit-writeups): all 34 levels of the free game that teaches the Linux command line. No passwords inside.
- [Ping & Protect on YouTube](https://www.youtube.com/@pingandprotect): the videos for all four series.

## Notes

- DVWA is by Robin Wood (digininja) and contributors — https://github.com/digininja/DVWA. This is an unofficial set of study notes, not an official guide.
- The demo accounts and password hashes shown here are DVWA's fixed sample data, the same on every install. They are not real secrets.
- These methods are for learning and for systems you have permission to test.
