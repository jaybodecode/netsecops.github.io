# New AI-Powered Python RAT 'Neural Override' Uses LLMs to Automate Attacks

**Severity:** high | **Category:** Malware,Industrial Control Systems,Threat Intelligence | **Updated:** 2026-12-03 | **Reading time:** 10 min

Security researchers have identified 'Neural Override,' a sophisticated Python-based Remote Access Trojan (RAT) for Windows that uses the OpenRouter API to leverage Large Language Models (LLMs) for autonomous attack planning. The malware communicates via Telegram for command and control (C2) and is capable of executing ransomware, DDoS attacks, and credential theft without direct operator intervention. Analysis reveals a dedicated but currently incomplete module for attacking SCADA systems, signaling a significant evolution in threats against industrial control systems (ICS). The malware's rapid development, with capabilities jumping from 19 to 61 in under 24 hours, suggests the use of AI-assisted code generation by its author.

## Executive Summary

**[Unit 42](https://unit42.paloaltonetworks.com/)** researchers have discovered and analyzed **[Neural Override](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/)**, a novel Python-based Remote Access Trojan (RAT) designed for **[Microsoft](https://www.microsoft.com/security)** Windows systems. This malware represents a significant evolution in automated threats by integrating a Large Language Model (LLM) via the **[OpenRouter](https://openrouter.ai/)** API to autonomously select and execute attacks. Controlled through the **[Telegram](https://telegram.org/)** messaging platform, Neural Override can deploy ransomware, launch DDoS attacks, steal credentials, and establish persistence. Most concerning is the presence of a framework designed to attack Supervisory Control and Data Acquisition (SCADA) systems, indicating a clear intent to target Operational Technology (OT) and Industrial Control Systems (ICS). Although the SCADA module's protocol-level code is not yet present, its framework highlights the emerging risk of AI-driven attacks against critical infrastructure, as warned by **[CISA](https://www.cisa.gov)**.

## Threat Overview

Neural Override is a multi-capability RAT that leverages artificial intelligence to function as an autonomous weapon system. Its core functionality is built around three components: a Telegram bot for command and control (C2), the OpenRouter API to access various LLMs for decision-making, and a suite of malicious Python scripts for execution on the victim's machine.

The malware's `autopilot_loop()` function periodically collects system information (hostname, OS, IP, running processes) from a compromised host. This data is sent to an LLM with a prompt asking it to devise an "optimal action plan for maximum damage/control" from a list of 61 available commands. The LLM returns a JSON-formatted attack plan, which the RAT then executes automatically. This removes the need for a human operator to be present during the attack lifecycle.

Researchers tracked five builds over one month, observing a rapid evolution from a simple Telegram bot to a complex framework. The most significant leap involved an increase from 19 to 61 capabilities in less than 24 hours, strongly suggesting the threat actor is using AI to assist in the malware's development. The threat actor, identified by the Telegram handle **[Xakmee](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/)**, appears to be unsophisticated, having reused the same Telegram bot token and API keys across all observed builds.

## Technical Analysis

Neural Override's architecture is centered on its ability to offload decision-making to an external AI model. 

### Autonomous Attack Loop
The core of the malware is the `autopilot_loop()` function, which runs in a background thread every 300 seconds. In each cycle, it performs the following steps:
1.  **System Reconnaissance:** It gathers host data using common system commands, mapping to [`T1082 - System Information Discovery`](https://attack.mitre.org/techniques/T1082/) and [`T1057 - Process Discovery`](https://attack.mitre.org/techniques/T1057/).
2.  **LLM Prompting:** The collected data is formatted and sent to the OpenRouter API. The prompt, written in Ukrainian, instructs the LLM to act as "Neural Override v9.3 bot-helper" and choose from a list of commands, including `scada_attack` and `apocalypse`. This leverages [`T1071.001 - Web Protocols`](https://attack.mitre.org/techniques/T1071/001/) for C2 and data transmission.
3.  **Plan Execution:** The `execute_plan()` function parses the JSON response from the LLM and executes the specified commands, which range from ransomware (`T1486 - Data Encrypted for Impact`) and DDoS (`T1498 - Network Denial of Service`) to credential theft (`T1555 - Credentials from Password Stores`) and persistence (`T1547.001 - Registry Run Keys / Startup Folder`).

### Fallback and C2 Mechanism
The malware includes a fallback mechanism, `init_local_ai()`, which attempts to load **[Microsoft's DialoGPT-medium](https://huggingface.co/microsoft/DialoGPT-medium)** model locally if the OpenRouter API is unreachable. This demonstrates a degree of resilience. The primary C2 channel is a Telegram bot (`@Skibidi_16_bot`) managed through the `manybot[.]io` service, a simple bot-building platform. This use of a legitimate service for C2 is an example of [`T1102.002 - Web Service`](https://attack.mitre.org/techniques/T1102/002/).

### SCADA Component
A significant but incomplete feature is the SCADA attack capability. The main script calls an external Python module named `scada_commander.py`, which has not yet been found. While the framework to trigger these attacks exists, the specific code to interact with ICS protocols is missing. This represents a clear intent to bridge IT and OT environments, aligning with techniques like [`T0884 - Connection to ICS`](https://attack.mitre.org/techniques/T0884/).

## Impact Assessment

The immediate impact of a Neural Override infection includes data loss from ransomware, service disruption from DDoS attacks, and data breaches from credential theft. The autonomous nature of the RAT means that once a system is compromised, a full-scale attack can proceed without further human interaction, drastically reducing the time from infection to impact.

The most severe potential impact lies in its SCADA-targeting capabilities. If the `scada_commander.py` module is developed and deployed, Neural Override could be used to manipulate or disrupt physical processes in critical infrastructure sectors like energy, manufacturing, and water treatment. This could lead to equipment damage, production shutdowns, and public safety risks. The malware's existence validates the concerns outlined in CISA advisory AA26-231A regarding threat actors using AI to develop exploits against OT environments, including Programmable Logic Controllers (PLCs).

## IOCs — Directly from Articles

The following indicators were identified in the source code and infrastructure analysis.

| Type | Value | Description |
|---|---|---|
| Other | @Skibidi_16_bot | Telegram bot name used for C2. |
| Other | @Xakmee | Telegram operator account handle. |
| Other | @Vsom_Cheat_Crark_Meln | Telegram channel linked to the operator account. |
| Other | manybot[.]io | Consumer bot-building service used for the C2 infrastructure. |
| File Name | scada_commander.py | Name of the external Python module for SCADA attacks (not yet discovered). |
| Other | microsoft/DialoGPT-medium | Local LLM model used as a fallback. |

## Cyber Observables — Hunting Hints

Security teams may want to hunt for the following patterns that could indicate related activity:

| Type | Value | Description | Context | Confidence |
|---|---|---|---|---|
| url_pattern | api.openrouter.ai/v1/chat/completions | The API endpoint for OpenRouter used by the malware for LLM-based decisions. | Monitor outbound web traffic from servers and endpoints, especially from Python processes. | high |
| file_name | scada_commander.py | The filename of the SCADA attack module. | Search for this file on disk, particularly in user profiles or temp directories where Python scripts might be dropped. | high |
| process_name | python.exe | The malware is Python-based; look for unusual Python processes. | Monitor process execution logs (e.g., Windows Event ID 4688) for Python processes making outbound network connections to Telegram or OpenRouter. | medium |
| network_traffic_pattern | api.telegram.org | The malware uses Telegram for C2. | Block or monitor outbound connections to Telegram's API endpoints from servers and non-standard user devices. | medium |
| command_line_pattern | nmap 192.168.* | The malware was observed using nmap for internal network scanning. | Monitor command-line arguments for reconnaissance tools like nmap, especially on systems that should not be running them. | low |

## Detection & Response

Detecting Neural Override requires a multi-layered approach focusing on network traffic, endpoint behavior, and API usage.

1.  **Network Monitoring:** Implement strict egress filtering to block or alert on outbound connections to `api.openrouter.ai` and `api.telegram.org` from servers and critical endpoints. Use **[Network Traffic Analysis](https://d3fend.mitre.org/technique/d3f:NetworkTrafficAnalysis)** (D3-NTA) to baseline normal traffic and identify anomalous connections from Python processes.

2.  **Endpoint Detection (EDR):** Deploy EDR solutions to monitor for suspicious Python script execution. Create rules to detect the creation of files like `scada_commander.py` or the execution of Python processes that spawn network connections to known LLM or messaging APIs. Monitor for command-line activity related to system information gathering followed by an outbound connection.

3.  **API and Cloud Monitoring:** For organizations that use LLM APIs for legitimate purposes, monitor API logs for unusual prompts, especially those containing hostnames, IP addresses, or lists of malicious commands.

4.  **Incident Response:** If an infection is suspected, immediately isolate the affected host from the network to sever its C2 connection. Preserve the system for forensic analysis to recover any dropped scripts, including potentially the `scada_commander.py` module if present.

## Mitigation

Defending against threats like Neural Override requires both tactical and strategic controls, with a strong emphasis on hardening OT environments.

-   **Network Segmentation:** Implement robust network segmentation between IT and OT environments. This is a critical control to prevent a compromised IT system from impacting ICS/SCADA systems. This aligns with **[MITRE ATT&CK Mitigation M1030](https://attack.mitre.org/mitigations/M1030/)**.
-   **Application Control:** Use application allowlisting policies to restrict the execution of unauthorized scripts, including Python (`python.exe`). This directly counters the malware's execution vector and maps to **[M1038 - Execution Prevention](https://attack.mitre.org/mitigations/M1038/)**.
-   **Egress Traffic Filtering:** Strictly control and monitor outbound network traffic. Deny all outbound connections by default and only allow traffic to known-good destinations required for business operations. This helps block C2 communication with Telegram and OpenRouter, aligning with **[M1037 - Filter Network Traffic](https://attack.mitre.org/mitigations/M1037/)**.
-   **Endpoint Security:** Deploy and maintain an up-to-date antivirus or EDR solution (**[M1049 - Antivirus/Antimalware](https://attack.mitre.org/mitigations/M1049/)**) capable of behavior-based detection to identify suspicious process chains and script execution.
-   **Credential Security:** Enforce strong password policies and multi-factor authentication (MFA) to limit the impact of credential theft, a key capability of this RAT.

**Tags:** AI-powered malware, Python RAT, Telegram C2, SCADA, ICS, LLM, OpenRouter, Ransomware, DDoS, Credential Theft, Autonomous Attack

## Sources
- [Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/) — Unit 42 (2026-12-02)

---
Source: https://cyber.netsecops.io/articles/neural-override-ai-python-rat-targets-scada-systems/
