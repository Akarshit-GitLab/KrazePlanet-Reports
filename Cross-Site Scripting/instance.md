## Title
Reflected XSS - Cloud Instance Console
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://instance.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The application accepts user-controlled input through the fname and lname GET parameters and reflects the values in the HTML response.

During testing, an XSS payload was submitted through these parameters. However, the application applies htmlspecialchars() with ENT_QUOTES to the input before rendering it.

The source code confirms that special HTML characters and quotes are encoded, preventing the supplied input from being interpreted as executable HTML or JavaScript in the tested context.

No successful XSS execution was observed. This test demonstrates that the attempted reflected XSS is blocked by the application's existing output encoding.
## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->
1.Open the following crafted URL directly in the browser: https://instance.pwnedbox.site/?fname=Priyanshxop%27%22%3C%3EScRipT%3Ea%5Cu006cert(1)%3C%2FScRipT%3E

2.Observe that the supplied value is reflected in the First Name field.

3.pen the page source and inspect the reflected value. The special characters are encoded as HTML entities.

4.Review the application's source code and observe that both fname and lname are processed using htmlspecialchars() with ENT_QUOTES.

5.Confirm that the supplied payload does not execute JavaScript in the tested context.
## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1: The crafted input is submitted through the First Name and Last Name fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1d939444-20c5-4934-a198-2a5624ce4698" />

Image 2:  The page source shows the reflected input encoded as HTML entities.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/47106efe-eb4a-4181-b5ea-ffe0b4a8d976" />

image 3:  The application displays the input as text and no JavaScript execution is observed.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/640cc5da-e8f3-4888-9713-0af4fa27af97" />

## Impact
<!-- Explain what an attacker could achieve, who could be affected, and the realistic security consequences. -->
1.No exploitable reflected XSS impact was confirmed during this test.

2.The existing output encoding prevents the tested input from being interpreted as executable HTML or JavaScript in the reflected context.

3.This test does not establish an account takeover, session compromise, or unauthorized action.
## Remediation
<!-- Suggest specific steps to fix the vulnerability. Include secure coding practices or configuration changes where appropriate. -->
1.Continue applying context-aware output encoding to all user-controlled data before rendering it in HTML.
2.Ensure output is encoded appropriately for its context, including HTML text, attributes, JavaScript, and URL contexts.
3.Maintain a restrictive Content Security Policy (CSP) as an additional defense-in-depth measure.
