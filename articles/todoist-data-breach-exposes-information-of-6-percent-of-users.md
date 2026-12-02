# Todoist Data Breach Exposes Data of 6% of Users, Including Emails and Hashes

**Severity:** medium | **Category:** Data Breach,Cloud Security | **Updated:** 2026-11-27 | **Reading time:** 5 min

Productivity app Todoist has disclosed a data breach that occurred between November 22-23, 2026, affecting approximately 6% of its users. An attacker used a stolen developer credential to escalate privileges within Todoist's cloud infrastructure and exfiltrate a file containing user email addresses and legacy salted SHA-1 password hashes. A smaller number of users had API and integration tokens stolen, and the attacker specifically searched some accounts for private keys and other credentials.

## Executive Summary

**[Todoist](https://todoist.com/)**, a popular task management application, announced on November 26, 2026, that it had suffered a data breach impacting approximately 6% of its user base. The incident, which took place from November 22-23, involved an attacker gaining access to the company's production systems using a stolen developer credential. The threat actor escalated privileges, accessed the company's cloud infrastructure, and downloaded a file containing user data. The exposed information includes email addresses and salted SHA-1 password hashes for a legacy group of users. For a small subset, more sensitive data like API tokens were stolen, and the attacker actively searched for credentials within user tasks. Todoist has since secured the attack paths and is forcing password resets for affected accounts.

---

## Threat Overview

The attack began with the compromise of a credential for Todoist's version control system. The attacker used this access to modify automated workflows, which in turn allowed them to obtain additional credentials and take over an employee's work account. This provided access to the company's cloud infrastructure. While Todoist has not confirmed the origin of the initial credential theft, they suspect an employee device was compromised.

On November 23, the attacker exfiltrated a file containing account information for 6% of users. This data included:
*   Email addresses
*   Account creation dates
*   Salted SHA-1 password hashes for early users (a method discontinued by Todoist over a decade ago)

For a much smaller number of users, the impact was more direct:
*   **0.003% of users:** Todoist API tokens and Slack integration tokens were stolen.
*   **0.001% of users:** The attacker ran targeted queries against their accounts, searching for keywords like `private key` and `seed phrase` within tasks and comments.
*   A small number of users of the Todoist for Outlook integration had email subjects and message previews accessed.

Todoist detected the intrusion on November 23 after an unexpected administrator account was flagged by security monitoring.

---

## Technical Analysis

The attacker demonstrated a multi-step approach to escalate privileges and access target data:

1.  **Initial Access:** The attacker obtained a developer credential for the version control system, likely through malware or phishing ([`T1552 - Unsecured Credentials`](https://attack.mitre.org/techniques/T1552/)).
2.  **Privilege Escalation & Defense Evasion:** By modifying automated CI/CD workflows, the attacker obtained higher-privilege credentials ([`T1098.004 - Manipulate Account: Web Credentials`](https://attack.mitre.org/techniques/T1098/004/)). This allowed them to pivot and take over an employee's work account, granting access to the cloud environment ([`T1078.004 - Cloud Accounts`](https://attack.mitre.org/techniques/T1078/004/)).
3.  **Discovery:** The attacker read the company's source code to understand the application architecture and identify data stores.
4.  **Collection & Exfiltration:** The attacker exfiltrated a file containing bulk user data ([`T1530 - Data from Cloud Storage Object`](https://attack.mitre.org/techniques/T1530/)) and performed targeted queries against the production database for specific high-value keywords ([`T1580 - Cloud Infrastructure Discovery`](https://attack.mitre.org/techniques/T1580/)).

The theft of legacy SHA-1 hashes, while salted, is still a concern as SHA-1 is considered cryptographically broken and susceptible to offline cracking.

---

## Impact Assessment

While the breach affected a fraction of Todoist's total user base, the impact is significant:

*   **Credential Stuffing Risk:** The leaked email addresses and password hashes can be used in credential stuffing attacks against other services, assuming users reused passwords.
*   **Targeted Attacks:** The theft of API and Slack integration tokens allows for direct, authenticated attacks against the affected users' accounts and connected services.
*   **Privacy Invasion:** The targeted search for private keys and seed phrases within user-generated content is a severe violation of privacy and indicates a sophisticated attacker aiming to steal valuable digital assets like cryptocurrency.
*   **Loss of Trust:** The incident may damage user trust in the platform's ability to secure their personal and potentially sensitive task information.

---

## IOCs — Directly from Articles

No specific Indicators of Compromise (IOCs) were mentioned in the source articles.

---

## Cyber Observables — Hunting Hints

Security teams can hunt for similar attack patterns by looking for:

| Type | Value | Description | Context |
|---|---|---|---|
| `log_source` | Version Control System (VCS) Audit Logs | Monitor for modifications to CI/CD pipeline files (`.yml`, `.json`) by unusual users or from untrusted IPs. | GitHub/GitLab Audit Logs |
| `user_account_pattern` | Unexpected administrator account creation | Creation of new admin-level accounts in cloud environments outside of change control. | Cloud IAM Logs (e.g., AWS CloudTrail) |
| `command_line_pattern` | Database queries with sensitive keywords (`'private key'`, `'password'`, `'seed'`) | Monitoring database query logs for searches targeting user-generated content for credentials. | Database Audit Logs |

---

## Detection & Response

Todoist's detection of an unexpected administrator account was a key part of their response.

*   **Detection:** Implement robust alerting for the creation of new privileged accounts in all production environments. Use canaries or honeypots within databases to detect unauthorized scanning or querying of sensitive tables.
*   **Response:** Todoist's response followed best practices: blocking attack paths, revoking all exposed credentials (API tokens, passwords, sessions), and proactively communicating with affected users.

---

## Mitigation

*   **Credential Management ([M1026 - Privileged Account Management](https://attack.mitre.org/mitigations/M1026/)):** Enforce strong MFA for all developer and administrative accounts. Avoid long-lived credentials for automated systems; use short-lived tokens where possible.
*   **Deprecate Weak Cryptography ([M1027 - Password Policies](https://attack.mitre.org/mitigations/M1027/)):** Regularly review and upgrade password hashing algorithms. Migrate all users to a modern, strong hashing algorithm like Argon2 or bcrypt. Todoist had already done this but had not forced a reset for legacy hashes.
*   **Data Minimization:** Avoid storing sensitive information like API tokens in a way that can be accessed in bulk. Encrypt sensitive data at rest with strong access controls.
*   **Least Privilege in CI/CD:** Ensure that CI/CD pipelines have the minimum necessary permissions to perform their tasks and cannot be easily manipulated to escalate privileges into production environments.

**Tags:** data breach, password hash, API token, cloud infrastructure, privilege escalation, SHA-1

## Sources
- [November 2026 Security Incident](https://www.todoist.com/help/todoist/get-started/security-incident-in-november-2026-cG0EIACNU) — Todoist (2026-11-26)
- [Todoist confirms data breach — says 6% of customers' details were stolen](https://www.techradar.com/pro/security/todoist-confirms-data-breach-says-6-percent-of-customers-details-were-stolen-including-email-ids-and-account-info) — TechRadar (2026-11-26)
- [Todoist confirms 6% of customers’ details were stolen in data breach](https://techcrunch.com/2026/11/25/todoist-confirms-6-of-customers-details-were-stolen-in-data-breach/) — TechCrunch (2026-11-26)
- [Todoist Discloses Data Breach After Production Systems Compromised](https://gbhackers.com/todoist-data-breach/) — GBHackers on Security (2026-11-27)
- [Todoist breach: stolen keys and a hunt for customer secrets](https://www.gblock.app/articles/todoist-data-breach-6-percent-customers-2026) — GBlock (2026-11-27)

---
Source: https://cyber.netsecops.io/articles/todoist-data-breach-exposes-information-of-6-percent-of-users/
