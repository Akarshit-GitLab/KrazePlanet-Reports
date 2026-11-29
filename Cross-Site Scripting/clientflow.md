## Title
Blind XSS - ClientFlow Account Management
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://clientflow.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
ClientFlow accepts user-controlled input in the account registration Full name field and the feedback form's Name and Your feedback fields. The submitted input is stored and later displayed in account and administrative pages without proper output encoding.

A script payload submitted through these fields can execute when the stored content is viewed in the administrative feedback interface. This results in Blind Stored Cross-Site Scripting (Blind XSS), confirmed through the XSS.Report callback.
Steps to Reproduce
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the account registration page: https://clientflow.pwnedbox.site/register.php
2.Enter the following payload in the Full name field: "><script src=https://xss.report/c/akarshit></script>
3.Enter a valid email address and password, then click Create Account.
4.Observe that the account is created successfully and the submitted name is displayed on the account page.
5.Navigate to the Feedback page: https://clientflow.pwnedbox.site/feedback.php
6.Enter the same payload in the Name field and Your feedback field.
7.Submit the feedback.
8.Sign in to the administrative dashboard using the demo credentials displayed on the admin login page.
9.Open the submitted feedback entry from the admin feedback section.
10.Check the XSS.Report dashboard and observe callbacks associated with the ClientFlow administrative feedback page, confirming that the stored payload was triggered.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Payload entered in the Full name field during account registration.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/53429e78-abc7-499d-995d-175aecfde18f" />

Image 2: Account created successfully; the submitted name is displayed on the account page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/08887c3e-42a7-4c17-a5bc-81c9fc896b27" />

Image 3: Payload entered in the feedback form's Name and Your feedback fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3d0373d2-dd28-4662-896a-502cda7b6c74" />

Image 4: Admin login page showing the demo credentials.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/88af86fa-bc80-4499-92ee-3c683e54e8ce" />

Image 5: Administrative feedback detail page displaying the submitted sender and message content.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/78fde733-6984-4f6c-ae3a-ea2ba63498b8" />

Image 6: XSS.Report dashboard showing callbacks associated with the ClientFlow administrative feedback page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/af51f7cf-90b4-4c84-803e-1415362eff8e" />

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
