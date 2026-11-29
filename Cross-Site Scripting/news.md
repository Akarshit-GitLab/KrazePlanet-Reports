## Title
Reflected XSS - HTML Tag Filter Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://news.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application accepts user-controlled input through the title GET parameter and reflects it inside the HTML document's title element. During testing, a specially crafted HTML payload bypassed the filtering mechanism and successfully executed JavaScript in the browser.

The vulnerability occurs because user input is not safely encoded before being inserted into the HTML response. This allows an attacker to manipulate the document structure and execute arbitrary JavaScript in a visitor's browser.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->

1.Open the following crafted URL in a browser:

https://news.pwnedbox.site/?title=%27%22%3C!--%3E)%3C/Title/%3C/h1/%3C/h2/%3C/h3/%3C/h4/%3C/div/%3C/p/%3C/a/%3C/font/%3C/label/%3C/button/%3C/img/%3C/ul/%3C/ol/%3C/li/%3C/option/%3C/span/%3C/Style/%3C/Script/%3C/textArea/%3C/iFrame/%3C/noScript%3E%3CImg%20Src=OnXSS%20OnError=(confirm)(1)%3E)

2.Allow the page to load with the crafted payload supplied through the title parameter.

3.Observe the JavaScript confirmation dialog displaying 1.

4.Dismiss the confirmation dialog.

5.Inspect the rendered page and its source code.

6.Locate the HTML <title> element.

7.Verify that the supplied input is reflected inside the title context without proper output encoding.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:x8scan output showing the discovered GET parameters.
<img width="750" height="202" alt="image" src="https://github.com/user-attachments/assets/394ac2aa-b68b-4119-b562-5e7d15a7c607" />

Image 2:Crafted payload submitted through the title parameter.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/481ece3e-5e79-4b3f-914c-791afed1536b" />

Image 3:JavaScript confirmation dialog displaying 1.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/11650639-cb60-4c94-b523-7de9c3913303" />

Image 4:Page source showing the reflected payload inside the HTML title element.
<img width="1918" height="971" alt="image" src="https://github.com/user-attachments/assets/00b397df-8ab3-4c81-bee3-2b400b178a9e" />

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
