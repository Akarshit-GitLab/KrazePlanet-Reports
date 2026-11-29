## Title
Stored XSS - Acronis
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://forum.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Profile Signature field of the Acronis Forum. User-supplied signature content is stored in the database and rendered as HTML on forum posts without proper sanitization. An attacker can inject malicious HTML containing JavaScript event handlers into the signature field. When other users view a post containing the attacker's signature, the injected JavaScript executes in their browser within the context of the forum.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://forum.pwnedbox.site/ and log in to your account.
2.Navigate to My Profile and select Edit Profile.
3.Locate the Signature field under the Profile Signature section.
4.Enter the following payload:akarshit"><><Img SrC=x OnErRoR=confirm(3)>
5.Click Save Profile to store the signature.
6.Open a forum post where your signature is displayed.
7.Observe that the JavaScript confirmation dialog executes.
8.Inspect the page source or DOM and verify that the stored signature is rendered as HTML.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
image 1: Payloads entered into Display Name, About Me, and Profile Signature fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bb251746-6891-4069-abcb-fdfe210bd10f" />

Image 2: Profile saved successfully and the confirmation dialog executes.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/daad9993-ab0f-48dd-b4ba-1ec73e5976f6" />

Image 3: DOM inspection showing the Profile Signature field and the stored signature rendered on the page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/077ad84e-cc92-4a26-a6ff-aa8ae2426c94" />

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
