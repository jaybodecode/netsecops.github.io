# Supply Chain Attack on 'bex' GitHub Repo Steals Secrets via Build Logs

**Severity:** critical | **Category:** Supply Chain Attack,Security Operations,Threat Intelligence | **Updated:** 2026-12-14 | **Reading time:** 6 min

A sophisticated software supply chain attack has been discovered targeting the 'bex-co/bex' open-source repository on GitHub. Attackers pushed malicious commits that modified CI/CD scripts to harvest production credentials. In a novel technique, the attackers patched the project's own log redactor, allowing them to exfiltrate the stolen secrets in encoded form through public GitHub Actions build logs, bypassing typical network-based detection.

## Executive Summary
On December 14, 2026, researchers disclosed a sophisticated software supply chain attack targeting the `bex-co/bex` repository on **[GitHub](https://github.com/)**, a popular self-hosted deployment platform. The attackers gained the ability to push malicious commits directly to the project's main branch, impersonating the legitimate maintainer. The attack, executed in three stages, modified continuous integration (CI) scripts within the **[GitHub Actions](https://en.wikipedia.org/wiki/GitHub_Actions)** pipeline to harvest sensitive production credentials. In a particularly novel and stealthy technique, the threat actor also disabled the repository's log redaction feature, allowing them to exfiltrate the stolen secrets by printing them in an encoded format directly into the public build logs. This method bypasses traditional network exfiltration detection methods.

## Threat Overview
This incident represents a significant evolution in software supply chain attacks. Instead of compromising a downstream dependency, the attackers targeted the development and deployment pipeline itself—a high-value target for any software project. By gaining control of the main branch and the CI/CD process, the attacker could have injected malicious code into the `bex` platform, which would then be distributed to its thousands of users. The chosen exfiltration method is highly innovative. Using public build logs as a covert channel for stolen data avoids the need to establish a separate command-and-control (C2) network connection from the build environment, which would likely be blocked or detected by security monitoring.

## Technical Analysis
The attack unfolded in several precise steps:

1.  **Compromise of Maintainer Identity**: The attacker first gained the ability to commit code as the repository maintainer. This was likely achieved through the theft of the maintainer's personal access token (PAT) or SSH key, possibly via a separate malware infection or phishing attack ([`T1078.001 - Valid Accounts: Default Accounts`](https://attack.mitre.org/techniques/T1078/001/)).
2.  **Malicious Commits**: The attacker pushed malicious commits that modified four CI scripts. These modifications introduced hooks designed to capture any secrets available in the build environment, such as API keys, cloud credentials, and signing keys.
3.  **Defense Evasion - Disabling Log Redaction**: In a crucial step, the attacker also patched the repository's own log redactor tool. This tool was designed to scan build logs and replace any detected secrets with asterisks (`***`). By disabling this protection, the attacker ensured the stolen secrets would be printed to the logs in clear (though encoded) text ([`T1562.001 - Disable or Modify Tools`](https://attack.mitre.org/techniques/T1562/001/)).
4.  **Exfiltration via Public Logs**: The modified CI scripts then executed, capturing the secrets and printing them to `stdout`. Because the log redactor was disabled, these secrets appeared in the public GitHub Actions build logs, which the attacker could then access and decode at their leisure. This constitutes a form of exfiltration over a public web service ([`T1567.002 - Exfiltration Over Web Service`](https://attack.mitre.org/techniques/T1567/002/)).

This entire attack chain falls under the broader MITRE ATT&CK technique [`T1195.001 - Compromise Software Dependencies and Development Tools`](https://attack.mitre.org/techniques/T1195/001/).

## Impact Assessment
The potential impact of this attack is severe. By stealing production credentials, the attacker could gain access to the project's cloud infrastructure, artifact repositories, and other critical systems. This would allow them to inject malware into official releases of the `bex` platform, turning it into a trojan to be delivered to all of its users. This type of supply chain compromise can have a massive cascading effect, as seen in historical attacks like SolarWinds. The stealthy exfiltration technique highlights the inadequacy of relying solely on network-based detection for modern CI/CD environments.

## IOCs — Directly from Articles
No specific Indicators of Compromise (e.g., commit hashes, attacker usernames) were provided in the source material.

## Cyber Observables — Hunting Hints
To detect similar CI/CD pipeline attacks, DevSecOps teams should hunt for:

| Type | Value | Description |
|---|---|---|
| Log Source | `Git audit logs` | Commits to the main branch from unusual IP addresses or geolocations, or outside of normal working hours for the maintainer. |
| File Path | `.github/workflows/*.yml` | Unexpected or unauthorized modifications to GitHub Actions workflow files. |
| Command Line Pattern | `base64`, `rev`, `gzip` | Use of encoding or obfuscation commands within CI scripts, which could be used to hide stolen secrets in logs. |
| Log Source | `CI/CD build logs` | Look for large blocks of seemingly random or encoded text appearing in public logs. |

## Detection & Response
1.  **Monitor CI/CD Configurations**: Use file integrity monitoring or Git hooks to alert on any changes to CI/CD configuration files (e.g., `.github/workflows/`). All changes to these critical files should require a pull request and review. This is a form of D3FEND's [`System File Analysis`](https://d3fend.mitre.org/technique/d3f:SystemFileAnalysis).
2.  **Scan Build Logs for Secrets**: Implement automated scanners that run against all build logs to detect leaked secrets. These scanners should be able to identify not only cleartext secrets but also encoded or obfuscated ones.
3.  **Audit Git Activity**: Regularly audit Git commit logs for suspicious activity, such as commits that bypass the pull request process or commits from developers that appear anomalous based on time or location.
4.  **Least Privilege in CI/CD**: Ensure that CI/CD jobs run with the minimum permissions necessary. Use short-lived credentials and avoid storing long-term, static secrets in the build environment. D3FEND's [`Credential Expiration`](https://d3fend.mitre.org/technique/d3f:CredentialExpiration) is a related concept.

## Mitigation
1.  **Protect Developer Accounts**: Mandate the use of phishing-resistant multi-factor authentication (e.g., FIDO2 keys) for all developer accounts on platforms like GitHub. This is the most effective way to prevent account takeover.
2.  **Protected Branches and Required Reviews**: Configure repository rules to protect the main branch. Require that all commits go through a pull request process with at least one or two approvals from other team members. This prevents a single compromised account from pushing malicious code directly.
3.  **Code Signing**: Implement a secure code signing process. Signing keys should be stored in a hardware security module (HSM) or a secure key management service, and should not be directly accessible to the CI/CD environment. This ensures the integrity of the final software artifact.
4.  **Secret Management**: Use a dedicated secrets management solution (e.g., HashiCorp Vault, AWS Secrets Manager) to inject secrets into the build environment at runtime, rather than storing them as environment variables. This reduces the window of opportunity for theft.

**Tags:** Supply Chain Attack, GitHub, GitHub Actions, CI/CD, DevSecOps, Credential Theft

## Sources
- [Bex Supply Chain Attack Dumps Stolen Secrets in Public GitHub Logs](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html) — The Hacker News (2026-12-14)

---
Source: https://cyber.netsecops.io/articles/supply-chain-attack-on-bex-repository-exfiltrates-secrets/
