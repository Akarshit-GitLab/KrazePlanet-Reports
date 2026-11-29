## Title
Stored XSS - Events & Polls Activity Center
<!-- Write a short, clear title describing the vulnerability and where it was found. Example: Stored XSS in User Profile -->

## Description
**Affected URL:** https://articles.pwnedbox.site/
<!-- Explain what the vulnerability is, where it exists, and why it is a security issue. Include the affected URL or endpoint. -->
The Events & Polls Activity Center contains a stored cross-site scripting (XSS) vulnerability. User-controlled event and poll fields are stored and later rendered without proper HTML output encoding. HTML event-handler payloads execute JavaScript when the created event or poll is displayed. This can affect other users who view the stored content.

## Steps to Reproduce
<!-- Provide clear, numbered steps so another person can reproduce the issue. Include required requests, parameters, and actions. -->


1.Open https://articles.pwnedbox.site/ and log in to the lab account.

2.Navigate to the Events & Polls section.

3.In the Create Community Event form, enter the following payloads into the Event Title, Event Date & Time, and Event Description fields:

akarshit"><><Img SrC=x OnErRoR=confirm(1)>
akarshit"><><Img SrC=x OnErRoR=confirm(2)>
akarshit"><><Img SrC=x OnErRoR=confirm(3)>

4.Click Publish Event.

5.Observe the JavaScript confirmation dialog and dismiss it.

6.Verify that the event is saved and the injected content appears in the scheduled event listing.

7.Open Interactive Polls and enter similar payloads in the Poll Question, Poll Description, and Poll Options fields.

8.Click Publish Poll and observe the confirmation dialog.

9.View the stored event or poll and inspect the page source to verify that the injected HTML is rendered.

## POC (Proof of Concept)
<!-- Add screenshots, HTTP requests/responses, payloads, or videos that demonstrate the vulnerability. -->
Image 1:  Event form populated with payloads in the title, date/time, and description fields.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/067912c7-a2ce-48fb-83c1-8ce3f0aa9ab1" />

Image 2: Confirmation dialog appears after publishing the event; the event is stored and displayed.
<img width="1918" height="966" alt="image" src="https://github.com/user-attachments/assets/d1cd44ea-f74f-4066-ae77-18e557b5ca41" />

Image 3: Page source shows the injected payload in the stored event title, date/time, and description.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/47d38243-e778-4199-b1c6-27cd24d2e71d" />
Image 4: Poll form populated with payloads in the question, description, and options.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f156c164-e784-4915-b60b-a0cc78519e98" />
Image 5: Confirmation dialog appears after publishing the poll.
<img width="1918" height="972" alt="image" src="https://github.com/user-attachments/assets/79559555-9175-4e78-ba27-a8e34b7bf686" />
Image 6: Page source shows the stored event content rendered with injected markup.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0785ebd5-ca28-4b72-895d-7efa21024097" />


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
