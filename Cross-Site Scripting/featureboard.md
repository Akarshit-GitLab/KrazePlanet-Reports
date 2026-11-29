## Title
Blind XSS - FeatureBoard Feature Requests
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://featureboard.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The FeatureBoard feature request form accepts user-controlled input in the Feature title, description, and name fields. The submitted content is stored and later displayed in the feature request page and the admin feedback inbox.

A script-based payload referencing an external XSS callback endpoint was submitted through these fields. The stored content is visible in the request page and admin dashboard, creating a potential blind XSS issue if the content is rendered as executable HTML or JavaScript in an administrator's browser.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following URL in a browser: https://featureboard.pwnedbox.site/index.php
2.Enter the following payload in the Feature title field: "><script src=https://xss.report/c/akarshit></script>
3.Enter the same payload in the “What would you like to see?” description field.
4.Enter the same payload in the “Your name” field.
5.Select a category, provide an email address, and click Publish request.
6.Open the newly created feature request and observe that the submitted content is stored and displayed.
7.Open the admin area and review the Feedback inbox. The submitted request and submitter information appear in the dashboard.
8.Check the configured XSS callback endpoint for any callback generated when the stored content is viewed.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Payload entered in Feature title, description, and name fields before submission.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8d9f1169-f9db-4a17-ac0b-3e8ec8640d74" />

Image 2: Submitted feature request page showing the discussion contact, email and name.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/26472717-8d80-44e4-b389-fbbfb9d5c8ba" />

Image 3: FeatureBoard admin login page.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9eec36ff-fb57-4951-83fe-86ac6d535bd1" />

Image 4:Admin Feedback inbox displaying the submitted feature request and submitter information.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/88eb4d75-e933-47b7-91fe-7c62705a71fb" />

image 5:XSS.report page showing browser storage and DOM information for the admin dashboard.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e22882a9-a3c8-4056-909e-ab95290f05d3" />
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
