# 01 — Phishing Email Analysis

**Project:** InternCircle Cybersecurity — Project 03  
**Scope:** 5 sample emails (3 Phishing, 2 Genuine)  
**Safety Method:** Inspected senders and link previews by hovering / URL lookup (VirusTotal) without clicking any links or opening attachments  
**Last Reviewed:** December 2026

---

## 1. Warning Sign Checklist

Use these seven checks on every suspicious message:

| Check | What to Look For |
|---|---|
| **Sender** | Display name matches, but actual email address uses a misspelled or unrelated domain |
| **Urgency** | Threats of account suspension, fines, or deadlines like *"today"* or *"within 24 hours"* |
| **Greeting** | Generic wording (*"Dear Customer"*, *"Dear Student"*) instead of your actual name |
| **Links** | Anchor text looks official, but hover preview shows a different or non-HTTPS address |
| **Attachments** | Unexpected files, archives, or installers you were not anticipating |
| **Spelling & Grammar** | Awkward phrasing, inconsistent capitalization, or unusual formatting |
| **Request for Secrets** | Asks for passwords, OTPs, PINs, or payment card details by email |

---

## 2. Five Sample Email Analyses

> **Note for screenshots:** Place numbered callout markers (`[1]`, `[2]`, `[3]`, `[4]`) on each redacted screenshot in your repo to match the legend below.

### Email 1 — Fake University Scholarship / Portal Alert
- **Sample Subject:** *"Urgent: Student Scholarship & Portal Verification Required Today"*
- **Annotated Legend:**
  - `[1]` **Sender:** Display name says *"University Student Aid"*, while the sending address is `support@univ-aid-verify[.]com` (look-alike domain instead of the official university domain).
  - `[2]` **Urgency:** Claims financial aid will be cancelled *"within 24 hours"* unless verified immediately.
  - `[3]` **Link:** Anchor text reads *"Verify Scholarship Portal"*, while the hover preview shows `http://univ-aid-verify[.]com/login` (external domain, non-HTTPS).
  - `[4]` **Greeting & Request for Secrets:** Uses generic *"Dear Student"* and asks for the portal password and OTP.
- **Decision:** **Phishing**
- **Reason:** Combines a look-alike domain, artificial urgency, untrusted `http://` link, generic greeting, and a request for credentials and an OTP.

---

### Email 2 — Fake Parcel / Delivery Fee Notice
- **Sample Subject:** *"Delivery Failed: Customs/Handling Fee Due for Your Package"*
- **Annotated Legend:**
  - `[1]` **Sender:** Comes from an unrelated external/free email address impersonating a courier service.
  - `[2]` **Urgency:** Warns the parcel will be returned today unless a fee is paid immediately.
  - `[3]` **Spelling & Tone:** Awkward phrasing and inconsistent capitalization across a short notice.
  - `[4]` **Request for Secrets:** Prompts the recipient to enter card or payment details through an unverified external link.
- **Decision:** **Phishing**
- **Reason:** Uses a classic delivery-fee lure, urgency, and a prompt to submit payment details on an untrusted page.

---

### Email 3 — Fake Account Security / Login Warning
- **Sample Subject:** *"Security Alert: Unusual Sign-In Detected on Your Account"*
- **Annotated Legend:**
  - `[1]` **Sender:** Impersonates a widely used cloud/email provider with a slightly altered domain name.
  - `[2]` **Link:** Hover preview leads to a look-alike sign-in page instead of the official service domain.
  - `[3]` **Request for Secrets:** Asks the user to confirm their current password and verification code to keep the account active.
- **Decision:** **Phishing**
- **Reason:** Classic credential-harvesting lure exploiting fear of account compromise.

---

### Email 4 — Routine Course / LMS Announcement
- **Sample Subject:** *"Syllabus & Lab Schedule Update for Spring Term"*
- **Annotated Legend:**
  - `[1]` **Sender:** Comes from the expected institutional domain with matching display name and academic context.
  - `[2]` **Tone & Greeting:** Calm, non-urgent academic notice addressed to the class without threatening account loss.
  - `[3]` **Links & Secrets:** Links point to the known institutional learning portal (`https://...`), with **no** requests for passwords, OTPs, or payment details.
- **Decision:** **Safe**
- **Reason:** Expected communication from a verified institutional source with no urgency traps or secret requests.

---

### Email 5 — Legitimate Subscription / Receipt Notification
- **Sample Subject:** *"Receipt for Your Subscription Renewal"*
- **Annotated Legend:**
  - `[1]` **Sender:** Matches the service's legitimate domain and expected billing cycle.
  - `[2]` **Content & Links:** Confirms a routine transaction without demanding urgent action, credential re-entry, or OTPs; billing can also be verified directly inside the official app or website.
  - `[3]` **Attachments & Secrets:** No unexpected executable/archive attachments and no requests for sensitive secrets.
- **Decision:** **Safe**
- **Reason:** Consistent sender, calm tone, and no credential or OTP harvesting.

---

## 3. Summary Table

| # | Sample Email | Key Findings | Decision |
|---|---|---|---|
| 1 | Fake University Scholarship Alert | Look-alike domain, urgency, `http://` link, asks for password & OTP | **Phishing** |
| 2 | Fake Delivery Fee Notice | Unrelated sender, urgency, awkward tone, asks for payment info | **Phishing** |
| 3 | Fake Account Security Alert | Altered sender domain, look-alike login link, asks for password & code | **Phishing** |
| 4 | Routine Course / LMS Announcement | Verified domain, calm tone, official portal link, no secret requests | **Safe** |
| 5 | Legitimate Subscription Receipt | Expected domain & billing cycle, no urgency, no secret requests | **Safe** |
