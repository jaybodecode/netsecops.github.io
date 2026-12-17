# Critical Exploits, Major Vendor Patches, and AI Security Gaps Dominate Cybersecurity News

**Published:** 2026-12-15 | **Articles:** 5

**Critical Vulnerabilities Under Active Exploitation:**

*   **NemesIIS RCE Flaw Under Mass Exploitation:** A critical Remote Code Execution (RCE) vulnerability in ASP.NET, known as 'NemesIIS' (CVE-2026-142748), is now being actively exploited by a self-propagating worm named 'Autohunt'. This worm automates the scanning and compromise of vulnerable IIS servers, significantly increasing attack speed and scale. Microsoft advises that a full server reboot is mandatory after applying patches for CVE-2026-142748 and CVE-2026-105519 to fully mitigate the threat.

**New Threats and Advisories:**

*   **Oracle's December Security Update Addresses 281 CVEs:** Oracle has released its December 2026 Critical Security Patch Update (CSPU), patching 305 security issues across its product lines, including 40 critical vulnerabilities. Notably, 173 of these are remotely exploitable without authentication, with severe flaws in Oracle XML Database (CVE-2026-127507) and Oracle Text (CVE-2026-127506) carrying CVSS scores of 9.8 and 9.9 respectively. The update also covers two vulnerabilities previously identified on CISA's Known Exploited Vulnerabilities catalog.
*   **'SoftSeal' Flaw Fuels Microsoft 365 Phishing Campaign:** A vulnerability dubbed 'SoftSeal' in Microsoft 365 was exploited in a large-scale phishing campaign that impersonated over 100 major brands. This flaw allowed attackers to craft emails that bypassed standard authentication checks like SPF, DMARC, and ARC, making them appear legitimate. Microsoft has deployed a server-side fix (ADV260002) to block this attack pattern, and no customer action is required.
*   **Yodobashi Camera Data Breach Exposes Millions of Emails:** Japanese retailer Yodobashi Camera has reported a data breach exposing over 10.4 million customer email addresses. The incident, resulting from unauthorized access to an external service integration system between November 18 and December 6, 2026, did not compromise sensitive data such as passwords or financial information. The large volume of leaked emails poses a significant risk of targeted phishing attacks for affected customers.

**Policy & Industry Notes:**

*   **AI Adoption Outpaces Security Preparedness:** Accenture's 'State of Cybersecurity 2026' report indicates that while 95% of large organizations have adopted advanced AI, only 10% have robust security controls in place to manage its use. The report also found that only 15% of firms are capable of effective recovery from cyberattacks, highlighting a critical gap that could lead to substantial financial losses.

## Articles in this publication
- [Critical RCE Flaw 'NemesIIS' in ASP.NET Under Mass Exploitation](https://cyber.netsecops.io/articles/mass-exploitation-of-critical-dotnet-flaw-nemesiis-underway/) (critical)
  A critical CVSS 9.8 remote code execution vulnerability in classic ASP.NET, dubbed 'NemesIIS' (CVE-2026-142748), is being actively exploited in the wild. Attackers are compromising thousands of Microsoft IIS servers to deploy web shells, steal credentials, and launch ransomware. Microsoft patched the flaw on December 8, but mass exploitation began shortly after. CISA has added the vulnerability to its KEV catalog, urging immediate patching.
- [Oracle's December Security Update Patches 281 CVEs, 40 Critical](https://cyber.netsecops.io/articles/oracle-december-2026-cspu-patches-281-vulnerabilities/) (high)
  Oracle has released its December 2026 Critical Security Patch Update (CSPU), addressing 305 security issues across its product lines, corresponding to 281 unique CVEs. The update includes 40 critical patches, with 173 of the total vulnerabilities being remotely exploitable without authentication. The most severe flaws include a 9.8 CVSS bug in Oracle XML Database (CVE-2026-127507) and a 9.9 CVSS flaw in Oracle Text (CVE-2026-127506). The update also addresses two known exploited vulnerabilities from CISA's KEV catalog.
- ['SoftSeal' Flaw in Microsoft 365 Led to Massive Phishing Campaign](https://cyber.netsecops.io/articles/softseal-flaw-in-microsoft-365-enabled-massive-brand-spoofing-campaign/) (high)
  A vulnerability in Microsoft 365, dubbed 'SoftSeal,' was exploited to send millions of phishing emails impersonating over 100 major brands like GitHub and Cisco. The flaw allowed attackers to craft emails that bypassed standard authentication checks (SPF, DMARC, ARC), making them appear legitimate. The campaign ran from October to December 2026. Microsoft has since deployed a server-side fix (ADV260002) to block the attack pattern, stating that no customer action is required.
- [Accenture: 95% of Firms Use AI, But Only 10% Are Securely Prepared](https://cyber.netsecops.io/articles/accenture-report-finds-most-firms-unprepared-for-ai-security-risks/) (informational)
  Accenture's 'State of Cybersecurity 2026' report reveals a critical gap between AI adoption and security readiness. While 95% of large organizations have deployed advanced AI, only 10% possess the comprehensive security controls to govern its use. The report, surveying 2,275 executives, also found that only 15% of firms can effectively recover from cyberattacks. Accenture warns that without improved readiness, annual cyber losses could grow from $59 billion to nearly $299 billion by 2030.
- [Yodobashi Camera Data Breach Exposes Over 10 Million Customer Emails](https://cyber.netsecops.io/articles/japanese-retailer-yodobashi-camera-exposes-10-million-customer-emails/) (high)
  Japanese electronics retailer Yodobashi Camera has disclosed a data breach that exposed 10,432,119 customer email addresses. The breach resulted from unauthorized access to a system for external service integrations between November 18 and December 6, 2026. The company stated that more sensitive information like passwords, addresses, and financial data was not compromised. However, the large volume of leaked emails puts customers at a high risk of targeted phishing campaigns. Yodobashi is notifying affected individuals.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-12-15/
