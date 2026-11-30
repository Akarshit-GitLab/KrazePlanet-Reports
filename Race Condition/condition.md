## Title
Omise - Race Condition in Team Member Invitations
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://condition.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->

The application allows administrators to invite team members by assigning specific permissions.

During testing, multiple identical invitation requests were sent simultaneously using Burp Suite Repeater's parallel request functionality. The application processed these concurrent requests successfully and created multiple pending invitations for the same email address.

This indicates a race condition in the team member invitation process, allowing duplicate invitations to bypass the intended restriction.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Visit condition.pwnedbox.site and log in.

2.Navigate to Team & Access and click Invite Member.

3.Enter an email address, select Technical permission, and intercept the invitation request.

4.Send the request to Burp Suite Repeater and create multiple copies.

5.Send all requests simultaneously using Send group (parallel).

6.Return to https://condition.pwnedbox.site/ and verify duplicate pending invitations for the same email address.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:  Invitation form with the target email address and Technical permission selected, alongside the intercepted POST request.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5df30b8-31c1-4cda-8644-19358aa001ad" />

Image 2:Multiple identical invitation requests sent simultaneously using Burp Suite Repeater, with successful HTTP responses.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cf1c2a5f-9baa-441e-a53c-d63474d77a35" />

Image 3: Team Members page displaying multiple pending invitations for the same email address.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2ba23ae9-15d1-462d-924d-83ed53c72eaa" />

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
