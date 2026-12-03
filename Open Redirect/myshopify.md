## Title
Open redirect using checkout_url
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://myshopify.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The logout functionality accepts a user-controlled return destination through the return_url parameter. By supplying an external URL, an attacker can cause users to be redirected away from the trusted application to an external website.

The demonstrated redirect chain uses the store's URL redirect configuration to redirect the destination path to an external domain.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in the browser: https://myshopify.pwnedbox.site/account/logout?return_url=https://checkout.shopify.com/priyansh

2.Observe that the logout flow redirects the browser to the supplied destination.

3.The destination path /priyansh is configured in the store's URL redirects to point to https://example.com.

4.Observe that the browser is ultimately redirected to example.com, demonstrating the external redirect chain.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/41bdec8f-117b-4b68-99e3-97188e3cc607" />

Image 2:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/767e8e45-3f33-4f2b-a582-baa2e06e56b2" />

Image 3:

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
