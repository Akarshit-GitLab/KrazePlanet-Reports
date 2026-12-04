## Title
Open Redirect on HackerOne
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://stranger.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application accepts a crafted URL containing backslashes and redirects the browser to an external website. During testing, specially crafted URL paths were processed as external redirect destinations, allowing navigation away from the trusted application domain.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://stranger.pwnedbox.site/ in a browser.

2.Observe the application's homepage.

3.Send the following request using Burp Suite Repeater or open the URL directly in a browser: https://stranger.pwnedbox.site/\\//bing.com/

4.Observe that the application responds with HTTP 302 Found.

5.Inspect the response's Location header, which points to an external destination.

6.Open the crafted URL in a browser and observe that it navigates to Bing.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:HackerOne-style homepage of stranger.pwnedbox.site, showing the target application.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/33f6d408-936c-45f6-9e8c-d9af9a253cdc" />

Image 2:Burp Suite Intruder results showing HTTP 302 responses for crafted redirect payloads.
<img width="1918" height="1006" alt="image" src="https://github.com/user-attachments/assets/dca5f578-b05b-4c33-a23b-3d35097ed592" />

Image 3:Crafted URL containing backslashes and an external destination.
<img width="1918" height="1020" alt="image" src="https://github.com/user-attachments/assets/d3f5d4ca-27af-43cc-b13c-9e4b5618e9aa" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
