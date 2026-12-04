## Title
Open Redirect in Logout & Login
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://expedia.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The logout functionality accepts a user-controlled redirect destination through the logout parameter. By modifying this parameter to an external URL, an attacker can redirect users from the trusted application to an arbitrary external website.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open https://expedia.pwnedbox.site/ and log in to the application.

2.Click the account menu and select Sign out.

3.Observe that the logout functionality uses the logout parameter.

4.Modify the parameter to an external URL using the following crafted URL: https://expedia.pwnedbox.site/?logout=https://www.bing.com

5.Open the crafted URL directly in the browser.

6.Observe that the user is redirected to https://www.bing.com instead of remaining on the application.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: Account menu showing the Sign out option.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/796fad4b-65c7-4f98-b4cd-b95c21c45703" />

Image 2:Logout functionality using the ?logout=1 parameter.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5df8d1d5-afb0-4bc9-9c0e-dc4e68d51c80" />

Image 3:Modified logout parameter containing an external destination.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a5f3ed73-e739-4449-95cb-ecc0a530c355" />

## Impact
- It allows attackers to redirect users to malicious or phishing websites through a trusted application URL.
- It may lead to credential theft, sensitive information disclosure, or social engineering attacks.
- It can damage the application's reputation and be abused to distribute malicious links that appear to originate from a trusted domain.

## Remediation
- Validate redirect destinations against a strict allowlist of trusted domains and reject unauthorized external destinations.
- Use predefined internal paths or relative URLs instead of accepting arbitrary user-controlled redirect destinations.
- Parse and normalize the destination URL, allow only approved schemes such as `https`, and redirect to a safe default page if validation fails.
