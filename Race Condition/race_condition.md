## Title
Slack - Race Condition in Account Creation Survey (Unlimited Credits)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://race-condition.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application allows users to complete an account setup survey and receive $100 in credits.

During testing, multiple identical survey submission requests were sent simultaneously using Burp Suite Repeater's parallel request functionality. The application processed multiple submissions successfully and credited $100 for each submission instead of restricting the reward to a single completed survey.

This indicates a race condition in the survey submission and credit allocation process.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
Access https://race-condition.pwnedbox.site/ and log in.
Navigate to the Account Setup Survey, complete it, and intercept the POST request to /survey.php using Burp Suite.
Send the request to Repeater, create multiple copies, and group them together.
Configure the group to send all requests in parallel and execute them simultaneously.
Check the Billing History and verify that multiple $100 credit entries have been generated for the same survey.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Completed survey and intercepted POST request to /survey.php using Burp Suite.
<img width="1918" height="1021" alt="image" src="https://github.com/user-attachments/assets/b74833e5-89bd-4a95-a381-08aa52600980" />

Image 2:Multiple identical survey requests sent simultaneously through Burp Suite Repeater. The server successfully processes the requests.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aef31a8e-739f-48ea-ba40-faf7b776b04d" />

Image 3:Billing History showing multiple Survey completed entries, each displaying Credited $100.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2b7ea4f9-a9be-4bf8-b4cd-bb6f246670c1" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
1.Attackers may bypass OTP resend restrictions by sending concurrent requests.

2.Repeated OTP generation may result in email flooding and unnecessary resource consumption.

3.Users may receive multiple verification codes, causing confusion and potentially disrupting the account verification process.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1.Implement atomic OTP resend operations using database transactions, row-level locking, or atomic counter updates to ensure concurrent requests cannot bypass rate limits.

2.Enforce server-side rate limiting with strict per-account and per-email resend limits, cooldown periods, and synchronized counters. Ensure these controls remain consistent across multiple application instances.

3.Generate OTPs securely, invalidate previous codes when a new OTP is issued, enforce OTP expiration and single-use validation, and reject duplicate or excessive resend requests.
