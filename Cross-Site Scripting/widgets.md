## Title
Reflected XSS - Reddit
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://widgets.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application is vulnerable to Reflected Cross-Site Scripting (XSS) through the post_id GET parameter. User-controlled input is directly inserted into the id attribute of the See More Comments button without proper HTML attribute encoding.

A crafted value can break out of the existing attribute and inject executable HTML/JavaScript. During testing, the injected JavaScript successfully displayed a browser alert, confirming the vulnerability.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->


1.Open the following crafted URL in a browser:

https://widgets.pwnedbox.site/?post_id=%22Priyanshxop%27%22%3C%3E%3Cscript%3Ealert(1)%3C/script%3E

2.Allow the page to load with the crafted post_id parameter.

3.Observe the JavaScript alert displaying 1.

4.Click OK to dismiss the alert.

5.Open the page source and locate the See More Comments button.

6.Verify that the injected payload is reflected inside the button's id attribute.

7.Confirm that the reflected input resulted in JavaScript execution.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: using x8 to find transformed parameter
<img width="699" height="192" alt="image" src="https://github.com/user-attachments/assets/e3b8aaa0-60a8-4770-bff9-cb0adb0f3c01" />

Image 2: inject crafted payload into transformed url 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bdab6c6f-e83d-4290-9942-9ab6213f06e7" />

Image 3: execution of Payload 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fd0174fd-f2f1-4767-9e29-cf8fe6d26724" />

Image 4: Page source confims the payload execution
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0b8c5fb9-177d-47fb-bc4d-0db76d60bf51" />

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
