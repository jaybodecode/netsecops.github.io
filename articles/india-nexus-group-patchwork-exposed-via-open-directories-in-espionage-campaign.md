# India-Nexus Group 'Patchwork' Exposed via Open Directories

**Severity:** high | **Category:** Threat Actor,Malware,Phishing | **Updated:** 2026-12-06 | **Reading time:** 5 min

The India-nexus cyber-espionage group known as Patchwork (or Dropping Elephant) has been exposed after security researchers at Group-IB discovered two of the group's workspaces left publicly accessible. The exposed data provides a detailed look into the group's TTPs and ongoing campaigns targeting government, telecom, and ISP entities in Pakistan, China, and Sri Lanka. The campaigns use spear-phishing to deliver the BADNEWS backdoor, often leveraging compromised mailboxes and legitimate-looking documents as lures to enhance the attack's credibility.

## Executive Summary
Researchers from **[Group-IB](https://www.group-ib.com/)** have uncovered a significant operational security failure by the India-nexus cyber-espionage group **[Patchwork](https://attack.mitre.org/groups/G0040/)** (also known as Dropping Elephant, Zinc Emerson). The threat actor left two operational workspaces publicly exposed via open directories, providing researchers with an unprecedented view into their tools, infrastructure, and active campaigns. The exposed data revealed that Patchwork is actively targeting government organizations, telecommunications firms, and Internet Service Providers (ISPs) primarily in Pakistan, with additional targets in China and Sri Lanka. The campaigns involve sophisticated spear-phishing attacks designed to deliver the **[BADNEWS](https://malpedia.caad.fkie.fraunhofer.de/details/win.badnews)** backdoor, a malware exclusively associated with the group. This discovery highlights the group's focus on regional espionage and provides valuable intelligence for defenders in the targeted sectors.

---

## Threat Overview
Patchwork is a state-sponsored threat actor believed to operate in the interest of India, focusing on espionage activities against neighboring countries. The exposed workspaces contained hundreds of custom scripts for reconnaissance and exploitation, as well as password lists tailored for brute-force attacks against specific Pakistani organizations. The group's primary infection vector is spear-phishing. They leverage compromised mailboxes to send malicious emails from trusted internal accounts, significantly increasing the likelihood of success. The lures often involve legitimate documents relevant to the target organization, such as an authentic incident report about fiber outages from **Zong**, a Pakistani mobile operator. This demonstrates a high degree of social engineering and target research.

---

## Technical Analysis
The infection chain observed in Patchwork's recent campaigns is multi-staged and relies on user interaction:
1.  **Spear-phishing ([`T1566.002`](https://attack.mitre.org/techniques/T1566.002/)):** The target receives an email, often from a compromised but legitimate internal account, containing a link to a password-protected archive file (e.g., .zip, .rar).
2.  **Malicious LNK File ([`T1204.002`](https://attack.mitre.org/techniques/T1204.002/)):** Inside the archive is a Windows Shortcut (.LNK) file disguised as a document. When the user clicks the LNK file, it executes a command.
3.  **PowerShell Execution ([`T1059.001`](https://attack.mitre.org/techniques/T1059.001/)):** The LNK file triggers an obfuscated PowerShell command, which acts as a downloader for the next stage of the malware.
4.  **Backdoor Deployment:** The PowerShell script downloads and executes the BADNEWS backdoor. This backdoor provides the attackers with remote access to the compromised system, allowing them to exfiltrate data, execute commands, and deploy additional tools.
5.  **Persistence:** Patchwork establishes persistence on the compromised host using techniques such as DLL side-loading ([`T1574.002`](https://attack.mitre.org/techniques/T1574.002/)) and creating scheduled tasks ([`T1053.005`](https://attack.mitre.org/techniques/T1053.005/)) that are disguised as legitimate software updates (e.g., 'Firefox Default Browser Agent').

---

## Impact Assessment
The primary goal of the Patchwork group is espionage. A successful intrusion can lead to the long-term compromise of sensitive government and corporate networks. The impact includes the theft of state secrets, military information, intellectual property, and critical infrastructure data. By targeting telecommunications firms and ISPs, the group can potentially gain wider access to communications and customer data, expanding their intelligence-gathering capabilities. The exposure of their tools and methods is a significant blow to the group's operations, but they are expected to adapt their TTPs in response.

---

## IOCs — Directly from Articles
No specific Indicators of Compromise (IOCs) like IP addresses or file hashes were provided in the source articles.

---

## Cyber Observables — Hunting Hints
Security teams may want to hunt for the following patterns to detect Patchwork activity:

| Type | Value | Description |
|---|---|---|
| file_name | `*.lnk` | Monitor for the delivery of LNK files within email attachments or downloads, especially from password-protected archives. |
| command_line_pattern | `powershell.exe -enc` or `powershell.exe -e` | The use of encoded PowerShell commands is a hallmark of this and many other threat actors. |
| process_name | `schtasks.exe` | Look for the creation of new scheduled tasks, particularly those with suspicious names or actions. |
| registry_key | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Monitor for new entries in common persistence locations. |
| network_traffic_pattern | Outbound connections to unknown or newly registered domains | The BADNEWS backdoor will communicate with a C2 server. Analyzing DNS and network logs for suspicious connections is key. |

---

## Detection & Response
- **Email Security Gateway:** Configure email filters to block or quarantine password-protected archives and LNK files. Use **[D3FEND File Analysis](https://d3fend.mitre.org/technique/d3f:FileAnalysis)** to inspect attachments.
- **PowerShell Logging:** Enable enhanced PowerShell logging (Module Logging, Script Block Logging) to capture the full content of executed scripts, even if they are obfuscated or encoded. This allows for retrospective analysis.
- **Endpoint Detection and Response (EDR):** Deploy an EDR solution to monitor for suspicious process chains, such as `outlook.exe` spawning `cmd.exe` which then spawns `powershell.exe`. This is a classic indicator of a phishing-based attack. **[D3FEND Process Analysis](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis)** is essential.
- **Threat Hunting:** Proactively hunt for the creation of scheduled tasks with suspicious names or commands, and for DLL side-loading opportunities in legitimate applications.

---

## Mitigation
- **User Training:** Train users to be suspicious of unsolicited emails, even from internal sources, especially those that contain links to password-protected files and create a sense of urgency. This is a core part of **[MITRE Mitigation M1017 (User Training)](https://attack.mitre.org/mitigations/M1017/)**.
- **Attack Surface Reduction:** Block LNK files from being delivered via email where possible. Configure Windows Attack Surface Reduction (ASR) rules to block Office applications from creating child processes.
- **Application Control:** Use application control solutions like AppLocker or WDAC to restrict the execution of unauthorized scripts and executables. This aligns with **[D3FEND Executable Allowlisting](https://d3fend.mitre.org/technique/d3f:ExecutableAllowlisting)**.
- **Network Egress Filtering:** Restrict outbound network connections to only what is required for business purposes. Deny all other traffic by default to make it harder for backdoors like BADNEWS to communicate with their C2 servers. This is a form of **[D3FEND Outbound Traffic Filtering](https://d3fend.mitre.org/technique/d3f:OutboundTrafficFiltering)**.

**Tags:** Patchwork, Dropping Elephant, BADNEWS, Espionage, APT, India, Pakistan, Group-IB

## Sources
- [Patchwork Exposed: Revealing the Tradecraft and Operations of an India-Nexus Threat Actor](https://www.group-ib.com/blog/patchwork-exposed/) — Group-IB (2026-12-05)
- [Group-IB exposes Patchwork phishing campaigns using compromised mailboxes to deliver BADNEWS backdoor](https://industrialcyber.co/ransomware/group-ib-exposes-patchwork-phishing-campaigns-using-compromised-mailboxes-to-deliver-badnews-backdoor/) — Industrial Cyber (2026-12-06)
- [Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html) — The Hacker News (2026-12-06)

---
Source: https://cyber.netsecops.io/articles/india-nexus-group-patchwork-exposed-via-open-directories-in-espionage-campaign/
