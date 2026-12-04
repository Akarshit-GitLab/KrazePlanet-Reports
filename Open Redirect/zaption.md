## Title
Open redirect filter bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://zaption.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->


The logout functionality accepts a user-controlled redirect destination through the returnTo parameter. By using a crafted URL with encoded characters and backslashes, the redirect validation can be bypassed, causing the application to redirect users to an external website.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in the browser: https://zaption.pwnedbox.site/logout?returnTo=/%2f%5c%5c%2fbing%2ecom%2f

2.Observe that the application processes the crafted redirect destination.

3.The server responds with an HTTP 302 Found status and a Location header pointing to ///bing.com/.

4.The browser follows the redirect and navigates to Bing.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Shows the authenticated Zaption account and the logout functionality.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/85ebf2fa-e15e-4e81-87b2-659972bf9b53" />

Image 2: Burp Suite Intruder shows the crafted redirect payload and the HTTP 302 Found response with the external Location header.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8a96327e-ff23-4a7d-833b-9819be686964" />

Image 3:Shows the crafted URL containing encoded characters in the redirect destination.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aa94c406-3927-4d5b-be1f-68e1d3dc17dd" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
