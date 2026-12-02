# Suspected Vietnamese APT 'WeaveLotus' Targets Southeast Asian Governments

**Severity:** high | **Category:** Threat Actor,Cyberattack,Data Breach | **Updated:** 2026-11-27 | **Reading time:** 5 min

A suspected Vietnam-sponsored cyber-espionage group, tracked as WeaveLotus, has been linked to a campaign named 'RedOps' that targeted government and military entities in Thailand and the Philippines. Between August and September 2026, the group exploited vulnerabilities in public-facing web applications to breach networks and exfiltrate gigabytes of sensitive data related to defense matters in the South China Sea. The attackers used living-off-the-land techniques and open-source tools to maintain persistence and move laterally.

## Executive Summary

Security researchers from **[SOCRadar](https://socradar.io/)** have uncovered a cyber-espionage campaign, codenamed "RedOps," attributed to a suspected Vietnam-sponsored threat actor named **WeaveLotus**. The campaign, active between August and September 2026, successfully breached at least five government, military, and legislative organizations in Thailand and the Philippines. The attackers' primary goal appears to be intelligence gathering on regional military agreements and defense issues concerning the South China Sea. By exploiting known vulnerabilities in public-facing web applications, the group exfiltrated gigabytes of sensitive data, including 19 GB of documents from a Thai legislative body and over 31,000 files from a Thai military organization.

---

## Threat Overview

WeaveLotus is a sophisticated threat actor that focuses on espionage rather than financial gain. The "RedOps" campaign showcases their ability to achieve objectives without relying on custom malware, instead leveraging known vulnerabilities and open-source tools.

The group's initial access vector was the exploitation of public-facing web applications. Confirmed entry points include:
*   A critical RCE flaw in **GeoServer** (**[CVE-2024-36401](https://nvd.nist.gov/vuln/detail/CVE-2024-36401)**, CVSS 9.8)
*   Default administrator credentials in **JasperReports**
*   A blind SQL injection flaw in **osTicket** (**[CVE-2021-42235](https://nvd.nist.gov/vuln/detail/CVE-2021-42235)**, CVSS 9.8)
*   A misconfigured **Laravel** application in debug mode

After gaining a foothold, the operators used reverse SSH tunnels and SOCKS5 proxies for persistent command and control. They moved laterally by exploiting Active Directory trust relationships and used the **GodPotato** tool for privilege escalation on Windows systems. The campaign also involved reconnaissance against over 30 government entities in Indonesia, demonstrating the group's broad interest in the region.

SOCRadar attributes the campaign to a Vietnam-based actor with moderate confidence, citing Vietnamese-language code comments and activity during UTC+7 business hours. A direct link to the well-known Vietnamese APT group **OceanLotus (APT32)** was considered but assessed with low confidence.

---

## Technical Analysis

WeaveLotus's TTPs demonstrate a focus on stealth and operational security by using common tools and techniques:

*   **Initial Access:** The group exclusively used [`T1190 - Exploit Public-Facing Application`](https://attack.mitre.org/techniques/T1190/) by targeting known, high-severity CVEs and misconfigurations in open-source software.
*   **Privilege Escalation:** On compromised Windows hosts, the group used the GodPotato tool to escalate privileges from a service account to SYSTEM ([`T1068 - Exploitation for Privilege Escalation`](https://attack.mitre.org/techniques/T1068/)).
*   **Command and Control:** They established persistent C2 channels using reverse SSH tunnels and the **Chisel** tool for SOCKS5 proxying ([`T1090.002 - External Proxy`](https://attack.mitre.org/techniques/T1090/002/)).
*   **Lateral Movement:** The attackers exploited trust relationships between Active Directory domains to pivot from a compromised web server into the broader government network, accessing third-party document management systems ([`T1199 - Trusted Relationship`](https://attack.mitre.org/techniques/T1199/)).
*   **Exfiltration:** Data was exfiltrated over their C2 channels ([`T1041 - Exfiltration Over C2 Channel`](https://attack.mitre.org/techniques/T1041/)).

---

## Impact Assessment

The "RedOps" campaign resulted in a significant intelligence loss for the targeted nations.

*   **Data Exfiltration:** The theft of gigabytes of data, including national strategy documents, budgets, and military files, provides the sponsoring nation with a strategic advantage.
*   **Espionage:** The intelligence gathered on South China Sea defense matters and military agreements could influence geopolitical negotiations and military posture in the region.
*   **Network Compromise:** The successful intrusion into multiple government networks demonstrates security gaps that could be exploited by other threat actors.

---

## IOCs — Directly from Articles

No specific Indicators of Compromise (IOCs) like IP addresses or file hashes were provided in the source articles.

---

## Cyber Observables — Hunting Hints

Security teams can hunt for WeaveLotus activity by looking for the following:

| Type | Value | Description | Context |
|---|---|---|---|
| `url_pattern` | `/geoserver/web/` | Exploitation attempts against GeoServer instances, particularly for CVE-2024-36401. | WAF Logs, Web Server Logs |
| `process_name` | `GodPotato.exe` | Presence or execution of the GodPotato privilege escalation tool on Windows servers. | EDR, Host-based Logs |
| `command_line_pattern` | `chisel client ...` or `ssh -R ...` | Outbound connections using Chisel or reverse SSH tunnels from web servers to external IPs. | EDR, Firewall Logs, Process Execution Logs |
| `log_source` | JasperReports logs | Login attempts using default credentials like `jasperadmin:jasperadmin`. | Application Logs |

---

## Detection & Response

*   **Web Application Monitoring:** Deploy a Web Application Firewall (WAF) to detect and block exploitation attempts against known vulnerabilities like those in GeoServer and osTicket.
*   **EDR and Process Monitoring:** Use an Endpoint Detection and Response (EDR) solution to monitor for the execution of suspicious tools like GodPotato and Chisel. Alert on web server processes (`w3wp.exe`, `httpd`, `nginx`) spawning command shells or making outbound network connections.
*   **Network Egress Filtering:** Monitor and restrict outbound traffic from servers in the DMZ. Reverse SSH tunnels and SOCKS proxies can be detected by analyzing traffic patterns and protocols on non-standard ports.

---

## Mitigation

This campaign highlights the importance of securing the internet-facing perimeter.

*   **Patch Management ([M1051 - Update Software](https://attack.mitre.org/mitigations/M1051/)):** Prioritize and rapidly patch all public-facing applications, especially for critical vulnerabilities like **CVE-2024-36401**.
*   **Secure Configuration ([M1054 - Software Configuration](https://attack.mitre.org/mitigations/M1054/)):** Change default administrator credentials on all software (e.g., JasperReports). Disable debug modes on production applications (e.g., Laravel).
*   **Network Segmentation ([M1030 - Network Segmentation](https://attack.mitre.org/mitigations/M1030/)):** Segment web servers from the internal corporate network. Do not allow web servers to initiate connections to internal domain controllers or file shares unless absolutely necessary.
*   **Application Whitelisting ([M1038 - Execution Prevention](https://attack.mitre.org/mitigations/M1038/)):** On critical servers, use application whitelisting to prevent the execution of unauthorized tools like GodPotato or Chisel.

## CVEs
- CVE-2024-36401 (CVSS 9.8)
- CVE-2021-42235 (CVSS 9.8)

**Tags:** APT, WeaveLotus, cyber espionage, Vietnam, Southeast Asia, RedOps, CVE-2024-36401

## Sources
- [RedOps: WeaveLotus Targets Southeast Asian Governments](https://socradar.io/blog/redops-weavelotus-southeast-asian-governments/) — SOCRadar (2026-11-26)
- [qpulse.quasarcybertech.com](https://qpulse.quasarcybertech.com/news/9330/weavelotus-espionage-campaign-targets-southeast-asian-government-and-military-infrastructure) — QPulse
- [WeaveLotus Compromises Five Southeast Asian Organizations in RedOps Espionage Campaign](https://mallory.ai/stories/01a21807-65c4-79a0-b05f-bbab86be2740) — Mallory (2026-11-27)
- [WeaveLotus APT Group Breach Military and Government Bodies in Thailand and Philippines](https://gbhackers.com/military-files-exposed/) — GBHackers on Security (2026-11-27)
- [WeaveLotus Compromises Five Southeast Asian Organizations in RedOps Espionage Campaign](https://mallory.ai/actors/01a218be-59ec-772e-8957-8f6a6077c515) — Mallory (2026-11-27)

---
Source: https://cyber.netsecops.io/articles/vietnam-linked-weavelotus-apt-targets-southeast-asian-governments/
