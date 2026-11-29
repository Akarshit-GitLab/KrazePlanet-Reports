## Title
Reflected XSS - Path Based
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://path-fetch.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A reflected Cross-Site Scripting (XSS) vulnerability was identified in the URL path of the KrazePlanetLabs lab page. User-controlled path content is reflected into the HTML form's action attribute without proper output encoding. By crafting a URL containing an XSS payload, JavaScript executes in the browser when the page is loaded. The issue is demonstrated by a JavaScript alert and confirmed through the page source.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->

1.Open the following crafted URL in a browser: https://path-fetch.pwnedbox.site/labs%20Priyanshxop'%22%3C%3E%3CScRipT%3Ealert(1)%3C/ScRipT%3E

2.Allow the page to load.

3.Observe the JavaScript alert displaying 1.

4.Dismiss the alert.

5.View the page source.

6.Locate the form's action attribute and observe that the supplied path content is reflected without proper encoding.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Crafted URL containing the path-based XSS payload.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bfe89ac1-680b-4792-b72e-1a6a270df1e5" />

Image 2:JavaScript alert displaying 1, confirming script execution.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/07830610-cd71-4eb1-8450-82e8fc95e9d4" />

Image 3: Page source showing the payload reflected in the form's action attribute.
![Uploading image.png…]()

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
1.It allows attackers to hijack user session

2.It potentially leads to full account takeover

3.It allows to perform unauthorized actions within the vulnerable application

## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1.Filter out HTML tags like: <script>, <img>, <svg> from the Report Name field before saving anything to the database

2.Filter out JavaScript methods like: alert(), confirm(), prompt() so even if a tag slips through the method won't execute

3.If you're using PHP then use htmlspecialchars() function before rendering any user input back to the page

4.Use Cloudflare as they have so many WAF rules that almost all XSS payloads will be blocked automatically before even reaching the server
