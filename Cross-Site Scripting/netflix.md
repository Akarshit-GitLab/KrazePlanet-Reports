## Title
Stored XSS - Video Streaming Service (Netflix Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://netflix.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->


The Netflix clone contains Stored Cross-Site Scripting (XSS) vulnerabilities in user-controlled content. The username entered during registration is stored and later rendered without proper HTML encoding in the navigation bar. The movie reaction comment is also stored and rendered unsafely in the viewer reactions section.

The submitted HTML payloads execute JavaScript when the stored content is rendered, affecting users who view the page or movie details containing the injected content.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://netflix.pwnedbox.site/index.php.
2.Open the Sign Up form.
3.Enter the following payload in the Username field:akarshit"><><Img SrC=x OnErRoR=confirm(12)>
4.Complete the registration form and submit it.
5.Observe the JavaScript alert displaying 12.
6.Dismiss the alert.
7.Inspect the page source and locate the username rendered in the navigation bar.
8.Verify that the username is inserted into the HTML without proper encoding.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Registration form containing the injected payloads in the Full Name and Username fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a3879113-70dc-4ac9-9178-aa314bd417a7" />

Image 2: javaScript alert displaying 12 after registration, demonstrating execution of the stored username payload.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/75d52e15-3ee0-4fa7-bd26-48cbb72c0a74" />

Image 3:Page source showing the username rendered without proper HTML encoding in the navigation bar.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ba9e0b84-61bc-4503-93bb-0c22f323cf50" />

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
