## Title
Open Redirect login account
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://validation.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application contains an open redirect in its login flow. A user-controlled redirect destination can be supplied through the redirect URL, causing the application to redirect the browser to an external website. This behavior was demonstrated by redirecting to https://www.bing.com.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->

1.Open the following crafted URL directly in the browser: https://validation.pwnedbox.site/?redir=llink?url=/%2f%2f%2f%2f%2fbing%2ecom
2.Observe that the application displays the login page.
3.Continue the login flow and inspect the request in Burp Suite.
4.Observe that the request contains the external destination in the redirect URL.
5.The application redirects the browser to https://www.bing.com, confirming the open redirect.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: create a account and capture redirect request
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/746d7af6-1d6b-4fe9-8f3d-286287267177" />

Image 2:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b9e7a06c-2d9b-4460-96ea-e8347e4485cc" />

Image 3:
![Uploading image.png…]()

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
