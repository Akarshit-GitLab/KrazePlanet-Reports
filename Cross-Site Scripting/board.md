## Title
Reflected XSS - HTML Tag Blacklist Filter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://board.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application accepts user-controlled input through the fname and lname GET parameters and reflects the submitted values on the page.

During testing, an XSS payload was supplied through the input parameters. However, inspection of the application's source code revealed that it uses PHP's str_ireplace() function with a blacklist of HTML tags and related strings to modify user-supplied input before rendering it.

The tested payload did not achieve JavaScript execution. The source code indicates that the application's blacklist filtering interferes with the supplied payload.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in the browser: https://board.pwnedbox.site/?fname=Priyanshxop%2527%22%3C%3EScRipT%3Ea%5Cu006cert%281%29%3C%2FScRipT%3E

2.Observe how the supplied input is reflected in the First Name field.

3.Inspect the page source and observe how the submitted input is modified before being reflected.

4.Review the application's PHP source code at: https://github.com/KrazePlanet/KrazePlanetLabs/blob/main/subdomains/board/index.php

5.Observe the use of str_ireplace() with a blacklist of HTML tags and related strings.

6.Verify that the tested payload does not execute JavaScript in the browser.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
image 1:Crafted input supplied through the First Name and Last Name fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/067c0a2e-8945-4df2-930e-8e2a9fac366e" />

Image 2: Page source showing the modified reflected input
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4b6a6021-9975-4b05-9499-41219e75481c" />

Image 3:  Application source code showing the str_ireplace() blacklist filtering implementation.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4b6a6021-9975-4b05-9499-41219e75481c" />
## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
1.No exploitable reflected XSS impact was confirmed during this test.

2.The implemented blacklist filtering interferes with the tested payload, preventing the demonstrated JavaScript execution.

3.This test does not establish account takeover, session compromise, or unauthorized actions.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1.Replace blacklist-based filtering with context-aware output encoding appropriate to the location where user input is rendered.

2.Use safe output-handling methods and a strict allowlist sanitizer if HTML input is genuinely required.

3.Implement a restrictive Content Security Policy (CSP) as an additional defense-in-depth measure.
