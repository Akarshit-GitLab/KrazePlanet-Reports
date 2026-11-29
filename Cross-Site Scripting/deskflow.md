## Title
Blind XSS - DeskFlow Help Center
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://deskflow.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
A Blind Stored Cross-Site Scripting (XSS) vulnerability was identified in the DeskFlow Help Center support ticket functionality. The application accepts JavaScript payloads in the Your name, Subject, and Description fields without properly sanitizing the submitted input. The payload is stored in the support ticket and executes when a staff member views the ticket in the administrative workspace. The execution was verified through an external XSS callback, demonstrating that the injected script runs in the staff user's browser context.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the support request page: https://deskflow.pwnedbox.site/request.php
2.Enter a valid email address in the Email address field.
3.In the Your name, Subject, and Description fields, enter the following payload:"><script src=https://xss.report/c/akarshit></script>
4.Click Send request to submit the support ticket.
5.Open the ticket tracking page and locate the submitted request.
6.Sign in to the staff workspace and open the submitted ticket.
7.Observe that the stored payload is rendered in the ticket details.
8.Verify the Blind XSS callback at https://xss.report/ under the activity/dashboard section.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Support request form with the payload entered in the Your name, Subject, and Description fields. 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d2859887-914c-4c12-b50c-c32f86716c9b" />

Image 2: Submitted support ticket displayed on the ticket tracking page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e5390689-ea8a-488b-8353-3b121271baf3" />

Image 3: DeskFlow staff workspace login page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b8816bdd-f781-4fd0-82fb-8f26e2d052c6" />

Image 4:  Staff ticket view displaying the injected payload in the ticket content.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/80d180a6-edad-4cf1-be31-820f575a28b7" />

Image 5:XSS Report activity showing callbacks from the DeskFlow administrative pages.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/163e1084-cbed-4382-856c-ef6d33460526" />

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
