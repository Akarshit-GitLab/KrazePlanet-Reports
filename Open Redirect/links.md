## Title
Open Redirect - Omise
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://links.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application is vulnerable to an open redirect through URL path manipulation. By modifying the path with multiple forward slashes and an external hostname, an attacker can cause the application to issue an HTTP 302 redirect to an external website.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in your browser: https://links.pwnedbox.site////bing.com/index.php?category=developers&page=1

2.Observe that the application responds with an HTTP 302 redirect.

3.Verify that the browser is redirected to https://www.bing.com/index.php?category=developers&page=1.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:The original Omise Developer Blog page and the intercepted request in Burp Suite.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/32c17c38-fbfa-4f68-9f9b-b460ddda81b7" />

Image 2: 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0d96bab5-b983-4c5b-8f5e-97815a72fb5f" />

Image 3:
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/08eba59e-20cc-47a8-8145-7c27a81c9555" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
