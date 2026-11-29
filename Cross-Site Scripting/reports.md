## Title
Self XSS - in Document Title
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://reports.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Reports page contains a Reflected Cross-Site Scripting (XSS) vulnerability in the HTML document title.

The application reflects user-controlled input directly into the HTML <title> element without proper output encoding. A specially crafted HTML payload can break out of the title context and introduce an event handler that executes JavaScript in the browser.

Successful execution is demonstrated by a JavaScript confirmation dialog displaying 1.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->

1.Open https://reports.pwnedbox.site/ in a browser.
2.Locate the Name input field.
3.Enter the following crafted XSS payload: '"<!--->)</Title></h1></h2></h3></h4></div></p></a></font></label></button></img></ul></ol></li></option></span></Style></Script></textArea></iFrame></noScript><Img Src=OnXSS OnError=(confirm)(1)>
4.Click the Enter button to submit the form.
5.Observe the JavaScript confirmation dialog displaying 1.
6.Dismiss the confirmation dialog.
7.Inspect the page source.
8.Locate the HTML <title> element.
9.Verify that the supplied payload is reflected inside the document title without proper context-aware output encoding.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8c1740e8-0c56-4e26-87c2-e8b59720cc2b" />

Image 2:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a52c2cdc-6b5c-41f4-a43f-35b5fc421318" />

Image 3:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/844fff4d-3cc2-4bca-a119-582f7ad7ff75" />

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
