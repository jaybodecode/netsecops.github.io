# Everest Ransomware Claims Attack on US Investment Bank Roosevelt & Cross

**Severity:** high | **Category:** Ransomware,Threat Actor,Data Breach | **Updated:** 2026-12-04 | **Reading time:** 5 min

The Everest ransomware group has claimed responsibility for a cyberattack against Roosevelt & Cross, a U.S. investment banking firm specializing in municipal bonds. The group listed the firm as a victim on its dark web leak site on December 3, 2026. This incident is an example of double extortion, where attackers threaten to publish stolen data to coerce a ransom payment. The extent of the data breach has not been disclosed, but the attack highlights the ongoing threat ransomware poses to the financial services sector.

## Executive Summary
The **[Everest](https://malpedia.caad.fkie.fraunhofer.de/actor/everest)** ransomware group has added **Roosevelt & Cross**, an American investment banking firm, to its list of victims on its dark web leak site. The claim, which appeared on December 3, 2026, indicates that the firm has suffered a data breach. Roosevelt & Cross specializes in underwriting municipal bonds for public agencies, making it a target with potentially sensitive financial data. This incident follows the double-extortion model, where the threat of publishing stolen data is used as leverage to force a ransom payment. Neither the ransomware group nor the victim has provided details on the scope of the data exfiltration.

## Threat Overview
**Everest** is a known ransomware-as-a-service (RaaS) operation that has been active for several years. Like many modern ransomware groups, it employs a double-extortion strategy. This involves not only encrypting the victim's files ([`T1486 - Data Encrypted for Impact`](https://attack.mitre.org/techniques/T1486/)) but also exfiltrating sensitive data beforehand ([`T1041 - Exfiltration Over C2 Channel`](https://attack.mitre.org/techniques/T1041/)). The public listing of Roosevelt & Cross on Everest's leak site is a tactic to publicly shame the victim and increase pressure to pay the ransom. The targeting of a financial services firm is common for such groups, as they are perceived as being more likely to pay to prevent the release of sensitive client and financial information.

## Technical Analysis
While the specific TTPs for this attack are unknown, Everest and similar groups typically gain initial access through common vectors:

1.  **Initial Access:** Often achieved via phishing campaigns ([`T1566 - Phishing`](https://attack.mitre.org/techniques/T1566/)), exploitation of vulnerabilities in public-facing remote services like VPN or RDP ([`T1133 - External Remote Services`](https://attack.mitre.org/techniques/T1133/)), or purchasing stolen credentials from the dark web.
2.  **Reconnaissance and Lateral Movement:** Once inside, the attackers use tools to map the internal network, identify domain controllers, and find high-value data repositories. Tools like `AdFind` are commonly used for Active Directory reconnaissance.
3.  **Credential Access:** Techniques like Kerberoasting ([`T1558.003 - Kerberoasting`](https://attack.mitre.org/techniques/T1558.003/)) or credential dumping from memory using tools like Mimikatz are employed to escalate privileges.
4.  **Data Exfiltration and Impact:** After gaining administrative control, the attackers exfiltrate large quantities of data to an external location before deploying the ransomware payload to encrypt servers and workstations across the network.

## Impact Assessment
The impact on an investment banking firm like Roosevelt & Cross can be severe. The primary risk is the public release of confidential client information, proprietary financial data, and internal communications, which could lead to significant reputational damage, loss of client trust, and regulatory penalties from bodies like the SEC. The operational disruption from the encryption of systems can halt business activities, impacting trading and underwriting operations. The cost of incident response, recovery, and potential ransom payment can be substantial.

## IOCs — Directly from Articles
No specific IOCs were disclosed in the source articles.

## Cyber Observables — Hunting Hints
Financial institutions can hunt for ransomware precursor activity by looking for these patterns:

| Type | Value | Description | Context |
|---|---|---|---|
| `command_line_pattern` | `nltest /dclist:` | A command used to list all domain controllers in a domain, a common reconnaissance step. | Monitor endpoint command line logs (Event ID 4688) for this and other reconnaissance commands. |
| `network_traffic_pattern` | `Anomalous RDP traffic` | Attackers often use RDP for lateral movement. | Monitor for RDP connections between workstations or from workstations to servers, which is often against policy. |
| `log_source` | `Dark Web Intelligence Feeds` | Monitoring for mentions of company domains or credentials. | Proactively subscribe to threat intelligence services that monitor dark web forums and leak sites for signs of targeting. |
| `process_name` | `rclone.exe` | A legitimate command-line tool for cloud storage management that is frequently abused by ransomware groups for data exfiltration. | Alert on the execution of `rclone.exe` on servers or in environments where it is not expected. |

## Detection & Response
- **Behavioral Analysis:** Deploy EDR and SIEM solutions with rules to detect common ransomware behaviors, such as the disabling of security software, deletion of volume shadow copies, and mass file encryption. This leverages [`D3-PA - Process Analysis`](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis).
- **Credential Monitoring:** Actively monitor for credential abuse, such as the use of service accounts for interactive logons or a spike in failed authentication attempts, which could indicate a password spray attack.
- **Threat Intelligence:** Integrate threat intelligence feeds that provide IOCs and TTPs associated with active ransomware groups like Everest to inform detection rules and threat hunting.

**Response:** If an intrusion is suspected, the primary goal is to prevent the final encryption stage. Isolate suspicious hosts, disable compromised accounts, and block any identified C2 or exfiltration domains at the firewall.

## Mitigation
- **Multi-Factor Authentication (MFA):** Enforce MFA on all external access points (VPN, RDP) and for all privileged accounts to prevent credential-based intrusions. [`M1032 - Multi-factor Authentication`](https://attack.mitre.org/mitigations/M1032/).
- **Immutable Backups:** Maintain offline, encrypted, and immutable backups of all critical data. Regularly test the restoration process to ensure viability. [`M1053 - Data Backup`](https://attack.mitre.org/mitigations/M1053/).
- **Network Segmentation:** Segment the network to limit an attacker's ability to move laterally. Critical servers should be in a highly restricted zone. [`M1030 - Network Segmentation`](https://attack.mitre.org/mitigations/M1030/).
- **Security Awareness Training:** Train employees to recognize and report phishing emails, a primary initial access vector for ransomware. [`M1017 - User Training`](https://attack.mitre.org/mitigations/M1017/).

**Tags:** Everest, Ransomware, Data Breach, Financial Services, Double Extortion

## Sources
- [Roosevelt and Cross Data Breach: Everest Ransomware Claim (Dec 2026)](https://www.hookphish.com/blog/ransomware-group-everest-hits-roosevelt-and-cross/) (2026-12-03)

---
Source: https://cyber.netsecops.io/articles/everest-ransomware-group-claims-attack-on-us-investment-bank/
