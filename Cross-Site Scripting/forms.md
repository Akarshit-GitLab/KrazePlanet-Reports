## Title
Self XSS - via POST Parameter
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://forms.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The KrazePlanet Labs search functionality accepts user-controlled input through the search POST parameter.

The application reflects the submitted search value inside the HTML response, specifically in the search results heading and the empty-state message, without proper output encoding.

By submitting a specially crafted HTML and JavaScript payload, JavaScript execution can be triggered in the browser. This is demonstrated by an alert displaying 1.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://forms.pwnedbox.site/ in a browser.
2.Locate the search input field on the page.
3.Enter the following crafted payload into the search field: akarshit'"><ScRipT>\u006Cert(1);</ScRipT>
4.Observe the JavaScript alert displaying 1.
5.Dismiss the alert.
6.Inspect the page source.
7.Locate the search results heading and empty-state message.
8.Verify that the submitted payload is reflected in both locations without proper HTML output encoding.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Crafted XSS payload entered into the search field.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/65850ae9-295d-4675-940e-7e97687c4aca" />

Image 2:JavaScript alert displaying 1 after submitting the search form.
![Uploading image.png…]()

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
