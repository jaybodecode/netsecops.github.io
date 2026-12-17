# Critical Exploits, ICS Attacks, and Data Breaches Dominate Cybersecurity News

**Published:** 2026-12-07 | **Articles:** 7

**Critical Vulnerabilities and Active Exploitation:**

*   **CVE-2026-139934 (Azure API Flaw):** CISA has added this critical unauthenticated privilege escalation flaw to its KEV catalog, requiring immediate remediation by U.S. federal agencies due to confirmed active exploitation against energy firms.
*   **CVE-2026-125690 (TeamViewer RCE):** TeamViewer has released urgent updates for a critical CVSS 10.0 vulnerability chain that could allow unauthenticated remote code execution with low complexity, though no active exploitation is currently reported.

**Escalating Threats to Critical Infrastructure:**

*   **CyberAv3ngers ICS Attacks:** CyberAv3ngers have escalated their attacks on water and energy sectors, now actively sabotaging industrial safety systems by modifying PLCs to override safe operating parameters.
*   **LG Energy Solution Cyberattack:** LG Energy Solution, a major EV battery manufacturer, suspended global production across 15 facilities following a cyberattack, impacting supply chains for major automakers.
*   **AI-Adaptive Malware in Industrial Orgs:** A SANS report indicates 58% of industrial organizations have observed AI-adaptive malware targeting OT/ICS, with low defender confidence in countering these evolving threats.

**Data Breaches and Regulatory Developments:**

*   **DoorDash Data Breach Expansion:** The DoorDash data breach now impacts over 273 million users, including full names, email addresses, phone numbers, and physical delivery addresses, increasing risks of targeted phishing and identity theft.
*   **UK Cyber Security and Resilience Bill:** The UK's Cyber Security and Resilience Bill is nearing final parliamentary agreement, set to expand cybersecurity regulations for managed service providers and essential services, including a 24-hour incident reporting mandate.

## Articles in this publication
- [Azure API Flaw Exploited to Steal Secrets from Energy Firms](https://cyber.netsecops.io/articles/microsoft-azure-apim-flaw-exploited-to-steal-secrets-from-energy-firms/) (critical)
  Microsoft has patched a vulnerability in the classic tiers of Azure API Management (APIM) that was actively exploited to steal credentials and configuration secrets. The flaw, identified on November 18, 2026, allowed unauthorized access to management functions. Attackers targeted several organizations, including Norwegian energy firms Equinor and Skagerak Energi. Microsoft has closed the access path but warns that credentials may have been compromised and is urging affected customers to rotate all secrets stored in APIM.
- [CyberAv3ngers Escalates ICS Attacks on Water and Energy Sectors](https://cyber.netsecops.io/articles/evolution-of-cyberav3ngers-water-and-wastewater-systems-targeting/) (high)
  A detailed analysis by Unit 42 reveals the threat group CyberAv3ngers (TGR-STA-1128) has significantly evolved its attack methodology, moving beyond simple defacements to the direct manipulation of industrial control systems. The group is actively targeting internet-exposed PLCs in water, wastewater, and energy organizations in the U.S. and UK. This escalation, which includes modifying safety and control logic, marks a shift to more dangerous, hands-on-keyboard attacks that could have serious physical consequences for critical infrastructure operations.
- [DoorDash Data Breach Blamed on Automated AI-Powered Attack Tools](https://cyber.netsecops.io/articles/doordash-data-breach-attributed-to-ai-powered-attack-tools/) (high)
  Food delivery giant DoorDash has disclosed a data breach that occurred between late October and November 2026, where threat actors used 'automated artificial intelligence tools' to exploit a vulnerability and access user data. The company stated it detected the intrusion in November, shut down the access vector, and patched the flaw. While the full scope is under investigation, customer contact information was confirmed to be compromised. This incident marks a notable public attribution of a major breach to the use of AI in automating and accelerating cyberattacks.
- [TeamViewer Patches Critical CVSS 10.0 RCE Vulnerability Chain](https://cyber.netsecops.io/articles/teamviewer-patches-critical-rce-vulnerability-cve-2026-125690/) (critical)
  TeamViewer has released urgent security updates to fix a critical vulnerability chain, CVE-2026-125690, which carries the maximum possible CVSS score of 10.0. The flaw could allow an unauthenticated remote attacker to achieve remote code execution (RCE) on affected devices with low attack complexity and no user interaction. The company is strongly urging all users of TeamViewer Remote, Tensor, and ONE to update immediately. Currently, there is no evidence of active exploitation.
- [LG Energy Solution Halts Global Production Following Cyberattack](https://cyber.netsecops.io/articles/lg-energy-solution-halts-global-production-after-cyberattack/) (high)
  LG Energy Solution, the world's third-largest electric vehicle battery manufacturer, was forced to suspend production at all 15 of its global manufacturing facilities after detecting a cyberattack on December 6, 2026. The company initiated a preemptive network shutdown to contain the threat, impacting factories that supply major automakers like Tesla, GM, and Volkswagen. Operations have begun a phased resumption as systems are checked for safety.
- [UK's Cyber Security and Resilience Bill Debated in Parliament](https://cyber.netsecops.io/articles/uk-cyber-security-and-resilience-bill-debated-in-parliament/) (informational)
  The United Kingdom's Cyber Security and Resilience Bill has entered the 'parliamentary ping-pong' stage, moving between the House of Lords and the House of Commons for final agreement on its text. The landmark legislation aims to significantly expand the UK's cybersecurity regulations by bringing managed service providers (MSPs) into scope, strengthening security for essential services, and mandating a 24-hour initial incident reporting deadline.
- [SANS Report: 58% of Industrial Orgs See AI-Adaptive Malware](https://cyber.netsecops.io/articles/sans-report-ai-adaptive-malware-threatens-industrial-systems/) (medium)
  A new report from the SANS Institute reveals a troubling rise in AI-driven threats targeting Operational Technology (OT) and Industrial Control Systems (ICS). The survey found that 58% of industrial professionals observed adaptive malware designed to evade OT security within the last year. Key attack vectors like supply chain compromises and attacks via removable media are also increasing, while defender confidence in countering AI-enabled threats remains low at just 18%.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-12-07/
