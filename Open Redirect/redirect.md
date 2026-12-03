## Title
Basic URL Parameter Redirect
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://redirect.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A basic open redirect vulnerability was identified in the url query parameter of the affected endpoint. The application accepts a user-controlled destination and redirects the browser to the specified external URL without sufficient validation. This behavior was observed by intercepting the request in Burp Suite and modifying the destination to an external website.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL in a browser: https://redirect.pwnedbox.site/?url=https%3A%2F%2Fwww.postgresql.org%2Fabout%2Fnews%2F

2.Allow the request to load.

3.Observe that the browser redirects to https://www.postgresql.org/about/news/.

4.Intercept the request using Burp Suite Proxy.

5.Inspect the url query parameter and verify that it contains the external destination.

6.Modify the destination to another external URL and forward the request https://redirect.pwnedbox.site/?url=https://bing.com .

7.Confirm that the application redirects the browser to the supplied destination.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1abc47d7-82e2-475a-8565-1f879883d1e2" />

Image 2;
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/76b63abe-f100-4222-8ed3-6ad949366a15" />

Image 3:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/91e1e34e-1b26-4614-b42e-7553dc5ecea1" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
