## Title
Open Redirect - Semrush
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://out.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application contains an open redirect vulnerability in its redirect functionality. By supplying an external destination through a user-controlled URL parameter, an attacker can cause the application to redirect users to an arbitrary external website.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in your browser: https://out.pwnedbox.site/index.php?url=//bing.com

2.Observe that the application responds with an HTTP 302 redirect.

3.Verify that the response contains the following redirect header: Location: //bing.com

4.The browser resolves the protocol-relative destination and redirects to https://bing.com.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Semrush page displaying the external source link and the intercepted request in Burp Suite.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aab3727e-0615-46fe-90e5-f039beaad4e7" />

Image 2: Burp Intruder results showing HTTP 302 responses for redirect payload variations.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3fbb39cc-8ef0-45bf-b3f5-9723b5897492" />

Image 3:The crafted URL containing the external redirect destination.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5b10f7f4-cc4b-4d28-9602-a876099c94b2" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
