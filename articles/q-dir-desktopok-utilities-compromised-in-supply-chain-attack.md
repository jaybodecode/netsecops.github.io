# Windows Utilities Q-Dir, DesktopOK Compromised to Push Python RAT

**Severity:** high | **Category:** Supply Chain Attack,Malware,Threat Intelligence | **Updated:** 2026-11-29 | **Reading time:** 5 min

The official website for popular freeware Windows utilities Q-Dir and DesktopOK was compromised in a supply chain attack. According to researchers at AhnLab, trojanized installers delivered a Python-based remote access trojan (RAT) that evades detection by running the legitimate application while covertly downloading the payload from a C2 server.

## Executive Summary
A software supply chain attack has compromised the official installers for **Q-Dir** and **DesktopOK**, two widely-used freeware utilities for Windows from developer **SoftwareOK**. Security researchers from **[AhnLab Security Intelligence Center (ASEC)](https://asec.ahnlab.com/en/)** discovered that attackers trojanized the installation files available on the official website. The malicious installers execute the legitimate application to avoid suspicion while silently downloading and installing a Python-based Remote Access Trojan (RAT). The RAT is capable of command execution, file transfer, and data theft, and it attempts to evade numerous antivirus products.

## Threat Overview
The attack targets users who download the affected software directly from the `softwareok.com` website or through the applications' built-in update function. The compromised installers for Q-Dir (versions 12.83.0.0, 12.84.0.0, 12.85.0.0) and DesktopOK (versions 12.82.0.0, 12.85.0.0) were modified to include malicious logic.

The attack proceeds as follows:
1.  A user runs the trojanized installer.
2.  The installer launches the legitimate, correctly signed application, providing a normal user experience.
3.  In the background, the installer connects to a command-and-control (C2) server at `mail.c1a2[.]top`.
4.  It downloads the main RAT payload, a `.7z` archive, and uses a legitimate `7-Zip` command-line tool to decompress it.
5.  The Python RAT is executed, establishing persistence and giving the attacker control over the victim's machine.

## Technical Analysis
This attack demonstrates several sophisticated techniques to evade detection and maintain persistence.
- **[`T1195.002 - Compromise Software Supply Chain`](https://attack.mitre.org/techniques/T1195/002/):** The core of the attack is compromising a legitimate software distribution channel to deliver malware to unsuspecting users.
- **[`T1105 - Ingress Tool Transfer`](https://attack.mitre.org/techniques/T1105/):** The initial installer acts as a dropper, downloading the main payload from an external C2 server.
- **[`T1218.010 - Regsvr32`](https://attack.mitre.org/techniques/T1218/010/):** The malware uses a masquerading technique, executing the legitimate application to hide its malicious background activity.
- **[`T1053.005 - Scheduled Task`](https://attack.mitre.org/techniques/T1053/005/):** The RAT creates a scheduled task, often impersonating a legitimate process like Microsoft Edge, to ensure it runs automatically upon system startup.
- **[`T1564.001 - Hidden Files and Directories`](https://attack.mitre.org/techniques/T1564/001/):** The malware hides its components to evade casual inspection by the user.

The Python RAT itself is feature-rich, enabling attackers to execute shell commands, run Python code, upload/download files, capture screenshots, and collect system information. Notably, it includes a function to check for the presence of 1,206 different security products, indicating a clear intent to evade endpoint detection and response (EDR) solutions. Researchers also found Chinese language comments in the malware's code, though attribution remains unconfirmed.

## Impact Assessment
Users who installed or updated the affected versions of Q-Dir and DesktopOK are at risk. The compromise of their systems could lead to:
- **Data Theft:** The RAT can be used to steal sensitive personal and financial information.
- **Further Infection:** The attacker can use the initial access to deploy other malware, such as ransomware or spyware.
- **Botnet Enrollment:** Compromised machines could be incorporated into a botnet for use in other malicious activities.
The attack's stealthy nature means users could be compromised for an extended period without any obvious signs of infection.

## IOCs — Directly from Articles
| Type | Value | Description |
|---|---|---|
| `domain` | `mail.c1a2[.]top` | C2 server used to download the Python RAT payload. |

## Cyber Observables — Hunting Hints
Security teams can hunt for signs of this infection using the following observables:

| Type | Value / Pattern | Description | Context |
|---|---|---|---|
| `network_traffic_pattern` | Outbound connections to `mail.c1a2[.]top`. | This is the primary indicator of an active infection. | Firewall logs, DNS logs, Proxy logs | 
| `process_name` | `Q-Dir.exe`, `DesktopOK.exe` | Look for these processes making unexpected network connections or spawning child processes like `cmd.exe` or `7z.exe`. | EDR, Process monitoring tools | 
| `service_name` | Scheduled tasks with names mimicking `MicrosoftEdge*`. | The RAT creates a scheduled task for persistence. | Windows Task Scheduler, Event ID 4698 | 
| `file_path` | `%APPDATA%\Roaming\` | The malware may drop its components in this common location. | File integrity monitoring, EDR | 

## Detection & Response
**Detection:**
- **Network Monitoring:** Block and alert on any traffic to the known C2 domain `mail.c1a2[.]top`.
- **Endpoint Detection:** Use an EDR solution to monitor for `Q-Dir.exe` or `DesktopOK.exe` spawning suspicious child processes. Create detection rules for the creation of scheduled tasks that execute scripts from unusual locations.
- **File Hashing:** Compare the hashes of installed `Q-Dir.exe` and `DesktopOK.exe` files against known good values from the developer or security community.

**Response:**
1.  Isolate any machine found to be communicating with the C2 server.
2.  Remove the malicious scheduled task and any dropped malware files.
3.  Uninstall the compromised software.
4.  Perform a full system scan with an updated antivirus tool.
5.  Assume user credentials have been compromised and initiate password resets for the affected user.

## Mitigation
- **[`M1038 - Execution Prevention`](https://attack.mitre.org/mitigations/M1038/):** Use application control solutions like AppLocker to prevent the execution of unauthorized scripts and executables from user-writable directories like `%APPDATA%`.
- **[`M1037 - Filter Network Traffic`](https://attack.mitre.org/mitigations/M1037/):** Implement egress filtering to block outbound connections to known malicious domains and non-standard ports.
- **[`M1045 - Code Signing`](https://attack.mitre.org/mitigations/M1045/):** While the legitimate part of the app was signed, organizations can enforce policies that only allow trusted publishers. Verifying file integrity before execution can also help.
- **[`M1017 - User Training`](https://attack.mitre.org/mitigations/M1017/):** Advise users to be cautious when installing freeware and to download software only from official sources, though in this case the official source itself was compromised.

**Tags:** supply chain attack, malware, python, rat, q-dir, desktopok, asec

## Sources
- [Hackers Trojanize Official Q-Dir and DesktopOK Installers to Push Python RAT](https://thehackernews.com/2026/11/hackers-trojanize-official-q-dir-and.html) — The Hacker News (2026-11-29)
- [Legitimate Installers (Q-Dir, DesktopOK) Being Distributed With Malware](https://asec.ahnlab.com/en/96827/) — AhnLab Security Intelligence Center (2026-11-28)
- [Q-Dir and DesktopOK Windows utilities compromised to push Python RAT](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/) — BleepingComputer (2026-11-29)
- [Q-Dir and DesktopOK Compromised in Supply Chain Attack](https://brandefense.io/security-news/q-dir-desktopok-supply-chain-attack/) — Brandefense (2026-11-29)

---
Source: https://cyber.netsecops.io/articles/q-dir-desktopok-utilities-compromised-in-supply-chain-attack/
