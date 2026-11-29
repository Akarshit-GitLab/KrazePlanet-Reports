## Title
Self XSS - POST XSS in Input Tag Value
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://survey.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Survey page contains a Reflected Cross-Site Scripting (XSS) vulnerability in the Name input field.

The application reflects user-controlled input directly into the HTML value attribute without proper HTML attribute encoding. A specially crafted payload can break out of the input attribute context and introduce a script element, resulting in JavaScript execution in the browser.

The vulnerability is demonstrated by a JavaScript alert displaying 1.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://survey.pwnedbox.site/ in a browser.
2.Locate the Name input field.
3.Enter the following crafted XSS payload: akarshit'"><ScRipT>\u0061lert(1);</ScRipT>
4.Click the Enter button to submit the form.
5.Observe the JavaScript alert displaying 1.
6.Dismiss the alert.7.
7.Inspect the page source.
8.Locate the HTML input element and examine its value attribute.
9.Verify that the submitted payload is reflected inside the value attribute without proper HTML attribute encoding.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
image 1:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3a0c1ab5-5019-43fc-8941-5a443cf2e086" />

Image 2: 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4d2b1e66-f58b-4baa-ba04-81640bd7eef7" />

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
