## Title
Dust - Race Condition in Folder Creation (Folder Limit Bypass)
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://duststaff.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The folder creation functionality is vulnerable to a race condition that allows an authenticated user to bypass the application's limit of 10 folders. When multiple folder creation requests are submitted simultaneously, the server processes concurrent requests without properly enforcing the folder limit. As a result, users can create more than 10 folders despite the intended restriction. During testing, parallel requests sent through Burp Suite Repeater received successful responses, and multiple folders with the same name appeared in the folder listing. This indicates that the folder limit is not enforced safely during concurrent operations.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Access https://duststaff.pwnedbox.site/ and log in.

2.Navigate to Knowledge → Folders and intercept a folder creation request to /api/folders.php using Burp Suite.

3.Send the request to Burp Suite Repeater, create multiple copies, and send them in parallel.

4.Verify that multiple folders are created despite the intended folder limit.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:Folder creation form showing the folder name and Save button.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4de2954c-e474-462e-83bf-065312d0955d" />

Image 2:Burp Suite Repeater showing parallel requests and successful folder creation response.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aec726cc-6601-4fbf-8099-1e599013d6d0" />

Image 3: Folder listing showing multiple folders with the same name after the race condition.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f235afbf-f758-4516-b3e9-4de751332984" />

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
