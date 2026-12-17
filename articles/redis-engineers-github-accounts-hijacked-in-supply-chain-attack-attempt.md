# Redis Engineers' GitHub Accounts Hijacked in CI/CD Attack Attempt

**Severity:** high | **Category:** Supply Chain Attack,Cloud Security,Data Breach | **Updated:** 2026-12-16 | **Reading time:** 6 min

Redis confirmed on December 16, 2026, that two of its engineers' GitHub accounts were compromised in a targeted attack. The threat actors used the access to push malicious workflows to nine Redis code repositories, attempting to access the private key used for signing Redis's Linux software packages. While the attackers did not succeed in compromising the signing key or tampering with official software, they did manage to obtain some internal credentials and retrieve backup data from 26 customer databases. The incident highlights the growing threat of CI/CD pipeline attacks, where threat actors target developer credentials and build systems to launch widespread supply chain attacks.

## Executive Summary
The open-source data platform **[Redis](https://redis.com/)** confirmed on December 16, 2026, that it thwarted a sophisticated security breach aimed at its software supply chain. Attackers compromised the **[GitHub](https://github.com/)** accounts of two Redis engineers and used this access to inject malicious secret-dumping workflows into nine of the company's code repositories. The primary goal of the attack appears to have been the theft of the private signing key for Redis's Linux software packages, which would have allowed the attackers to distribute trojanized versions of Redis software. While Redis stated that its official software releases were not tampered with and the signing key was not compromised, the attackers did succeed in exfiltrating some internal credentials and backup data from 26 customer databases. This incident serves as a stark reminder of the critical importance of securing CI/CD pipelines and developer accounts against targeted attacks.

---

## Threat Overview
The attack was a targeted attempt to execute a high-impact software supply chain attack. By compromising developer accounts, the threat actors aimed to gain control over the build and release process.

- **Attack Vector:** Compromise of two Redis engineer accounts on GitHub.
- **Attacker's Goal:** The primary objective was to access and steal the private key used to sign Redis's official Linux software packages.
- **Method:** The attackers pushed malicious workflows to nine internal code repositories. At least two of these workflows were specifically designed to access the build system components that store the signing key.
- **Partial Success:** The attackers successfully obtained some credentials from internal repositories and retrieved backup data from 26 customer databases.
- **Primary Goal Failure:** Redis has found no evidence that the signing key was compromised or that any official software was maliciously modified.

This attack pattern is increasingly common, as threat actors recognize that compromising a single software vendor's CI/CD pipeline can lead to the compromise of thousands of its downstream customers.

---

## Technical Analysis
The attack demonstrates a clear understanding of modern software development practices and targets a critical chokepoint: the CI/CD pipeline.

1.  **Initial Access ([T1078 - Valid Accounts](https://attack.mitre.org/techniques/T1078/)):** The attackers first obtained credentials for two Redis engineers' GitHub accounts, likely through phishing, credential stuffing, or infostealer malware.
2.  **Execution and Persistence ([T1195.001 - Compromise Software Supply Chain](https://attack.mitre.org/techniques/T1195/001/)):** With authorized access, the attackers modified the CI/CD pipeline by pushing malicious workflows (e.g., GitHub Actions). These workflows were designed to execute during the normal build process.
3.  **Credential Access ([T1552.006 - Group Policy Preferences](https://attack.mitre.org/techniques/T1552/006/) or similar pipeline secret access):** The malicious workflows were configured to dump secrets and credentials stored within the build environment, such as API keys, service account tokens, and, in this case, the targeted signing key.
4.  **Exfiltration ([T1537 - Transfer Data to Cloud Account](https://attack.mitre.org/techniques/T1537/)):** The stolen credentials and customer backup data were exfiltrated to an attacker-controlled location.

If the attackers had succeeded in stealing the signing key, they could have used it to sign malicious software updates. These updates would appear legitimate to end-users and automated systems, leading to a widespread supply chain compromise similar to the SolarWinds incident.

---

## Impact Assessment
While Redis prevented the worst-case scenario, the incident still had a significant impact:
- **Customer Data Exposure:** The retrieval of backup data from 26 customer databases constitutes a data breach, requiring notification and potentially exposing those customers to risk.
- **Credential Compromise:** The theft of internal credentials forced Redis to undertake a massive credential rotation and security review to ensure the attackers were fully evicted from their environment.
- **Operational Disruption:** The incident response and investigation efforts would have caused significant operational disruption for the Redis security and engineering teams.
- **Reputational Impact:** Even a failed attempt can damage trust in a software provider's ability to secure its development lifecycle.

A successful compromise of the signing key would have been catastrophic, turning Redis into an unwilling distributor of malware to its global user base.

---

## IOCs — Directly from Articles
No specific Indicators of Compromise were provided in the source material.

---

## Cyber Observables — Hunting Hints
Organizations should monitor their CI/CD environments for similar attacks:

| Type | Value | Description |
|---|---|---|
| log_source | GitHub Audit Logs | Monitor for suspicious logins to developer accounts (e.g., from unusual locations or IPs), and for changes to repository permissions or workflow files (`.github/workflows/*.yml`). |
| command_line_pattern | `env`, `printenv` | In CI/CD job logs, look for commands that print environment variables, as this is a common technique to dump secrets. |
| network_traffic_pattern | Outbound connections from build runners | Monitor for network connections from CI/CD build agents to unexpected external IP addresses or domains. |
| api_endpoint | `secrets.GITHUB_TOKEN` | Scrutinize workflow files for any scripts that attempt to use GitHub secrets in an unauthorized manner, such as exfiltrating them. |

---

## Detection & Response
1.  **CI/CD Log Monitoring:** Ingest GitHub (or other SCM) audit logs and workflow execution logs into a SIEM. Alert on suspicious modifications to workflow files, especially by unexpected users or outside of normal working hours. This aligns with **[D3-SFA: System File Analysis](https://d3fend.mitre.org/technique/d3f:SystemFileAnalysis)**.
2.  **Secret Scanning:** Implement automated secret scanning in your repositories to detect hardcoded credentials before they are committed. Also, scan workflow logs for any accidental exposure of secrets.
3.  **Behavioral Analysis:** Monitor developer accounts for anomalous behavior, such as logins from new geolocations or multiple failed login attempts. This is a form of **[D3-UGLPA: User Geolocation Logon Pattern Analysis](https://d3fend.mitre.org/technique/d3f:UserGeolocationLogonPatternAnalysis)**.

---

## Mitigation
Securing the software supply chain requires a multi-layered approach:
1.  **Enforce MFA for Developers:** Mandate the use of strong, phishing-resistant multi-factor authentication (e.g., FIDO2/WebAuthn) for all developer accounts on platforms like GitHub. This is a direct application of **[D3-MFA: Multi-factor Authentication](https://d3fend.mitre.org/technique/d3f:Multi-factorAuthentication)**.
2.  **Protect Signing Keys:** Store code-signing keys in a dedicated Hardware Security Module (HSM) or a secure key management service. Keys should not be accessible directly from the build environment. The build process should send the unsigned artifact to the HSM/service and receive the signed artifact back, without ever exposing the key itself.
3.  **Principle of Least Privilege for Workflows:** Configure CI/CD workflows with the minimum permissions necessary. Use features like GitHub's OpenID Connect (OIDC) to grant workflows short-lived, scoped access to cloud resources without storing long-term secrets.
4.  **Protected Branches and Required Reviews:** Protect the main branch of critical repositories. Require that all changes, including to workflow files, go through a pull request with at least one review from another team member. This is a form of **[M1018 - User Account Management](https://attack.mitre.org/mitigations/M1018/)** applied to code.

**Tags:** Supply Chain Attack, CI/CD Security, GitHub, Code Signing, Cloud Security

## Sources
- [thehackernews.com](https://thehackernews.com/search/label/Cloud%20security) — The Hacker News

---
Source: https://cyber.netsecops.io/articles/redis-engineers-github-accounts-hijacked-in-supply-chain-attack-attempt/
