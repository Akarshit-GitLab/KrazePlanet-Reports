## Title
Reflected XSS - URL Encoding Context
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://dashboard.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application accepts user-controlled input through the fname and lname GET parameters and reflects the submitted values in the page.

During testing, an XSS payload was supplied through these parameters. Source-code inspection revealed that the application uses PHP's htmlspecialchars() with ENT_QUOTES for the fname parameter, while the lname parameter is processed using urldecode().

The tested payload did not demonstrate successful JavaScript execution. The source code confirms output encoding for the first parameter, but URL decoding alone does not establish that the second parameter is protected against XSS.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in the browser: https://dashboard.pwnedbox.site/?fname=akarshit%2527%22%3C%3EScRipT%3Ea%5Cu006cert%281%29%3C%2FScRipT%3E
2.Observe how the supplied input is reflected in the First Name and Last Name fields.
3.Open the page source using view-source: and inspect how the submitted values are represented in the HTML.
4.Review the application's PHP source code: https://github.com/KrazePlanet/KrazePlanetLabs/blob/main/subdomains/dashboard/index.php
5.Observe the following input-processing functions:
htmlspecialchars($_GET["fname"], ENT_QUOTES)
urldecode($_GET["lname"])
    
6.Verify that the tested payload does not demonstrate successful JavaScript execution.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:  Crafted input reflected in the First Name and Last Name fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bcc0417c-1b6e-4fb7-8475-dda8f535ff63" />

Image 2: Page source showing the reflected parameter values.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/27862b96-b926-4bba-9f30-a43fadb2a1b1" />

Image 3: Application source code showing htmlspecialchars() for fname and urldecode() for lname.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/549493f5-3f2f-42c5-8c4d-80ee6c8c0674" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
1.no exploitable reflected XSS impact was confirmed during the test.

2.The fname parameter uses HTML special-character encoding before reflection.

3.The lname parameter uses URL decoding, which alone does not provide XSS protection; further validation is required.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1.apply context-aware output encoding to both parameters before rendering user-controlled values.

2.Do not treat URL decoding or input filtering as a replacement for HTML output encoding.

3.Implement a restrictive Content Security Policy (CSP) as an additional defense-in-depth measure.
