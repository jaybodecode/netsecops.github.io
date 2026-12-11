# NemesIIS Attacks Hit 3,200+ Servers; Hackers Scan for IIS2Bleed

**Severity:** high | **Category:** Cyberattack,Vulnerability,Malware | **Updated:** 2026-12-11 | **Reading time:** 5 min

Widespread exploitation of the 'NemesIIS' RCE vulnerability (CVE-2026-142748) has compromised over 3,200 servers, with at least eight threat groups deploying webshells and Cobalt Strike. Simultaneously, attackers have begun actively scanning for 'IIS2Bleed' (CVE-2026-145705), a separate information disclosure flaw in the Windows HTTP.sys driver that could leak sensitive configuration data and enable further attacks.

## Executive Summary
Following the disclosure of the critical pre-authentication remote code execution (RCE) vulnerability in ASP.NET, dubbed "NemesIIS" (**CVE-2026-142748**), threat actors have launched widespread, automated exploitation campaigns. As of December 10, 2026, security firm **[Huntress](https://www.huntress.com)** reported over 3,200 servers compromised across nearly 3,000 organizations. Attackers are deploying webshells, **[Cobalt Strike](https://attack.mitre.org/software/S0154)** beacons, and cryptocurrency miners. Concurrently, a new wave of scanning has been detected for a separate high-severity flaw, "IIS2Bleed" (**CVE-2026-145705**), an information disclosure vulnerability in the Windows `HTTP.sys` driver. This multi-pronged assault on Microsoft web server infrastructure requires immediate attention from defenders to patch both vulnerabilities and hunt for signs of compromise.

---

## Threat Overview
Two distinct but related threats are targeting **[Microsoft](https://www.microsoft.com/security)** IIS environments:

1.  **NemesIIS (CVE-2026-142748) Exploitation:** This **critical 9.8 CVSS** RCE flaw in **[ASP.NET](https://dotnet.microsoft.com/apps/aspnet)** is being heavily exploited by at least eight different threat groups. The attacks are automated, starting with probes to identify vulnerable servers, followed by payload delivery. The rapid weaponization and mass exploitation led **[CISA](https://www.cisa.gov)** to add it to the Known Exploited Vulnerabilities (KEV) catalog.

2.  **IIS2Bleed (CVE-2026-145705) Probing:** This **high-severity 7.5 CVSS** out-of-bounds read vulnerability affects the `HTTP.sys` driver. Threat actors are actively scanning for it. While not an RCE itself, it can be used to leak the contents of the `web.config` file. If this file contains a hardcoded `machineKey`, an attacker could potentially use it to bypass authentication and achieve RCE, chaining it with other techniques.

---

## Technical Analysis
### NemesIIS (CVE-2026-142748)
- **Vulnerability Type:** Pre-authentication Remote Code Execution
- **Attack Vector:** A single, specially crafted web request to a vulnerable ASP.NET endpoint.
- **Post-Exploitation TTPs:**
  - **Web Shell Deployment:** Attackers drop ASPX webshells for persistent access. ([`T1505.003 - Web Shell`](https://attack.mitre.org/techniques/T1505/003/))
  - **C2 Frameworks:** **Cobalt Strike** beacons are being deployed for command and control. ([`T1059.001 - PowerShell`](https://attack.mitre.org/techniques/T1059/001/) is often used to load these beacons).
  - **Resource Hijacking:** Cryptocurrency miners are installed to abuse server CPU resources. ([`T1496 - Resource Hijacking`](https://attack.mitre.org/techniques/T1496/))

### IIS2Bleed (CVE-2026-145705)
- **Vulnerability Type:** Information Disclosure (Out-of-Bounds Read)
- **Component:** `HTTP.sys` driver
- **Impact:** Leaks contents of memory, potentially exposing the `web.config` file.
- **Prerequisites for Exploitation:**
  1.  HTTP/2 or HTTP/3 must be enabled on the server.
  2.  The `web.config` file must contain an explicitly defined `<machineKey>` element.
- **Attack Chain Potential:** An attacker who obtains the `machineKey` could forge authentication tickets, bypass access controls, and potentially escalate to RCE through other application weaknesses.

---

## Impact Assessment
The compromise of over 3,200 servers by NemesIIS indicates a significant, ongoing campaign. Affected organizations face immediate risks including data theft, further network intrusion, and resource abuse. The subsequent deployment of Cobalt Strike suggests more sophisticated attackers are involved, aiming for long-term persistence and lateral movement. The probing for IIS2Bleed shows that attackers are actively seeking to expand their toolkit. A successful IIS2Bleed exploit could provide the keys needed to unlock more secure applications, turning an information disclosure flaw into a gateway for a full server compromise.

## IOCs — Directly from Articles
No specific file hashes, IP addresses, or domains were provided in the source articles.

---

## Cyber Observables — Hunting Hints
The following patterns could indicate related activity:

| Type | Value | Description |
|---|---|---|
| `process_name` | `w3wp.exe` | Hunt for `w3wp.exe` spawning child processes like `powershell.exe`, `cmd.exe`, or `mshta.exe`. |
| `file_path` | `C:\Windows\Temp\` | Monitor this directory for the creation of suspicious executables or scripts, a common staging area for attackers. |
| `network_traffic_pattern` | `powershell.exe -enc` | EDR and command-line logging should be used to detect encoded PowerShell commands, a hallmark of Cobalt Strike loaders. |
| `log_source` | `HTTP.sys Error Logs` | For IIS2Bleed, check for an increase in crashes or errors related to HTTP/2 or HTTP/3 processing. |
| `url_pattern` | `*` | In IIS logs, search for a high volume of requests from a single IP address that result in errors, which could indicate scanning activity for either vulnerability. |

---

## Detection & Response
1.  **EDR and Process Monitoring:** Use an EDR to detect and alert on the TTPs mentioned above, especially `w3wp.exe` spawning shells or downloading payloads. This is the most effective way to catch post-exploitation activity from NemesIIS.
2.  **Network Traffic Analysis:** Monitor for outbound connections from IIS servers to known C2 infrastructure or unusual destinations. Cobalt Strike beaconing has recognizable traffic patterns that can be detected by network security monitoring tools.
3.  **File Integrity Monitoring (FIM):** Implement FIM on web server directories (`C:\inetpub\wwwroot\`) to detect the creation of new `.aspx` or other script files, which are likely webshells.
4.  **Log Analysis:** For IIS2Bleed, analyze IIS logs for scanning activity. While the exploit request itself may be hard to distinguish, a surge in requests or malformed requests targeting servers with HTTP/2 or HTTP/3 enabled could be an indicator.

---

## Mitigation
1.  **Patch Immediately:** Prioritize the deployment of the security updates for both **CVE-2026-142748** and **CVE-2026-145705**. Since NemesIIS is actively and widely exploited, it should be treated as an emergency.
2.  **Assume Compromise:** For any internet-facing IIS server that was unpatched, assume it may be compromised. Initiate threat hunting procedures looking for webshells, suspicious scheduled tasks, and unrecognized user accounts.
3.  **Harden Configuration (IIS2Bleed):** If patching for IIS2Bleed is not immediately possible, consider disabling HTTP/2 and HTTP/3 on the server as a temporary mitigation. Additionally, review `web.config` files and remove explicit `<machineKey>` definitions wherever possible, allowing ASP.NET to auto-generate and manage them securely.
4.  **Network Segmentation:** Restrict outbound network access from web servers to only what is strictly necessary. This can prevent Cobalt Strike beacons from connecting back to their C2 servers.

## CVEs
- CVE-2026-142748 (CVSS 9.8) — CISA KEV
- CVE-2026-145705 (CVSS 7.5)

**Tags:** NemesIIS, IIS2Bleed, CVE-2026-142748, CVE-2026-145705, Cobalt Strike, Webshell, RCE, IIS, ASP.NET, Cyberattack

## Sources
- [UPDATE: NemesIIS, the critical vulnerability in Microsoft IIS (CVE-2026-142748), is being actively exploited](https://www.acronis.com/en/blog/posts/critical-nemesiis-vulnerability-in-iis-and-aspnet-what-you-need-to-know/) — Acronis
- [Widespread Exploitation of Critical ASP.NET Vulnerability ‘NemesIIS’ (CVE-2026-142748)](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet) — Huntress (2026-12-10)
- [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html) — The Hacker News (2026-12-11)

---
Source: https://cyber.netsecops.io/articles/nemesiis-attacks-compromise-3200-servers-as-hackers-probe-for-iis2bleed-flaw/
