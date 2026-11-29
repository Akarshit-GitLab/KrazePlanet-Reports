## Title
Blind XSS - IssuePilot Bug Tracker
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://issuepilot.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The IssuePilot bug reporting functionality accepts user-controlled input in fields such as Bug Title, Description, and Steps to Reproduce. A JavaScript payload containing an external script reference was submitted through the report form.

The submitted report was successfully stored and later accessed through the administrative report-viewing interface. The payload triggered a blind XSS callback when the report was viewed, demonstrating that attacker-controlled content could execute JavaScript in the browser context of the user viewing the report.

The vulnerability is classified as Blind Stored XSS because the execution and callback occur in a separate administrative context rather than being directly visible to the report submitter.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following URL in a browser:https://issuepilot.pwnedbox.site/submit.php
2.Enter the following payload into the Bug Title field:"><script src=https://xss.report/c/akarshit></script>
3.Enter the same payload into the Description and Steps to Reproduce fields.
4.Complete the required fields and submit the bug report.
5.Observe the successful report submission message.
6.Log in to the application's administrative interface using an authorized test account.
7.Open the submitted bug report from the admin panel.
8.Verify that the submitted content is rendered in the report details and that the external XSS callback is received.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Payload entered into Bug Title, Description, and Steps to Reproduce,Expected Behavior, Actual Behavior, Browser/Device, and Your Name fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/62bc0b8d-369b-4671-a775-bd01b30db0bb" />

Image 2: Submit the bug 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0e3c492-df64-4978-b5ff-d7f9ad59ef06" />

Image 3: Administrative login page showing the test account login.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6f5b662a-dcb5-4e8b-86ea-d2acb32ba2da" />

Image 4:Submitted report opened in the admin panel, showing the stored report content.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a7052510-a6ea-4205-9bfb-5a12c4c7f1c9" />

Image 5:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/26bcaaac-bc4c-491b-a081-64d2ee48d4b7" />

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
