

**Target audience:** College students  
**Research topic:** Weak passwords and stale accounts  
**Research status:** Research draft  
**Last reviewed:** 16 December 2026

---

## 1. Introduction

A weak password is a password that is short, predictable, common, or easy to guess—such as `Password1` or `123456`. Reusing the same password across multiple services or leaving old accounts active makes credential attacks even easier.

For college students, weak or reused passwords put student portals, email accounts, cloud storage, banking apps, and social media profiles at risk. If one low-security account is breached or guessed, attackers often try that same password on other accounts—a technique known as credential stuffing.

**Key point:** Even strong security tools cannot fully protect an account if the password is guessable, reused, or left guarding an unused account.

## 2. How a weak-password attack works

A typical credential compromise may follow these stages:

1. **Target discovery:** Attackers identify login portals, leaked credential lists, or old, unmonitored accounts.
2. **Guessing or credential reuse:** Attackers try common passwords, dictionary words, personal details, or passwords leaked from unrelated breaches.
3. **Unauthorised access:** A weak or reused password allows entry without needing to bypass technical defences directly.
4. **Privilege escalation or lateral movement:** Once inside, attackers may access sensitive files, pivot to connected systems, or deploy malware such as ransomware.
5. **Data exposure or abuse:** Attackers steal, alter, or lock data, or use the account for further unauthorised activity.

## 3. Common password and account weaknesses

| Weakness | Description | Example |
|---|---|---|
| Common or default passwords | Predictable strings widely tested first by attackers. | Using `Password1`, `123456`, or `qwerty`. |
| Password reuse | Using the same password across multiple websites or apps. | Using your personal email password on a campus club or forum site. |
| Dormant or test accounts | Old, forgotten, or unused accounts left active without review. | An old test or student account left enabled long after it is needed. |
| Missing multi-factor authentication (MFA) | Relying solely on a password to sign in. | Logging into an account with only a username and password. |

## 4. Real-world incident: Welsh organisations ransomware incident (2024)

**Incident date:** 1 November 2024  
**Organisations:** Ogi Networks Limited (ONL) and Data Cymru

Following a ransomware attack on 1 November 2024 affecting Ogi Networks and Data Cymru, the UK Information Commissioner's Office (ICO) reported on security failures linked to the breach:

- An old test account called `Test2` was protected by the very weak password `Password1`.
- The attack exposed personal information belonging to 3,300 people, most of whom were children.
- The incident highlighted the importance of strong password policies, multi-factor authentication, and disabling unused accounts.

**Why this incident matters:** It demonstrates how a single weak password on an overlooked or old account can open the door to a major incident affecting thousands of people.

**Evidence limitation:** Public reporting highlights the role of the weak password on the `Test2` account and the resulting data exposure, without publishing every internal forensic step of the intrusion.

**Primary source:** UK Information Commissioner's Office (ICO) — *Password1 is not an appropriate password*

## 5. Potential impacts of weak passwords

A weak or compromised password can result in:

- **Account takeover:** Attackers can read messages, change recovery details, or lock you out of your account.
- **Data exposure:** Personal records, academic files, or private messages may be viewed or stolen.
- **Chain-reaction compromise:** Reused passwords can expose multiple accounts at once.
- **Ransomware or wider network impact:** Weak credentials on shared or remote accounts can contribute to broader system disruption.

## 6. Warning signs students should recognise

Be cautious if:

- You use the same password across college, email, shopping, or social accounts.
- Your password includes common words, number sequences (`123456`), or easy variations like `Password1`.
- You still have old accounts from past classes, trials, or services you no longer use.
- You receive unfamiliar login alerts, password-reset emails you did not request, or signs of account access you do not recognise.

## 7. Prevention and safety measures

### For students

1. **Create long, unique passwords:** Use long passphrases or strong random passwords—never reuse passwords across accounts.
2. **Use a password manager:** Store unique passwords safely so you do not have to rely on memory or reuse weak ones.
3. **Enable multi-factor authentication (MFA):** Add an extra verification step on email, banking, and campus accounts.
4. **Disable or delete unused accounts:** Clean up old accounts you no longer need.
5. **Never share credentials:** Do not share your login details with others or enter them on untrusted sites.

### If you suspect a weak or reused password was exposed

- Change the password immediately to a strong, unique one on the official website or application.
- Change that password on every other account where you reused it.
- Enable or review MFA and sign out of unknown active sessions.
- Alert your college IT team or service provider if a campus or organisation account is involved.

## 8. Conclusion

Weak and reused passwords remain a straightforward entry point for attackers. The Welsh organisations incident shows how an overlooked account with a basic password like `Password1` can lead to serious data exposure. Students can sharply reduce their risk by using unique passwords, a password manager, MFA, and regular account cleanup.

**Remember: One strong, unique password per account—backed by MFA.**

## 9. References

1. **UK Information Commissioner's Office (ICO).** *Password1 is not an appropriate password* (Reporting on the November 2024 ransomware incident involving Ogi Networks and Data Cymru).
2. **Cybersecurity and Infrastructure Security Agency (CISA).** *Require Strong Passwords & Multi-Factor Authentication.*  
   https://www.cisa.gov/secure-our-world
3. **National Institute of Standards and Technology (NIST).** *Passwords and Authentication.*  
   https://www.nist.gov/itl/smallbusinesscyber/guidance-topic/passwords-and-authentication

---

*Prepared for educational and cybersecurity-awareness purposes. Incident-specific facts are based on the cited public reporting; general attack descriptions and safety recommendations are supported by the guidance listed above.*
