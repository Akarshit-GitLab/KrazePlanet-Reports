## Title
Reflected XSS - Equifax
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://tracking.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->


The application is vulnerable to Reflected Cross-Site Scripting (XSS) through the search GET parameter. The supplied search value is reflected into the page and also passed into the JavaScript analytics tracking function without proper JavaScript string escaping.

During testing, a crafted payload successfully broke out of the JavaScript string context and triggered a browser confirmation dialog. This demonstrates that user-controlled search input can execute JavaScript when a specially crafted URL is opened.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->


1.Open the following URL in a browser:

https://tracking.pwnedbox.site/?search='"<!-->)</Title/</h1/</h2/</h3/</h4/</div/</p/</a/</font/</label/</button/</img/</ul/</ol/</li/</option/</span/</Style/</Script/</textArea/</iFrame/</noScript><Img Src=OnXSS OnError=(confirm)(1)> 

2.Open the modified URL in the browser.

3.Observe the JavaScript confirmation dialog displaying 1.

4.Inspect the page source and locate the analytics tracking function.

5.Verify that the supplied search value is reflected inside the JavaScript searchTerm value without proper escaping.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: page reflected the sreach thorugh url 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/675b49d5-8bf6-49fe-9438-37133cc4dccd" />

Image 2:Crafted payload triggering the JavaScript confirmation dialog.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2f94a5c2-8e71-423f-9412-900102c1e6e1" />

Image 3: page source confims the execution of payload
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/83d00297-d07c-4f1b-98ac-2dd37f559835" />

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
  
