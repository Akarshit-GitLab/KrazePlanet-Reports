## Title
Stored XSS - Twitter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://ads.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The AdPulse Network Reports feature is vulnerable to Stored Cross-Site Scripting (XSS). The Report Name field accepts HTML/JavaScript payloads without proper sanitization or output encoding. After the report is saved, the payload is stored and rendered in the reports table. The XSS executes when users view the affected page, including authenticated users who can access network reports.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following website and log in:https://ads.pwnedbox.site/

2.Navigate to the Reports section.

3.Click New Network Report.

4.In the Report Name field, enter the following payload: akarshit"><><Img SrC=x OnErRoR=confirm(1)>

5.Select an Ad Network and provide the required report details.

6.Click Run & Save Report.

7.Observe the JavaScript confirmation dialog displaying 1.

8.Dismiss the dialog and verify that the report has been saved.

9.Reload or revisit the Reports page. The stored payload executes when the report name is rendered.

10.Inspect the page using Developer Tools and verify that the report name is rendered as raw HTML.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Payload entered in the New Network Report form before saving.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0d6bd8c-a2db-4df0-b787-fd1ace762cf0" />

Image 2:JavaScript confirmation dialog appears after saving the report.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c16e1994-2718-4509-b50e-a183fbbe10ef" />

Image 3: Saved report appears in the Network Reports table, and the XSS payload executes.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0f215759-8358-4f8f-a7fd-8a64f63835fe" />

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
