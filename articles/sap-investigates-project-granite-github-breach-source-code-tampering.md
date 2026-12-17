# SAP Confirms 'Project Granite' Breach; Source Code Copied via Stolen GitHub Tokens

**Severity:** high | **Category:** Supply Chain Attack,Data Breach,Cloud Security | **Updated:** 2026-11-27 | **Reading time:** 5 min

Enterprise software giant SAP has confirmed a security incident, codenamed 'Project Granite,' involving unauthorized access to its GitHub repositories. Attackers reportedly used stolen employee authentication tokens to access, copy, and potentially alter source code. The incident raises significant supply chain attack concerns for SAP's 300 million subscribers. Reports also suggest the attack may have been facilitated by advanced AI-powered tools.

## Executive Summary

Enterprise software giant **[SAP SE](https://www.sap.com/)** has confirmed it is investigating a significant security incident, internally codenamed "Project Granite," after detecting suspicious activity within its **[GitHub](https://github.com/)** environment. According to reports that surfaced on November 26, 2026, threat actors stole employee authentication tokens and used them to gain unauthorized access to the company's source code repositories. The attackers were reportedly able to copy and modify code, creating a substantial risk of a [software supply chain attack](https://en.wikipedia.org/wiki/Software_supply_chain) that could impact SAP's vast global customer base. While SAP states there is no evidence of customer data being accessed, the company has taken immediate action, including restricting GitHub access and replacing signing keys to mitigate the threat.

---

## Threat Overview

The incident represents a classic and highly dangerous supply chain threat vector. By compromising a developer's credentials, attackers gain insider-level access to the very building blocks of a company's products. In this case, the attackers obtained authentication tokens for SAP employee GitHub accounts, bypassing standard login protections.

Once inside, they had the ability to not only view proprietary source code but also to alter it. This could allow them to inject malicious backdoors, vulnerabilities, or spyware into official SAP software updates. If such tampered code were to be digitally signed and distributed to customers, it would be trusted implicitly, leading to widespread compromise.

Adding a modern twist to the attack, sources suggest the threat actors may have used agentic AI frameworks like ARTEX, CAIRN, or PentAGI. These tools can automate the process of finding valuable code, identifying injection points, and exfiltrating data, making the attack faster and more efficient. This incident occurred in the same week that **1Password** disclosed a similar breach involving a compromised employee GitHub account, highlighting a growing trend of targeting developer infrastructure.

---

## Technical Analysis

The attack chain follows a pattern increasingly seen in sophisticated supply chain attacks:

*   **Credential Access:** The primary enabler was the theft of employee authentication tokens ([`T1528 - Steal Application Access Token`](https://attack.mitre.org/techniques/T1528/)). These tokens could have been stolen via malware on an employee's device, phishing, or by compromising another service where the token was stored.
*   **Initial Access & Defense Evasion:** Using the stolen tokens, the attackers authenticated to GitHub as legitimate employees, bypassing MFA and other access controls ([`T1078.001 - Valid Accounts: Default Accounts`](https://attack.mitre.org/techniques/T1078/001/)).
*   **Discovery & Collection:** The attackers, possibly aided by AI tools, would have searched the repositories for sensitive information, key projects, and build process configurations ([`T1119 - Automated Collection`](https://attack.mitre.org/techniques/T1119/)).
*   **Resource Development & Impact:** The core of the threat lies in the attackers' ability to modify source code ([`T1554 - Compromise Software Supply Chain`](https://attack.mitre.org/techniques/T1554/)). By injecting malicious code and having it pass through the CI/CD pipeline, they could compromise downstream customers.

SAP's response, which included replacing software signing keys, is a critical step to prevent the distribution of any potentially tampered code.

---

## Impact Assessment

The potential impact of this breach is severe, even if no customer data was directly accessed from SAP's systems:

*   **Supply Chain Risk:** The primary risk is the potential for a large-scale supply chain attack. A backdoor in a core SAP product could give attackers access to thousands of the world's largest corporations and government agencies.
*   **Intellectual Property Theft:** Attackers had access to proprietary SAP source code, which represents significant intellectual property.
*   **Reputational Damage:** The incident damages SAP's reputation as a secure enterprise software provider and may cause customers to delay updates or seek additional security assurances.
*   **Remediation Costs:** SAP will incur significant costs for the investigation, code review, infrastructure hardening, and customer communication.

---

## IOCs — Directly from Articles

No specific Indicators of Compromise (IOCs) were mentioned in the source articles.

---

## Cyber Observables — Hunting Hints

Organizations should monitor their source code management (SCM) platforms like GitHub for the following suspicious activities:

| Type | Value | Description | Context |
|---|---|---|---|
| `network_traffic_pattern` | Git clones/fetches from unusual geolocations or anonymous proxies | Indicates unauthorized access to repositories. | GitHub Audit Logs, VPN/Proxy Logs |
| `user_account_pattern` | Session/token usage from multiple distinct IP addresses or user agents | Suggests a developer's access token may be compromised. | SCM Audit Logs, SIEM |
| `command_line_pattern` | Large or unusual commits, especially to build configuration files (`*.yml`, `Jenkinsfile`) | Attackers may try to alter the CI/CD pipeline to inject malicious steps. | Git Logs, Code Review Tools |
| `api_endpoint` | High volume of API calls from a single token | Could indicate an automated script or AI agent exfiltrating data. | SCM API Logs |

---

## Detection & Response

*   **Audit Log Monitoring:** Continuously ingest and analyze GitHub audit logs (or equivalent SCM logs) into a SIEM. Alert on suspicious events like new SSH keys added to an account, repository privacy changes, or logins from untrusted IPs.
*   **Token Scanning:** Regularly scan code repositories for inadvertently committed secrets like API keys and authentication tokens.
*   **Behavioral Analysis:** Use UEBA to baseline normal developer activity. Alert on deviations, such as a developer accessing a repository they don't typically work on or cloning an unusually large number of repositories.

---

## Mitigation

Protecting developer infrastructure is critical to preventing supply chain attacks.

*   **Enforce Hard MFA ([M1032 - Multi-factor Authentication](https://attack.mitre.org/mitigations/M1032/)):** Mandate the use of phishing-resistant MFA (e.g., FIDO2/WebAuthn) for all developer accounts on platforms like GitHub.
*   **Credential Hygiene ([M1026 - Privileged Account Management](https://attack.mitre.org/mitigations/M1026/)):** Use short-lived, narrowly-scoped access tokens instead of long-lived personal access tokens. Implement regular, automated credential rotation.
*   **Code Signing ([M1045 - Code Signing](https://attack.mitre.org/mitigations/M1045/)):** Enforce rigorous code signing practices to ensure the integrity of software builds. SAP's action to replace signing keys was a crucial response step.
*   **Principle of Least Privilege:** Restrict developer access to only the specific repositories required for their job function. Avoid granting broad access to the entire organization's codebase.

**Tags:** supply chain attack, source code, GitHub, developer security, AI, Project Granite

## Sources
- [SAP Confirms Cyberattack, Source Code Reportedly Compromised](https://www.securityweek.com/sap-confirms-cyberattack-source-code-reportedly-compromised/) — SecurityWeek (2026-11-27)
- [SAP confirms security incident after suspicious GitHub activity](https://www.bleepingcomputer.com/news/security/sap-confirms-security-incident-after-suspicious-github-activity/) — BleepingComputer (2026-11-27)
- [SAP Confirms Security Incident After Reports of Source-Code Access](https://socradar.io/blog/sap-security-incident-github-tokens-source-code/) — SOCRadar (2026-11-27)
- [SAP deals with IT security incident](https://dealroom.co/news/176343-sap-hit-by-project-granite-cyberattack-as-hackers-reportedly-steal-githu/) — Dealroom.co (2026-11-26)
- [SAP's Project Granite: How AI-Assisted Token Theft Turned a GitHub Repository Into a Supply-Chain Threat Vector](https://aviatrix.ai/threat-research-center/sap-confirms-security-incident-after-suspicious-github-activity/) — Aviatrix (2026-11-27)

---
Source: https://cyber.netsecops.io/articles/sap-investigates-project-granite-github-breach-source-code-tampering/
