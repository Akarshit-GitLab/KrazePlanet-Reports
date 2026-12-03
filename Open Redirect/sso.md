## Title
Open Redirect - Tumblr
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://sso.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application contains an open redirect vulnerability in its logout functionality. The redirect destination can be manipulated to point to an external website, allowing an attacker to redirect users from the trusted application domain to an attacker-controlled or phishing destination.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
Open the following crafted URL directly in your browser: https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing.com%5C@www.tumblr.com/dashboard
Observe that the application responds with an HTTP 302 redirect.
In Burp Suite, verify the response contains a Location header pointing to: https://bing.com\@www.tumblr.com/dashboard
Observe that the browser navigates to Bing, demonstrating that the external redirect destination can be controlled.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Tumblr dashboard and the intercepted logout request in Burp Suite.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c6a88255-6243-4744-86ba-0f961fcd6149" />

image 2:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/13b28aa9-1c85-4ef0-a4f9-6f8d5b510159" />

Image 3:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/80248af8-d315-4f0e-bef0-c4c02158d0ff" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
