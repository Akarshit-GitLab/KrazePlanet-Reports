## Title
Hacker101 CTF - Race Condition in Flag Submission
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://dropper.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The flag submission functionality is vulnerable to a race condition. Sending multiple identical submission requests simultaneously allows the same flag to be processed multiple times, resulting in duplicate points.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Access https://dropper.pwnedbox.site/ and log in to the Hacker101 CTF application.

2.Open the flag submission form and enter a valid flag.

3.Intercept the POST request to /submit.php using Burp Suite and send it to Repeater.

4.Create multiple copies of the request, group them, and configure the group to send requests in parallel.

5.Send the requests simultaneously and verify that the dashboard displays duplicate points and a Race Triggered status.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Flag submission request intercepted in Burp Suite Proxy.
<img width="1918" height="1017" alt="image" src="https://github.com/user-attachments/assets/6ae8a348-4bcb-4f66-aab5-9de1e5e24740" />

Image 2:Multiple parallel flag submission requests executed using Burp Suite Repeater.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6bf1b5d5-88ad-4528-8cce-99fac0af2e0f" />

Image 3:Dashboard displaying 10 / 1 points and Race Triggered status, confirming duplicate flag processing.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c30cb8da-c294-4bbe-a0cd-835d9f6b5822" />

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
