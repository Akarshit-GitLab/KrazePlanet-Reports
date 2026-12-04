## Title
Open Redirect on Affirm
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://affirm.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application can be manipulated to redirect users to an external website by using a specially crafted URL. The redirect validation can be bypassed using an alternative URL format, resulting in an HTTP 302 response with an external redirect destination.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in the browser: https://affirm.pwnedbox.site///bing.com?category=product&page=1
2.Observe that the application responds with an HTTP 302 redirect.
3.Verify that the response contains a Location header pointing to ///bing.com?category=product&page=1.
4.Observe that the browser navigates to the external Bing website.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Affirm website and the intercepted request in Burp Suite.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5bb9a096-a96a-47bd-a547-0c9b6fca7eea" />

Image 2:Burp Intruder result showing the 302 response and external redirect in the Location header.
<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/bdf7391d-5b6d-4936-a7ac-c21628d97001" />

Image 3:Crafted URL entered directly into the browser.
<img width="1918" height="1016" alt="image" src="https://github.com/user-attachments/assets/e49cd3c4-ba70-4648-a62b-d17079e928cb" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
