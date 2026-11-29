## Title
Stored XSS - Support Center (DigitalOcean Clone)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://digitalocean.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Support Center ticket creation form is vulnerable to Stored Cross-Site Scripting (XSS). User-supplied content in the ticket Subject and Description fields is stored and later displayed in the Support Tickets listing without proper output encoding. The supplied HTML payload is interpreted by the browser, allowing JavaScript execution when the stored ticket content is rendered. The issue was demonstrated by submitting a ticket and triggering a JavaScript confirmation dialog from the stored description.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the affected website:https://digitalocean.pwnedbox.site/
2.Navigate to Support Center and click Create Ticket.
3.In the Subject field, enter:akarshit"'><><Img SrC=x OnErRoR=confirm(1)>
4.In the Description field, enter:akarshit"'><><Img SrC=x OnErRoR=confirm(2)>
5.Select the required priority and submit the support ticket.
6.After the ticket is created, observe the JavaScript confirmation dialog displaying 2.
7.Dismiss the dialog and observe the stored ticket in the Support Tickets listing.
8.Inspect the page source and verify that the submitted subject and description are reflected in the stored ticket content.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:  Malicious HTML payloads entered into the Subject and Description fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3afdc6cd-b4d2-4370-8928-dd87e08d7921" />

Image 2: JavaScript confirmation dialog displaying 2 after ticket submission; the stored ticket is visible in the listing.
<img width="1917" height="952" alt="image" src="https://github.com/user-attachments/assets/8b460b1d-372f-4e14-98bb-a46f11caff88" />

Image 3:Page source showing the submitted ticket subject and description reflected in the ticket listing.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d957cf53-c41a-4e15-b8e0-05fd04397740" />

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
