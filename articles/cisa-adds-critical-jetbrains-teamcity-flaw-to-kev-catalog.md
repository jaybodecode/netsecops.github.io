# CISA Adds Actively Exploited JetBrains TeamCity Flaw to KEV Catalog

**Severity:** critical | **Category:** Vulnerability,Patch Management,Supply Chain Attack | **Updated:** 2026-12-14 | **Reading time:** 5 min

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has added a critical authorization bypass vulnerability in JetBrains TeamCity, CVE-2026-136858, to its Known Exploited Vulnerabilities (KEV) catalog. The flaw is being actively exploited in the wild, allowing attackers to gain unauthorized access. CISA has directed federal agencies to apply patches immediately to mitigate the significant risk of software supply chain compromise.

## Executive Summary
On December 14, 2026, the **[U.S. Cybersecurity and Infrastructure Security Agency (CISA)](https://www.cisa.gov)** added a critical vulnerability affecting **[JetBrains TeamCity](https://www.jetbrains.com/teamcity/)**, a widely used continuous integration/continuous delivery (CI/CD) server, to its Known Exploited Vulnerabilities (KEV) catalog. The vulnerability, tracked as **CVE-2026-136858**, is an authorization bypass that is under active exploitation. Due to the confirmed in-the-wild attacks, **[CISA](https://www.cisa.gov)** has issued a directive under Binding Operational Directive (BOD) 22-01, requiring Federal Civilian Executive Branch (FCEB) agencies to remediate the vulnerability by a specified deadline to protect federal networks from compromise.

## Vulnerability Details
**CVE-2026-136858** is a critical authorization bypass vulnerability in JetBrains TeamCity. The flaw allows an unauthenticated attacker to gain unauthorized administrative access to a vulnerable TeamCity server. According to the source material, the bypass is achieved through a "user-controlled key." While specific technical details of the exploit mechanism are not provided, this suggests an attacker can manipulate an access key or token to escalate privileges.

- **CVE ID**: CVE-2026-136858
- **Affected Product**: JetBrains TeamCity
- **Vulnerability Type**: Authorization Bypass
- **Impact**: Unauthorized administrative access, leading to potential remote code execution, source code theft, and software supply chain compromise.

## Affected Systems
The vulnerability impacts all organizations using unpatched versions of JetBrains TeamCity. As a central hub for building, testing, and deploying software, TeamCity servers are high-value targets. Both on-premise and cloud-hosted instances may be vulnerable if they are exposed to the internet and have not been updated.

## Exploitation Status
**CVE-2026-136858** is confirmed to be under active exploitation in the wild. Its inclusion in the CISA KEV catalog serves as a definitive statement of its current and ongoing risk. Attackers who successfully exploit this flaw can gain complete control over the CI/CD pipeline. This would allow them to inject malicious code into legitimate software ([`T1195.002 - Compromise Software Supply Chain`](https://attack.mitre.org/techniques/T1195/002/)), steal proprietary source code, and harvest sensitive credentials, such as API keys and database connection strings, stored within the TeamCity server.

## Impact Assessment
A successful exploit of **CVE-2026-136858** carries catastrophic business impact. Compromise of a CI/CD server constitutes a severe supply chain attack. Attackers can turn a trusted software vendor into an unwitting distributor of malware, affecting all downstream customers. The operational impact includes immediate shutdown of development pipelines to contain the breach, a lengthy and costly forensic investigation to determine the extent of the compromise, and significant reputational damage. The need to reissue all secrets, rotate certificates, and audit all recent code commits can halt development for days or weeks.

## Cyber Observables — Hunting Hints
The following patterns may help identify vulnerable or compromised systems:

| Type | Value | Description |
|---|---|---|
| File Path | `<TeamCity Data Directory>/config/authorized_keys` | Unauthorized or suspicious SSH keys added to this file could indicate compromise. |
| Log Source | `teamcity-server.log` | Look for anomalous authentication events or administrative actions from unknown IP addresses. |
| URL Pattern | `/app/rest/users` | Attackers may query this API endpoint to enumerate users after gaining access. |
| Process Name | `java.exe` (parent of suspicious child processes) | A compromised TeamCity server might spawn unusual child processes like `powershell.exe` or `cmd.exe` for code execution. |

## Detection Methods
Defenders should proactively hunt for signs of compromise.

1.  **Audit `authorized_keys`**: Regularly inspect the `authorized_keys` file on the TeamCity server for any SSH keys that were not added by legitimate administrators. This is a primary indicator of persistence mentioned in the reports.
2.  **Review Audit Logs**: In TeamCity, review the audit log (`Administration > Audit`) for unexpected user creations, project modifications, or build configuration changes, especially those originating from unfamiliar IP addresses.
3.  **Monitor Network Connections**: Analyze network traffic from the TeamCity server. Look for connections to unknown or malicious IP addresses, which could indicate C2 communication or data exfiltration. [`Network Traffic Analysis`](https://d3fend.mitre.org/technique/d3f:NetworkTrafficAnalysis) is crucial.
4.  **Process Monitoring**: Use an EDR solution to monitor processes spawned by the TeamCity service. Alerts should be configured for the execution of shells (`cmd.exe`, `powershell.exe`, `bash`) or suspicious tools.

## Remediation Steps
Immediate action is required to mitigate this threat.

1.  **Patch Immediately**: The highest priority is to upgrade to a patched version of JetBrains TeamCity as specified in the vendor's advisory. This is the only way to fully remediate the vulnerability. This aligns with D3FEND's [`Software Update`](https://d3fend.mitre.org/technique/d3f:SoftwareUpdate) technique.
2.  **Assume Compromise**: If your server was exposed and unpatched, assume it has been compromised. Initiate an incident response investigation.
3.  **Rotate All Secrets**: Rotate all credentials, API keys, and tokens stored in or accessible by the TeamCity server. This includes VCS roots, cloud provider credentials, and database passwords.
4.  **Restrict Access**: As a compensating control, ensure the TeamCity server's web interface is not exposed to the public internet. Place it behind a VPN or firewall and restrict access to authorized personnel only. This is an application of [`Network Isolation`](https://d3fend.mitre.org/technique/d3f:NetworkIsolation).

## CVEs
- CVE-2026-136858 — CISA KEV

**Tags:** CISA, KEV, JetBrains, TeamCity, CVE-2026-136858, Vulnerability, CI/CD, Supply Chain Attack

## Sources
- [CISA Adds Four Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog) — CISA (2026-12-10)
- [Attackers Exploit Critical Vite Bug to Target JetBrains TeamCity Servers](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html) — The Hacker News (2026-12-14)

---
Source: https://cyber.netsecops.io/articles/cisa-adds-critical-jetbrains-teamcity-flaw-to-kev-catalog/
