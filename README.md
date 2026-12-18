# apexplanet-cybersec-task3
# Task 3: Web Application Security

**Internship Program:** ApexPlanet Cybersecurity & Ethical Hacking (60-Day Program)  
**Timeline:** Days 25–36  
**Author:** Ayantika Dutta

## Lab Environment
* **Attacker Machine:** Kali Linux / Burp Suite Community Edition
* **Target Application:** DVWA (Damn Vulnerable Web Application) on `http://192.168.18.129/dvwa`
* **Tools Used:** Web Browser, Burp Suite (Proxy & Intruder), Apache2, SecurityHeaders.com

---

## 1. SQL Injection (SQLi)
* **Vulnerability:** Tested the DVWA SQL Injection module at `Low` security.
* **Payloads Used:**
  * `' OR '1'='1` (retrieved all user records)
  * `1' UNION SELECT user, password FROM users#` (extracted usernames and hashed passwords)
* **Mitigation:** Demonstrated protection at `Impossible` security using **Prepared Statements (parameterized queries)**, separating SQL logic from user input.

## 2. Cross-Site Scripting (XSS)
* **Reflected XSS:** Injected `<script>alert('Reflected XSS')</script>` via input parameters.
* **Stored XSS:** Submitted `<script>alert('Stored XSS')</script>` in the guestbook message field so it executed on every page load.
* **Mitigation:** Input validation, output encoding (`htmlspecialchars()`), and implementing a strict **Content Security Policy (CSP)**.

## 3. Cross-Site Request Forgery (CSRF)
* **Attack Simulation:** Crafted a local `csrf.html` page containing a hidden `<img>` tag targeting DVWA's password change endpoint without token validation.
* **Mitigation:** Enforced **anti-CSRF tokens (`user_token`)** at `Impossible` security to verify request origin and intent.

## 4. File Inclusion Attacks (LFI & RFI)
* **Local File Inclusion (LFI):** Manipulated the `page` query parameter (`../../../../etc/passwd`) to read local system files.
* **Remote File Inclusion (RFI):** Tested remote file loading behavior via query parameter and noted PHP configuration controls (`allow_url_include = Off`).
* **Mitigation:** Whitelist allowed file names, sanitize path traversal sequences, and disable `allow_url_include` in `php.ini`.

## 5. Burp Suite Advanced
* **Request Interception:** Captured and inspected the `POST /dvwa/login.php` authentication request via Burp Proxy / HTTP History.
* **Credential Fuzzing:** Sent the request to **Burp Intruder** (Sniper attack), marked the `password` parameter (`§`), and fuzzed with a payload wordlist (`admin`, `password`, `123456`).

## 6. Web Security Headers
* **Audit:** Scanned a target domain using `securityheaders.com` to inspect missing security headers.
* **Hardening:** Enabled Apache `headers` module (`a2enmod headers`) and configured recommended HTTP headers in `/etc/apache2/conf-available/security.conf`:
  * `X-Frame-Options: SAMEORIGIN`
  * `X-Content-Type-Options: nosniff`
  * `Content-Security-Policy: default-src 'self';`
* Verified headers via `curl -I http://localhost`.

---

## Repository Contents
* `README.md` — Vulnerability scenarios, payloads, and mitigation summary
* `screenshots/` — Proof-of-concept screenshots for SQLi, XSS, CSRF, LFI, Burp Suite, and Security Headers
* `reports/` — Task 3 Security Testing Report (PDF)
