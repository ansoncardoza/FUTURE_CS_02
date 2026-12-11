# EMAIL-01 – Phishing Investigation Findings

**Email Type:** Fake Account Verification  
**Classification:** Phishing  
**Risk Level:** High

## 1. Email Details

- Sender: account-security@micros0ft-login.example
- Reply-To: verify-account@external-mail.example
- Subject: Urgent: Your Microsoft Account Will Be Suspended
- Date: 11 December 2026

## 2. Identified Phishing Indicators

1. Lookalike domain: "micros0ft" uses the number zero instead of the letter "o".
2. Sender and Reply-To addresses are different.
3. Urgent language threatens account suspension.
4. The message requests immediate account verification.
5. SPF, DKIM and DMARC failures are reported in the supplied sample headers.

## 3. Potential Security Risks

- Credential theft.
- Unauthorized account access.
- Exposure of sensitive information.

## 4. Recommended Actions

- Do not click the verification link.
- Do not provide account credentials.
- Verify account notifications through a trusted official channel.
- Report the email to the IT/security team.

## 5. Analyst Conclusion

The email contains multiple phishing indicators, including a lookalike sender domain, Reply-To mismatch, urgent language and reported authentication failures.

It is classified as Phishing with High risk for this training exercise.

**Evidence:** email-content.png

**Validation limitation:** Synthetic email. Authentication results and sender identity have not been independently verified.