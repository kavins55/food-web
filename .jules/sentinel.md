## 2025-03-05 - Add Content Security Policy
**Vulnerability:** Missing Content Security Policy (CSP) header/meta tag.
**Learning:** This static, client-side heavy application lacked a CSP. Adding it via a `<meta>` tag prevents execution of unauthorized scripts and data exfiltration.
**Prevention:** Always implement a strict Content Security Policy for front-end web applications.
