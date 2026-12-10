# Cyberattacks Target UK DWP, College Board; New Exploits Emerge

**Published:** 2026-11-29 | **Articles:** 6

**Critical Vulnerabilities and Exploitation:**

*   **Unpatched Cacti Zero-Day (4HTTP2SHELL):** A critical unpatched zero-day vulnerability, dubbed 4HTTP2SHELL, affects the Cacti network monitoring tool, allowing unauthenticated remote code execution with a publicly available PoC exploit. The flaw, present in version 1.2.31, is a SQL injection that can be triggered with four HTTP requests if the guest account is enabled.
*   **IBM, Espruino Vulns Disclosed; Ransomware Groups List New Victims:** IBM addressed a high-severity denial-of-service flaw (CVE-2026-1605) in its webMethods Integration Server, while a critical remote code execution vulnerability (CVE-2026-138304) was patched in the Espruino JavaScript interpreter for microcontrollers. Concurrently, ransomware activity remains high, with groups like Rhysida and Pear claiming 11 new victims in a 24-hour period.

**New Threats and Compromises:**

*   **College Board Confirms AI-Assisted Attack Breached User Accounts:** The College Board confirmed a data breach where attackers used "sophisticated AI tools," possibly the ARTEX framework, to access user accounts and financial aid systems. The attack exposed basic user data, such as names and email addresses, and forced the critical CSS Profile service offline during peak college application season.
*   **Windows Utilities Q-Dir, DesktopOK Compromised to Push Python RAT:** The official website for popular freeware Windows utilities Q-Dir and DesktopOK was compromised in a supply chain attack. According to researchers at AhnLab, trojanized installers delivered a Python-based remote access trojan (RAT) that evades detection by running the legitimate application while covertly downloading the payload from a C2 server.
*   **Malicious AI Models on Hugging Face Hide Windows RAT in GGUF Files:** Security researchers have discovered at least five malicious AI models on the popular Hugging Face platform that were downloaded over 2,400 times. The models employed a novel two-stage technique, hiding a Windows remote access trojan (RAT) within the GGUF model file and later arming a chat template to trick users into executing it via a PowerShell command.

**Ongoing Incidents and Updates:**

*   **[UPDATE] UK's Department for Work and Pensions Confirms Cyber-Attack:** The UK's Department for Work and Pensions (DWP) confirmed its online services remained offline for several days following the cyberattack, disrupting access for millions of citizens. In response to the prolonged outage and increased inquiries, the DWP has deployed additional staff to its telephone helplines. The incident is now explicitly characterized as a 'deliberate cyberattack', though no evidence of data loss has been found.

## Articles in this publication
- [UK's Department for Work and Pensions Confirms Cyber-Attack](https://cyber.netsecops.io/articles/uk-department-for-work-and-pensions-confirms-cyber-attack/) (high)
  The United Kingdom's Department for Work and Pensions (DWP) confirmed it was the target of a cyber-attack after detecting unusual activity on Thursday, November 26, 2026. As a precautionary measure, the department took several public-facing online services offline, including portals for state pensions and benefits. The DWP is working with the NCSC to investigate and has stated there is no evidence that personal data was compromised.
- [College Board Confirms AI-Assisted Attack Breached User Accounts](https://cyber.netsecops.io/articles/college-board-breached-ai-tools-disrupt-financial-aid-service/) (high)
  The College Board confirmed a data breach where attackers used "sophisticated AI tools," possibly the ARTEX framework, to access user accounts and financial aid systems. The attack exposed basic user data, such as names and email addresses, and forced the critical CSS Profile service offline during peak college application season.
- [Windows Utilities Q-Dir, DesktopOK Compromised to Push Python RAT](https://cyber.netsecops.io/articles/q-dir-desktopok-utilities-compromised-in-supply-chain-attack/) (high)
  The official website for popular freeware Windows utilities Q-Dir and DesktopOK was compromised in a supply chain attack. According to researchers at AhnLab, trojanized installers delivered a Python-based remote access trojan (RAT) that evades detection by running the legitimate application while covertly downloading the payload from a C2 server.
- [Malicious AI Models on Hugging Face Hide Windows RAT in GGUF Files](https://cyber.netsecops.io/articles/malicious-ai-models-on-hugging-face-hide-windows-rat/) (high)
  Security researchers have discovered at least five malicious AI models on the popular Hugging Face platform that were downloaded over 2,400 times. The models employed a novel two-stage technique, hiding a Windows remote access trojan (RAT) within the GGUF model file and later arming a chat template to trick users into executing it via a PowerShell command.
- [Unpatched Cacti Zero-Day (4HTTP2SHELL) Allows Unauthenticated RCE](https://cyber.netsecops.io/articles/unpatched-cacti-zero-day-4http2shell-allows-unauthenticated-rce/) (critical)
  A critical unpatched zero-day vulnerability, dubbed 4HTTP2SHELL, affects the Cacti network monitoring tool, allowing unauthenticated remote code execution with a publicly available PoC exploit. The flaw, present in version 1.2.31, is a SQL injection that can be triggered with four HTTP requests if the guest account is enabled.
- [IBM, Espruino Vulns Disclosed; Ransomware Groups List New Victims](https://cyber.netsecops.io/articles/ibm-espruino-vulnerabilities-disclosed-ransomware-attacks-continue/) (medium)
  IBM addressed a high-severity denial-of-service flaw (CVE-2026-1605) in its webMethods Integration Server, while a critical remote code execution vulnerability (CVE-2026-138304) was patched in the Espruino JavaScript interpreter for microcontrollers. Concurrently, ransomware activity remains high, with groups like Rhysida and Pear claiming 11 new victims in a 24-hour period.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-11-29/
