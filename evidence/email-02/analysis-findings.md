# EMAIL-02 – Suspicious Email Investigation Findings

**Email Type:** Unexpected Invoice  
**Classification:** Suspicious  
**Risk Level:** Medium-High

## 1. Email Details

- Sender: billing@vendor-invoice.example
- Reply-To: payment-review@external-mail.example
- Subject: Pending Payment: Invoice INV-2026-1048
- Attachment Reference: invoice_2026.zip

## 2. Identified Suspicious Indicators

1. Unexpected invoice notification.
2. Sender and Reply-To addresses do not match.
3. The email requests urgent payment.
4. An unexpected ZIP attachment is referenced.
5. SPF softfail, DKIM none and DMARC fail are reported in the supplied sample headers.

## 3. Potential Security Risks

- Malware delivery through a malicious attachment.
- Financial fraud.
- Unauthorized disclosure of business information.

## 4. Recommended Actions

- Do not open the ZIP attachment.
- Verify the invoice through a previously known vendor contact.
- Do not reply to suspicious payment requests.
- Report the email to the IT/security team.

## 5. Analyst Conclusion

The unexpected invoice, payment urgency, Reply-To mismatch and attachment reference indicate potential phishing or invoice fraud.

The email is classified as Suspicious with Medium-High risk for this training exercise.

**Evidence:** email-content.png

**Validation limitation:** Synthetic email. The attachment was not supplied or analyzed, and authentication results were not independently verified.