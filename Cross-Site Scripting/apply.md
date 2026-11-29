## Title
Self XSS - POST-Based Reflected XSS
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://apply.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application is vulnerable to POST-Based Reflected Cross-Site Scripting (XSS) through the Name input field. User-supplied input is reflected directly into the HTML response without proper output encoding.

During testing, a crafted JavaScript payload was submitted through the form. The browser successfully executed the injected JavaScript and displayed an alert containing 1. The page source also confirmed that the submitted value was reflected in the response.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->


1.Open https://apply.pwnedbox.site/ in a browser.

2.Locate the Name input field.

3.Enter the following payload:

akarshit%27"<><ScRipT>a\u006cert(1)</ScRipT>

4.Click the Enter button to submit the form.

5.Observe the JavaScript alert displaying 1.

6.Click OK to dismiss the alert.

7.Open the page source and locate the reflected greeting.

8.Verify that the submitted payload appears inside the HTML response without proper output encoding

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0d5f6a2d-ac3f-4735-a98a-0899992e1df8" />

Image 2:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9ad1d077-541d-4db0-b808-777cf69a179b" />

Image 3:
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
