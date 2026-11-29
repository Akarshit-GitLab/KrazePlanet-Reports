## Title
Stored XSS - Shopify
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://cms.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Quill CMS allows users to create and publish articles. The article editor accepts HTML content and indicates that content is saved as-is and rendered using innerHTML on the articles page. A JavaScript payload supplied through article content is stored and executes when the articles page loads. This results in Stored Cross-Site Scripting (XSS), which may affect users who view the published article.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Log in to the CMS at https://cms.pwnedbox.site/.
2.Navigate to the Write section and create a new article.
3.Enter the following payload in the article title or HTML content field: '">akarshit<script>alert(1)</script>
4.Publish the article.
5.Navigate to the My Articles page.
6.Observe that the JavaScript confirmation dialog appears with the value 1.
7.Dismiss the dialog and inspect the published article using browser developer tools.
8.Verify that the supplied payload is stored and rendered as part of the article.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: The XSS payload is entered into the article title, description, and tags fields.
'"<><img src=smdkc onerror=confirm(1)>

Image 2:  After publishing the article, a JavaScript confirmation dialog displaying 1 appears.
'"<><img src=smdkc onerror=confirm(1)>
image 3:Developer tools show the published article and the stored payload in the article's DOM.
Developer tools show the published article and the stored payload in the article's DOM.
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
