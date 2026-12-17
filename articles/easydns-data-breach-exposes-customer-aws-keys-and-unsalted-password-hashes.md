# easyDNS breach exposes customer AWS keys and unsalted password hashes

**Severity:** high | **Category:** Data Breach,Cloud Security | **Updated:** 2026-12-01 | **Reading time:** 6 min

Canadian domain registrar easyDNS disclosed a data breach on November 26, 2026, after an attacker compromised an internal monitoring system. The threat actor exfiltrated customer data, including names, contact information, and partial billing details. Critically, the breach exposed AWS API keys for customers using the easyRoute53 service and 28,941 unsalted SHA-256 password hashes for easyMail mailboxes. The company detected the intrusion after customers reported misuse of their AWS keys. easyDNS is forcing password resets and has upgraded its hashing algorithm, but the exposed data poses a significant risk of account takeover and further compromise.

## Executive Summary
On November 26, 2026, Canadian domain registrar and DNS provider **[easyDNS](https://easydns.com/)** announced it had suffered a significant data breach. The incident began on November 25 when an attacker compromised an internal monitoring system, which provided a pivot point to access and exfiltrate sensitive customer data. The exposed information includes customer names, addresses, emails, phone numbers, and partial credit card details. More critically, the breach exposed customer-provided **[AWS](https://aws.amazon.com/)** API keys stored for the company's easyRoute53 integration service. Furthermore, 28,941 unsalted SHA-256 password hashes for easyMail accounts were stolen, leaving them highly susceptible to offline cracking. The company has urged affected customers to rotate their AWS keys immediately and has forced a password reset for its control panel. The incident highlights the severe risks associated with storing long-lived user credentials and using outdated password hashing schemes.

---

## Threat Overview
The attack originated from the compromise of an internal monitoring system. This initial foothold allowed the threat actor to execute commands on other servers within the easyDNS environment. The attacker then proceeded to copy and exfiltrate database tables containing customer information. 

The most significant data compromised includes:
- **Customer PII:** Names, physical addresses, email addresses, and phone/fax numbers.
- **Partial Billing Data:** Last four digits of credit cards, expiry dates, and billing addresses.
- **AWS API Keys:** Keys provided by customers for the 'Bring-Your-Own-Keys' (BYOK) easyRoute53 service, which integrates with Amazon's Route 53.
- **Unsalted Password Hashes:** 28,941 `SHA-256` hashes for easyMail mailboxes were stolen without any associated salt, making them trivial to crack using rainbow tables.

easyDNS became aware of the breach after its own AWS account was accessed without authorization and customers began reporting misuse of their BYOK credentials. The company has since upgraded its password hashing for easyMail to `SHA-512-CRYPT` with unique salts for future protection, but this does not remediate the risk from the already-exposed hashes.

---

## Technical Analysis
The attack path demonstrates a classic pivot from a less-secure internal system to critical data stores. The failure to properly salt password hashes is a major security lapse that violates modern cryptographic standards.

### MITRE ATT&CK Techniques
- **[`T1190 - Exploit Public-Facing Application`](https://attack.mitre.org/techniques/T1190/):** The initial access likely involved exploiting a vulnerability in the internet-facing monitoring system.
- **[`T1059 - Command and Scripting Interpreter`](https://attack.mitre.org/techniques/T1059/):** The attacker executed commands on servers after gaining initial access to pivot and access databases.
- **[`T1552.005 - Cloud Credentials`](https://attack.mitre.org/techniques/T1552.005/):** The attacker specifically targeted and exfiltrated AWS API keys stored by easyDNS.
- **[`T1555.003 - Credentials from Password Stores`](https://attack.mitre.org/techniques/T1555.003/):** The theft of the database containing unsalted password hashes constitutes a compromise of a password store.
- **[`T1003.008 - /etc/passwd and /etc/shadow`](https://attack.mitre.org/techniques/T1003.008/):** While not a direct match, the theft of the password hash database is conceptually similar to stealing the shadow file, as it allows for offline cracking.
- **[`T1041 - Exfiltration Over C2 Channel`](https://attack.mitre.org/techniques/T1041/):** The attacker exfiltrated the stolen database tables from the easyDNS network.

---

## Impact Assessment
The impact on easyDNS customers is severe. Those who had their AWS keys stolen are at immediate risk of having their cloud environments compromised, potentially leading to data theft, service disruption, and significant financial costs from resource abuse (e.g., cryptojacking). Customers whose easyMail password hashes were stolen are at high risk of their email accounts being taken over, which can then be used for phishing, password resets on other services, and business email compromise (BEC) attacks. The use of unsalted SHA-256 makes these hashes easy to crack, meaning customers who reused passwords across different services are exposed to widespread credential stuffing attacks. The breach also causes significant reputational damage to easyDNS as a security and infrastructure provider.

---

## IOCs — Directly from Articles
No specific file hashes, IP addresses, or domains for the malicious infrastructure were provided in the source articles.

---

## Cyber Observables — Hunting Hints
For organizations using services with BYOK features, the following observables are relevant:

| Type | Value | Description |
|---|---|---|
| log_source | `AWS CloudTrail` | Monitor for API calls from unexpected IP ranges or regions using keys associated with third-party services. | 
| api_endpoint | `iam.amazonaws.com` | Look for anomalous activity related to IAM user/role creation or permission changes initiated by a compromised key. | 
| string_pattern | `(A3T[A-Z0-9]|AKIA|AGPA|AROA|AIPA|ANPA|ANVA|ASIA)[A-Z0-9]{16}` | Regular expression for AWS Access Key IDs. Scan logs and code for hardcoded keys. | 
| event_id | `ConsoleLogin` with `responseElements.MFAAuthenticated` as `false` | In AWS CloudTrail, a successful console login without MFA could indicate a compromised credential. | 

---

## Detection & Response
Detecting the misuse of stolen API keys requires diligent monitoring of cloud logs.

### Detection Strategies
1.  **CloudTrail Analysis:** Continuously monitor **[AWS](https://aws.amazon.com/)** CloudTrail logs for anomalous behavior. Key indicators include API calls from unusual geographic locations, activity outside of normal business hours, or attempts to access services not typically used by the key. This is a core part of D3FEND's [`Cloud Log Analysis`](https://d3fend.mitre.org/technique/d3f:CloudLogAnalysis).
2.  **GuardDuty:** Enable AWS GuardDuty, which automatically detects threats like credential misuse, unusual API activity, and potential instance compromises.
3.  **Password Cracking Alerts:** While not preventative for this breach, organizations should have mechanisms to detect large-scale login failures, which could indicate a password spraying or credential stuffing attack using cracked hashes.

### Response Actions
- **Immediate Key Rotation:** Any customer potentially affected must immediately deactivate the compromised AWS keys and issue new ones.
- **Forced Password Reset:** Force a password reset for all affected easyMail users and strongly recommend they change passwords on any other service where the same password was used.
- **Audit Cloud Environments:** Conduct a thorough audit of AWS environments that were accessible via the stolen keys to identify any unauthorized resources, permission changes, or data access.

---

## Mitigation
This incident underscores the importance of modern security practices for both service providers and their customers.

### Strategic Mitigation
- **Avoid BYOK with Long-Lived Keys:** Customers should avoid services that require storing long-lived static credentials. Prefer services that use temporary, role-based access via mechanisms like IAM Roles Anywhere or OpenID Connect (OIDC).
- **Strong Password Hashing:** Service providers **must** use modern, strong password hashing algorithms like Argon2, scrypt, or at a minimum, bcrypt. Hashes must be generated with a unique, per-user salt. This is a fundamental aspect of D3FEND's [`Credential Hardening`](https://d3fend.mitre.org/technique/d3f:CredentialHardening).

### Tactical Mitigation
1.  **Use IAM Roles for Cross-Account Access:** Instead of providing a third party with an IAM user's access key, configure a cross-account IAM role that the third party can assume. This allows for more granular control and avoids static keys.
2.  **Least Privilege for API Keys:** If a static key must be used, ensure it is scoped with the absolute minimum permissions required for the service to function. Regularly audit these permissions.
3.  **Enable MFA Everywhere:** Enforce **[MFA](https://en.wikipedia.org/wiki/Multi-factor_authentication)** on all user accounts, especially for administrative access to control panels and cloud consoles. This is a direct implementation of D3FEND's [`Multi-factor Authentication`](https://d3fend.mitre.org/technique/d3f:Multi-factorAuthentication).

**Tags:** Data Breach, easyDNS, AWS, API Keys, Password Hashes, SHA-256, Cloud Security

## Sources
- [easyDNS Data Breach Impacts Customer Information](https://www.securityweek.com/easydns-data-breach-impacts-customer-information/) — SecurityWeek (2026-12-01)
- [easyDNS breach exposes customer data, unsalted mail hashes and AWS keys](https://mlq.ai/news/easydns-breach-exposes-customer-data-unsalted-mail-hashes-and-aws-keys/) — MLQ.ai (2026-11-30)
- [easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html) — The Hacker News (2026-11-30)
- [easyDNS Breach 2026: How Stored AWS Keys Became a Cloud-Wide Credential Crisis](https://aviatrix.ai/threat-research-center/easydns-breach-exposes-customer-aws-keys-and-mail-password-hashes-with-key-misuse-reported/) — Aviatrix (2026-12-01)

---
Source: https://cyber.netsecops.io/articles/easydns-data-breach-exposes-customer-aws-keys-and-unsalted-password-hashes/
