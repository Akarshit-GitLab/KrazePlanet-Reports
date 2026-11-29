## Title
Stored XSS - Bug Bounty Platform (HackerOne Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://hackerone.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The vulnerability exists in the vulnerability report submission feature. User-supplied input in the Title, Description, and Impact fields is stored and later rendered without proper HTML encoding. Submitting HTML with an event handler causes JavaScript to execute when the stored report is viewed, resulting in Stored Cross-Site Scripting (XSS).

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following URL: https://hackerone.pwnedbox.site/index.php?view=submit
2.Fill in the Title field with the following payload:akarshit"><><ImG SrC=x OnErRoR=confirm(1)>
3.Fill in the Description field with:akarshit"><><ImG SrC=x OnErRoR=confirm(2)>
5.Fill in the Impact field with:akarshit"><><ImG SrC=x OnErRoR=confirm(3)>
6.Select the target program and severity, then click Submit Report.
7.After the report is submitted, observe the JavaScript confirmation dialog.
8.Dismiss the dialog and open the submitted report from the dashboard.
9.Observe that the stored payload is rendered in the report details and JavaScript executes.
10.Inspect the page source and verify that the injected HTML is reflected in the report title, description, and impact sections without proper encoding.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:The report submission form containing the injected payloads in the Title, Description, and Impact fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/14db1ad9-3137-48ef-b8c0-7efdbc82a317" />

Image 2: JavaScript confirmation dialog triggered by the stored payload when the submitted report is viewed.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/21ba4450-60d5-45d8-a9c5-7bdf2d24dd0b" />

Image 3: Page source showing the injected HTML reflected in the report title, description, and impact content.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/af45d69e-cb86-400c-8c00-a43b017fbfa7" />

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
