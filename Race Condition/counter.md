## Title
CodeShack - Race Condition in OTP Resend Limit Bypass
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://counter.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application implements a resend limit to restrict the number of OTP verification emails a user can request.

During testing, multiple resend requests were sent simultaneously using Burp Suite Repeater's parallel request functionality. The server processed multiple requests successfully, allowing several OTP emails to be generated despite the configured resend restriction.

This indicates a potential race condition in the OTP resend rate-limiting mechanism.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://counter.pwnedbox.site/verify.php and log in using a registered email address.

2.On the OTP verification page, click Resend Code and intercept the POST request to /resend.php using Burp Suite.

3.Send the request to Repeater, create multiple copies, and group them together.

4.Configure the group to send all requests in parallel and execute them simultaneously.

5.Check the HTTP responses and email inbox to verify that multiple OTP emails are received despite the resend limit.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: enter login credentials
<img width="1920" height="1080" alt="Screenshot_2026-11-30_18_14_45" src="https://github.com/user-attachments/assets/6c78fdfc-9f1d-49de-8473-dd623618a72a" />

Image 2: capture the resend otp request in burpsuit 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/74900c4f-ce27-46da-8534-be9718553c91" />

Image 3: dupliacate the request in repeated up to 20 and make a group and send parallel attack
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ae0365ee-c1e7-470e-a6e4-ba10c3fe49f3" />

Image 4: Multiple Otp resend sucessfully
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5289d716-fdd0-403b-b623-278a583b5d9d" />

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
