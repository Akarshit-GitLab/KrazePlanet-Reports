## Title
Blind XSS - HireFlow Careers
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hireflow.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
HireFlow's job application form appears vulnerable to Blind Stored Cross-Site Scripting (XSS). The application accepts HTML/JavaScript payloads in multiple applicant-controlled fields, including First Name, Last Name, Phone, Current Location, Experience, Notice Period, and Cover Letter. The submitted application is stored and later viewed in the HireFlow admin dashboard. The external XSS report callback received a request from the admin dashboard page, indicating that the injected payload executed in an administrative context.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following application URL in a browser: https://hireflow.pwnedbox.site/apply.php?job=1
2.Enter the following payload into the applicant fields: "><script src=https://xss.report/c/akarshit></script>
3.Submit the application.
4.Observe the application confirmation page showing that the application was received.
5.Open the HireFlow admin dashboard and review the submitted application.
6.Check the XSS report callback dashboard for the incoming request.
7.Observe a callback associated with: https://hireflow.pwnedbox.site/admin/index.php
8.Review the captured browser information, including the reported cookie, session storage, local storage, and DOM indicators.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1 :  Application form with the payload entered into multiple applicant-controlled fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fe1e901c-46c1-46a5-a24c-0da45b22b06c" />

Image 2: Application received confirmation page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e5355a1d-4962-41dd-9675-ee16b8bd1589" />

Image 3: 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5b808ebd-d096-4941-8ffa-b86de6bb16bf" />

Image 4: 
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
