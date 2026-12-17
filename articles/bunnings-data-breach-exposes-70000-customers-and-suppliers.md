# Bunnings data breach exposes 70,000 customers and suppliers

**Severity:** medium | **Category:** Data Breach,Cyberattack | **Updated:** 2026-12-09 | **Reading time:** 4 min

Australian hardware retailer Bunnings has confirmed a data breach that exposed the personal information of approximately 70,000 customers and suppliers in Australia and New Zealand. The incident, discovered on December 9, 2026, resulted from a system vulnerability. Exposed data includes names, email addresses, and phone numbers. Bunnings stated that more sensitive data like passwords and financial details were not compromised. The company has since remediated the vulnerability and is notifying all affected individuals.

## Executive Summary
On December 9, 2026, Australian retail giant **[Bunnings](https://www.bunnings.com.au/)** announced it had sustained a data breach affecting approximately 70,000 individuals across Australia and New Zealand. An unauthorized third party exploited a system vulnerability to access a database containing the personal information of customers and suppliers. The compromised data includes names, email addresses, and telephone numbers. **Bunnings** has assured the public that sensitive financial information, passwords, and dates of birth were not accessed. The company has fixed the vulnerability, launched an investigation, and is in the process of notifying all affected parties. The incident has been reported to the relevant privacy commissioners in both Australia and New Zealand.

---

## Threat Overview
The breach was the result of an external attacker exploiting an unspecified vulnerability in a system related to accounts on the company's websites and mobile applications. The attacker's goal appears to have been the theft of personally identifiable information (PII).

- **Date of Discovery**: December 9, 2026
- **Attack Vector**: Exploitation of a system vulnerability.
- **Affected Platforms**: `Bunnings.com.au`, `Bunnings.co.nz`, trade portals, and mobile apps (Retail and PowerPass).
- **Data Compromised**: Names, email addresses, and telephone numbers.
- **Data NOT Compromised**: Passwords, dates of birth, credit card details, transaction history.

## Impact Assessment
While the breach did not expose highly sensitive financial data, the stolen PII poses a significant risk to the 70,000 affected individuals. This information is highly valuable for cybercriminals, who can use it to conduct targeted phishing campaigns, smishing (SMS phishing) attacks, and social engineering. Attackers could impersonate Bunnings in emails or text messages to trick customers and suppliers into revealing more sensitive information, such as passwords or financial details. For Bunnings, the incident results in reputational damage and requires a costly response effort, including notifications and potential credit monitoring services. It also invites scrutiny from regulatory bodies like the Office of the Australian Information Commissioner.

## IOCs — Directly from Articles
No specific file hashes, IP addresses, or domains were provided in the source articles.

## Detection & Response
Bunnings' internal teams identified the breach on December 9. Their response actions included:

1.  Immediately addressing and remediating the system vulnerability to prevent further access.
2.  Launching a comprehensive investigation to determine the full scope of the breach.
3.  Notifying the **Office of the Australian Information Commissioner (OAIC)**, the **Australian Signals Directorate (ASD)**, and the **Office of the Privacy Commissioner in New Zealand**.
4.  Preparing to directly contact all 70,000 affected individuals to inform them of the breach and provide guidance.

## Mitigation
For customers and suppliers affected by this breach, and for organizations looking to prevent similar incidents, the following steps are recommended.

### For Affected Individuals
- **Be Vigilant**: Be on high alert for phishing emails or smishing messages that claim to be from Bunnings or its partners. Do not click on links or download attachments from unsolicited communications.
- **Verify Communications**: If you receive a suspicious message, contact Bunnings directly through their official website or customer service number to verify its legitimacy. Do not use the contact information provided in the suspicious message.
- **Use Unique Passwords**: Ensure that the password you use for your Bunnings account is not reused on any other website.

### For Organizations
- **Vulnerability Management**: Implement a robust vulnerability management program that includes regular scanning, penetration testing, and a timely patch management process to identify and remediate flaws like the one exploited here. This is a direct application of [`M1051 - Update Software`](https://attack.mitre.org/mitigations/M1051/).
- **Data Minimization**: Only collect and retain the personal data that is absolutely necessary for business operations. Reducing the amount of stored PII minimizes the impact of a potential breach.
- **Access Control**: Enforce strict access controls to databases containing PII, ensuring that only authorized personnel and systems can access the data.

**Tags:** Bunnings, Data Breach, PII, Australia, New Zealand, Retail

## Sources
- [Data Breach Notification](https://www.bunnings.com.au/media-centre/media-releases/2026/notice-regarding-bunnings-data-breach) — Bunnings (2026-12-09)

---
Source: https://cyber.netsecops.io/articles/bunnings-data-breach-exposes-70000-customers-and-suppliers/
