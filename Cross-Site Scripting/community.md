## Title
Stored XSS - Forum Discussions (Reddit Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://community.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
Stored Cross-Site Scripting (XSS) was identified in the Community Hub application. User-controlled input submitted through registration/profile fields and discussion comments is stored and later rendered in the application without proper output encoding. The supplied HTML payload executes JavaScript when another page displays the stored content. This may affect users who view the vulnerable profile or discussion content.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://community.pwnedbox.site/ and navigate to the Register page.

2.Enter a valid email address and complete the required registration fields.

3.Enter the following payload into a user-controlled profile field, such as First Name, About Me, or Signature:akarshit'"><><img src=x onerror=confirm(1)>

4.Submit the registration form and verify that the account is successfully created.

5.Navigate to the profile page and observe the JavaScript confirmation dialog triggered by the stored input.

6.Log in to the account and navigate to a discussion post.

7.In the comment field, enter the following payload:akarshit'"><><img src=x onerror=confirm('Policies')>

8.Submit the comment.

9.Reload or revisit the discussion page and observe the confirmation dialog when the stored comment is rendered.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Registration form containing HTML injection payloads in multiple user-controlled fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cc27e54c-21a2-4e0b-a532-a88817aa9aae" />

Image 2:  JavaScript confirmation dialog triggered while viewing the stored user profile.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c79f0eda-526d-4de3-83cf-c5b41a2eb3e1" />

Image 3:  Raw HTML Reflection in Profile Source
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a9b9f8a2-486a-4841-bceb-f33102b27266" />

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
