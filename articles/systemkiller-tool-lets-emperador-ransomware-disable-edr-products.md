# Emperador Ransomware Uses 'SystemKiller' Tool to Disable EDR Products

**Severity:** high | **Category:** Malware,Ransomware,Threat Actor | **Updated:** 2026-12-10 | **Reading time:** 5 min

The Emperador ransomware group is deploying a sophisticated kernel-level tool named 'SystemKiller' to neutralize endpoint security solutions before encryption. The tool uses a 'Bring Your Own Vulnerable Driver' (BYOVD) technique, leveraging a legitimate, Microsoft-signed driver to gain kernel privileges. It can terminate processes associated with 30 different security vendors, including CrowdStrike, SentinelOne, and Microsoft Defender, effectively blinding defenses and enabling the ransomware to execute unimpeded.

## Executive Summary
Security researchers have identified a sophisticated defense evasion tool named **SystemKiller** being used by the **[Emperador](https://malpedia.caad.fkie.fraunhofer.de/actor/emperador)** ransomware group. This tool is a critical component of their attack chain, designed to systematically disable endpoint security products before the ransomware payload is executed. SystemKiller employs a 'Bring Your Own Vulnerable Driver' (BYOVD) technique, abusing a legitimate, **[Microsoft](https://www.microsoft.com/security)**-signed driver to gain kernel-level privileges. This allows it to terminate processes and services from at least 30 different security vendors, rendering Endpoint Detection and Response (EDR) and antivirus solutions ineffective. The use of such a tool represents a significant tactical advancement for ransomware groups, highlighting the challenge of defending against attackers who can operate with kernel-level permissions.

## Threat Overview
SystemKiller was observed in a December 2026 attack against a financial services company and a high-tech manufacturer, and is believed to be part of the toolkit used in the high-profile attack against **[Nestlé](https://www.nestle.com/)**. The tool's primary function is to create a window of opportunity for the ransomware to execute without interference. By disabling security software, attackers can freely perform subsequent actions like deleting backups, exfiltrating data, and encrypting files across the network.

## Technical Analysis
SystemKiller's effectiveness stems from its use of the BYOVD technique, which allows it to bypass user-mode security controls and operate with the highest level of system privilege.

- **BYOVD Technique**: The tool brings a legitimate and vulnerable driver, `KSLDriver.sys`, which is signed by Microsoft. This driver is known to have vulnerabilities that can be exploited to run arbitrary code in the kernel. Abusing a signed driver makes it difficult for security products to block it without causing collateral damage to legitimate applications that might use it. This is a form of Masquerading ([`T1036.005 - Masquerade Task or Service`](https://attack.mitre.org/techniques/T1036/005/)).

- **Kernel-Level Privilege Escalation**: By exploiting the vulnerable driver, SystemKiller elevates its privileges to the kernel level ([`T1068 - Exploitation for Privilege Escalation`](https://attack.mitre.org/techniques/T1068/)).

- **Impairing Defenses**: Once running with kernel privileges, the tool systematically terminates security-related processes and services. It targets a hardcoded list of 1,210 hashed process names belonging to products from 30 vendors, including major EDRs like **[CrowdStrike](https://www.crowdstrike.com/)**, **[SentinelOne](https://www.sentinelone.com/)**, and **[Microsoft Defender](https://www.microsoft.com/en-us/security/business/endpoint-security/microsoft-defender-endpoint)**. This action directly maps to [`T1562.001 - Impair Defenses: Disable or Modify Tools`](https://attack.mitre.org/techniques/T1562/001/).

- **Persistence of Evasion**: To ensure defenses stay down, the tool is configured to re-run its termination logic every five seconds, preventing security services from automatically restarting.

Researchers at **[Symantec](https://www.symantec.com)** also noted that the scripts used by Emperador appear to be developed with AI assistance, suggesting the group is leveraging modern tools to enhance and accelerate their malware development.

## Impact Assessment
The use of a tool like SystemKiller dramatically increases the likelihood of a successful ransomware attack. By neutralizing EDR and antivirus, the attackers remove the primary layer of defense that would normally detect and block the encryption process. This leads to:
- **Higher Success Rate**: Ransomware deployment is more likely to succeed and encrypt a larger portion of the environment.
- **Delayed Detection**: Defenders are blinded to the attack, prolonging the attacker's dwell time and making it harder to determine the scope of the compromise.
- **Increased Damage**: With defenses down, attackers can more easily disable backups and other recovery mechanisms, making restoration more difficult and increasing the pressure to pay the ransom.

This tactic shifts the defensive focus from relying solely on endpoint protection to requiring robust network-level controls, such as network segmentation and egress filtering, to contain threats that successfully bypass endpoint agents.

## IOCs — Directly from Articles
No specific Indicators of Compromise (IOCs) such as IP addresses, domains, or file hashes were provided in the source articles.

## Cyber Observables — Hunting Hints
The following patterns may help identify the use of SystemKiller or similar BYOVD tools:

| Type | Value | Description |
|---|---|---|
| File Name | `KSLDriver.sys` | The loading of this specific, legitimate but vulnerable driver in an environment where it is not expected can be a strong indicator. |
| Event ID | 7045 | In the Windows System Event Log, look for the creation of new services, especially those related to suspicious drivers. |
| Log Source | EDR/AV Tamper Alerts | Any alert indicating that a security agent's process or service was unexpectedly terminated should be investigated with high priority. |
| Process Name | `[security_agent].exe` | Monitor for the termination of known security processes. A series of these terminations in a short period is highly suspicious. |

## Detection & Response
- **Driver Load Monitoring**: Monitor for the loading of known vulnerable drivers. Maintain an allowlist of approved drivers and alert on any deviations. [`D3-DLIC`](https://d3fend.mitre.org/technique/d3f:DriverLoadIntegrityChecking)
- **Tamper Protection**: Ensure that all endpoint security solutions have tamper protection enabled and that alerts for tampering events are escalated immediately.
- **Behavioral Analysis**: Use behavioral detection rules to look for a sequence of events, such as the loading of a driver followed by the termination of security processes. This pattern is more resilient than looking for a single indicator. [`D3-PA`](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis)

## Mitigation
- **Application Control**: Implement strict application control policies to prevent the execution of unauthorized executables and drivers. This can prevent the initial dropping and running of tools like SystemKiller.
- **Vulnerable Driver Blocking**: Microsoft has introduced a 'Vulnerable Driver Blocklist' feature in Windows. Organizations should ensure this feature is enabled to prevent the loading of known malicious or vulnerable drivers.
- **Hypervisor-Protected Code Integrity (HVCI)**: Enable HVCI where possible. This uses virtualization-based security to protect kernel-mode processes against injection and execution of malicious code.
- **Least Privilege Access**: Ensure that user accounts do not have administrative privileges unless absolutely necessary, as this is often a prerequisite for loading drivers.

**Tags:** SystemKiller, Emperador, Ransomware, BYOVD, EDR Evasion, Kernel, Malware

## Sources
- [Emperador Ransomware Deploys 'SystemKiller' BYOVD Tool to Disable 30 EDR Vendors Before Encryption](https://aviatrix.ai/threat-research-center/emperador-ransomware-systemkiller-byovd-disable-security-2026/) — Aviatrix (2026-12-10)
- [Nestlé confirms data breach after hackers claim massive data theft](https://www.helpnetsecurity.com/2026/12/09/nestle-cyberattack-breach-claims/) — Help Net Security (2026-12-09)

---
Source: https://cyber.netsecops.io/articles/systemkiller-tool-lets-emperador-ransomware-disable-edr-products/
