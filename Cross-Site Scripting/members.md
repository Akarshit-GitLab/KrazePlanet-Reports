## Title
Stored XSS - Product Reviews (Flipkart Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://members.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->


A Stored Cross-Site Scripting (XSS) vulnerability was identified in the product review functionality. User-supplied review comments are stored and later rendered without proper output encoding. An attacker can submit a crafted review containing HTML event-handler JavaScript, which executes when the review is displayed to users.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Log in to https://members.pwnedbox.site/
2.Open the product page: https://members.pwnedbox.site/index.php?product_id=1
3.Navigate to the Write a Customer Review section.
4.Select a star rating.
5.Enter the following payload in the Headline / Short Title field: akarshit"><><Img SrC=x OnErRoR=confirm('Title')>
6.Enter the following payload in the Detailed Review Comments field:akarshit"><><Img SrC=x OnErRoR=confirm('Des')>
7.Click Submit Product Review.
8.Observe the JavaScript confirmation dialog.
9.Inspect the page source and verify that the submitted review content is stored and rendered in the customer reviews section.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Imgae 1: XSS payloads entered in the review title and detailed comments fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f79f7531-9118-4bcb-b82d-4946d21c5651" />

image 2: JavaScript confirmation dialog displaying Des after the review is submitted.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a89bf948-b961-422c-a096-fe6508e50ee9" />

image 3:  Page source showing the stored review payload in the customer review title and body.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7ae482bb-0ab7-4488-b0c3-d50f235d730e" />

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
