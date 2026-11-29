## Title
Blind XSS - TrustDesk Safety & Trust Center
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://trustdesk.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
TrustDesk's report submission form appears to accept HTML/JavaScript payloads in user-controlled fields without adequate sanitization. The submitted report is stored and later displayed in the staff/admin case review interface. A remote script payload was submitted through the report form and subsequently triggered a callback to an external XSS reporting service when the stored report was accessed. This demonstrates a Blind Stored Cross-Site Scripting (Blind XSS) vulnerability affecting the administrative review workflow.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the TrustDesk reporting page: https://trustdesk.pwnedbox.site/report.php
2.Fill out the required report fields and insert the following payload into a user-controlled field, such as Report title: "><script src=https://xss.report/c/akarshit></script>
3.Submit the report.
4.Observe the confirmation page showing that the report was received and a case number was generated.
5.Access the TrustDesk staff/admin review interface and open the submitted case.
6.Observe that the stored report content is rendered in the case details.
7.Check the XSS reporting dashboard and verify that the callback was received from the affected administrative page.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Report form with the payload entered into report fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a284a3d4-2a97-482b-9538-8be326b78167" />

Image 2:Report submission confirmation and generated case number.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/19d6e863-3601-49d2-9f93-742c300932c5" />

Image 3: trustDesk staff login page showing the administrative review interface.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cdc1709f-9885-46d5-95aa-23da6a246cdb" />

Image 4:Admin case view displaying the submitted report content.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2ac7bb63-6ea7-484a-b1ee-0d1d113ae94b" />

Image 5:  XSS reporting dashboard showing callbacks associated with the TrustDesk administrative pages.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d2d20ee8-3d7c-41b1-94d7-350c4b61ee1e" />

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
