# PHISHING EMAIL ANALYSIS REPORT

## 1. Introduction
This report analyses a suspicious email impersonating Banco do Bradesco (Livelo). The objective is to identify phishing characteristics by examining the sender address, email headers, authentication results, suspicious URLs and email content.

## 2. Objective
To identify phishing indicators in a suspicious email sample and understand the techniques used by attackers to deceive recipients.

## 3. Tools Used
- Notepad – To inspect the raw email file.
- Google Admin Toolbox – Messageheader Analyzer – To analyse email headers.
- Email sample (.eml file) – For investigation.

## 4. Email Sample Details

| Field | Details |
|---|---|
| Subject | CLIENTE PRIME - BRADESCO LIVELO |
| Sender | banco.bradesco@atendimento.com.br |
| Recipient | phishing@pot |
| Date | 19 September 2023 |
| Sender IP | 137.184.34.4 |
| Claimed Organisation | Banco do Bradesco (Livelo) |

## 5. Header Analysis

The email headers were examined using Google Admin Toolbox Messageheader Analyzer.

The following authentication results were observed:

- **SPF:** temperror – Temporary error during SPF verification.
- **DKIM:** none – No DKIM signature detected.
- **DMARC:** temperror – Temporary error during DMARC verification.
- **Composite Authentication:** fail (reason=001).
- **Return-Path:** Uses a different address from the displayed sender.
- **Authentication:** The message was treated as anonymous.

These findings raise concerns about the sender's authenticity.

## 6. Phishing Indicators Identified

1. **Sender impersonation:** The email claims to represent Banco do Bradesco but uses a sender domain that requires independent verification.
2. **Urgent language:** The subject claims that 92,990 points are expiring today.
3. **Fear of loss:** The message pressures recipients to redeem points immediately.
4. **Suspicious URL:** The email contains a link to an unrelated-looking domain.
5. **Unverified reward claim:** It promises a large number of reward points to encourage interaction.
6. **Authentication concerns:** SPF and DMARC returned temporary errors, while DKIM was absent.
7. **Different Return-Path:** The return address does not match the displayed sender identity.

## 7. Suspicious URLs

The following URLs were extracted from the email:

- https://blog1seguimentmydomaine2bra.me/
- https://blog1seguimentmydomaine2bra.me/

Both links point to the same domain, which does not visibly match the claimed organisation.

**Safety precaution:** The URLs were not opened during the investigation.

## 8. Social Engineering Techniques

The email uses the following techniques:

- Creating urgency by claiming that reward points will expire.
- Using a recognised organisation's name to gain trust.
- Offering attractive rewards to encourage users to click.
- Creating fear of losing accumulated benefits.

## 9. Conclusion

The analysed email exhibits multiple phishing characteristics, including brand impersonation, suspicious URLs, urgency-based language and email authentication concerns.

The findings strongly suggest a phishing attempt intended to persuade recipients to interact with an unverified website. Users should avoid clicking suspicious links or sharing personal information.

## 10. Safety Recommendations

- Verify the sender through the organisation's official website.
- Avoid clicking unknown links.
- Never share passwords, OTPs or banking information through suspicious emails.
- Check email authentication and sender details.
- Report suspicious emails to the appropriate security team.

## 11. Result

Successfully analysed a suspicious email sample and identified multiple phishing indicators through email header analysis and content inspection.
