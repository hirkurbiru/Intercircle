

**Project:** InternCircle Cybersecurity — Project 02  
**Standard Referenced:** NIST SP 800-63B Revision 4 (finalized July 2025)  
**Last Reviewed:** December 2026

---

## 1. Sample Policy Under Review

The fictional sample password policy includes the following rules:
- At least 8 characters
- Must include a symbol
- Change every 30 days
- No spaces allowed
- Block pasting passwords

## 2. Audit Comparison Table (vs. NIST SP 800-63B-4)

| Old Policy Rule | Verdict | Reason (Modern Guidance) |
|---|---|---|
| **At least 8 characters** | **Change** | Length matters more than complexity. Under NIST SP 800-63B Rev. 4, passwords used as the *only* factor should be at least **15 characters** long (at least **8 characters** when paired with MFA), and systems should allow at least **64 characters** so users can pick passphrases. |
| **Must include a symbol** | **Remove** | Mandatory composition rules (uppercase, numbers, symbols) are discouraged under NIST SP 800-63B-4 because they push users toward predictable patterns like adding `!` at the end (`Password1!`). |
| **Change every 30 days** | **Remove** | Forced periodic rotation typically backfires. Users make small, predictable changes (`Password1`, `Password2`), reuse passwords, or write them down. Passwords should only be changed when there is evidence of compromise. |
| **No spaces allowed** | **Remove** | Blocking spaces prevents users from creating long, memorable passphrases. Modern guidance recommends accepting all printable ASCII characters, Unicode characters, and spaces. |
| **Block pasting passwords** | **Remove** | Blocking copy-and-paste stops users from using password managers (such as Bitwarden), which usually leads to shorter, reused passwords. |
| *(Missing)* **Breached-password screening** | **Add** | New and changed passwords should be checked automatically against a blocklist of commonly used or previously breached passwords (such as Have I Been Pwned's Pwned Passwords approach—without typing real passwords into public websites). |
| *(Missing)* **Multi-factor authentication (MFA)** | **Add** | Passwords alone are vulnerable to phishing and leaks. Requiring MFA reduces the risk of account takeover. |
| *(Missing)* **No password hints / KBA** | **Add** | Password hints and knowledge-based security questions are easily guessed or researched online and should not be used. |

## 3. Hidden Problems Found in the Sample Policy

- **Sticky-note behavior:** Requiring symbols alongside monthly resets pushes staff to write passwords down near their desks.
- **Predictable rotation:** Forced 30-day changes train users to increment numbers or swap one letter, which automated guessing tools handle easily.
- **Password reuse:** Without password-manager or copy-paste support, people tend to reuse the same password across work and personal accounts.

## 4. References

1. **National Institute of Standards and Technology (NIST).** *SP 800-63B Revision 4: Digital Identity Guidelines — Authentication and Lifecycle Management* (finalized July 2025).
2. **Have I Been Pwned (Pwned Passwords).** `haveibeenpwned.com` *(explanation only; no real passwords entered)*.
3. **Bitwarden.** `bitwarden.com`.
