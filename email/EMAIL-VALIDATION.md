# Email validation

This is an email implementation, not a landing-page screenshot.

- The multipart `.eml` contains HTML, a plain-text alternative and the illustration as an inline CID image.
- Delivered by SMTP to a local Mailpit v1.35.0 inbox. No external recipient, mail service or application form received this test.
- The complete received email was visually reviewed in Mailpit using Chrome, at a 600 px desktop body and a 375 px mobile body.
- Mobile content and scroll width were both 375 px; the CTA was 311 px wide. The illustration loaded correctly from the embedded image.
- The two product columns stack on mobile. Text and the CTA remain live HTML, with a VML button fallback for Outlook.
- Mailpit HTML Check reported 91.76% supported, 7.58% partially supported and 0.66% unsupported across its 187 static feature checks. This is a feature-support estimate, not proof of rendering in every client.
- Actual Gmail, Outlook, Apple Mail, dark mode and a paid cross-client testing service have not been tested. A production campaign still needs those client checks and a real subscription/unsubscribe system.

Included: HTML, plain text, embedded-image `.eml`, desktop and mobile received-email captures. GOOD PAUSE is a fictional art-goods concept, with no active product offer.
