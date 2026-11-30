## Title
Urban Dictionary - Race Condition in Definition Votes
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://cablej.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The voting functionality is vulnerable to a race condition. Sending multiple vote requests simultaneously allows the same user to increase a definition's vote count multiple times.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->

1.Access https://cablej.pwnedbox.site/ and log in to the application.

2.Open a definition and click the Like button while intercepting the POST request to /vote.php using Burp Suite.

3.Send the intercepted request to Burp Suite Repeater, create multiple copies, and group them together.

4.Configure the Repeater group to send all requests in parallel and execute them simultaneously.

5.Observe the responses and verify that the definition's like count increases multiple times.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Initial definition page showing the Like button and existing vote count.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3c607633-5994-4469-ae67-f87fbddebf1f" />

Image 2:Multiple parallel vote requests executed in Burp Suite Repeater with successful server responses.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b5495a1a-70ae-4623-921d-9aa6b62d5e10" />

Image 3:Updated definition page displaying the increased like count of 1849.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e8340c8c-6939-4b8a-9a54-4ca8aa4fd06a" />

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
