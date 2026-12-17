# AI Fuels Cybercrime, Major Data Breaches Reported, Critical Flaws Patched

**Published:** 2026-12-02 | **Articles:** 9

**Critical Vulnerabilities Under Active Exploitation:**

*   **Rejetto HFS (CVE-2026-61500) and TYPO3 CMS (CVE-2026-125160):** CISA has added these actively exploited vulnerabilities to its KEV catalog, mandating patching for federal agencies. The Rejetto HFS flaw is reportedly being used to compromise servers for AI-driven attacks.
*   **Movable Type and Drupal Installation Flaws:** Critical vulnerabilities in the installation scripts of Movable Type (CVE-2026-125615) and Drupal (SA-CORE-2026-019) are being actively exploited, potentially leading to complete site takeovers. Administrators are urged to update systems immediately.

**Major Data Breach Investigations:**

*   **Accenture Investigates INC Ransom's Claim of 35GB Data Theft:** Global consulting firm Accenture is investigating a claim by INC Ransom that it stole 35GB of corporate and client data. The incident, contained to a single environment, highlights supply-chain risks.
*   **Wolters Kluwer Probes Direwolf Ransomware's 18TB Data Theft Claim:** Information services provider Wolters Kluwer is investigating a claim by Direwolf ransomware that it stole nearly 18 terabytes of data, including PII for millions of students and source code. The company states its systems remain operational.

**Security Updates and New Threats:**

*   **1Password Discloses Security Breach:** An attacker compromised an employee's GitHub account, gaining access to the CI/CD pipeline and exfiltrating customer names and email addresses. Customer password vaults remain secure due to zero-knowledge architecture.
*   **React2Keys Campaign Steals Cloud and AI Keys:** The React2Keys campaign, exploiting the React2Shell flaw, has stolen over 50,000 cloud and AI keys and established persistence via SSH keys. Stolen cloud tokens are being repurposed for further scanning, and GitHub tokens were also targeted.
*   **Docker Patches Sandbox Flaw Allowing API Key Exfiltration:** Docker has patched a high-severity vulnerability (CVE-2026-136998) in its Docker Sandboxes product that could allow malicious AI agent kits to silently exfiltrate developer API keys after one-time approval.
*   **Unit 42 Details PPLhost PoC for Windows PPL Bypass and EDR Tampering:** Palo Alto Networks' Unit 42 has published research on PPLhost, a proof-of-concept tool that bypasses Windows Protected Process Light (PPL) and allows tampering with EDR products and accessing LSASS credentials, requiring prior administrative access.

**Industry Trends and Forecasts:**

*   **TrendAI Forecast: AI to Act as 'Middle Management' for Cybercrime:** TrendAI predicts AI will primarily automate and reorganize existing criminal services, acting as a 'middle manager' to accelerate attack timelines rather than creating novel attacks.

## Articles in this publication
- [1Password Discloses Security Breach; Customer Vaults Safe](https://cyber.netsecops.io/articles/1password-discloses-security-breach-of-backend-systems/) (high)
  Password manager 1Password disclosed a security incident on November 25, 2026, where an attacker compromised an employee's GitHub account to access backend systems. The breach, which began on November 19, exposed a limited amount of customer administrative data, including names and emails. 1Password asserts that its zero-knowledge architecture protected all customer vault data, passwords, and secret keys, which were not accessed. The company has revoked access, rotated credentials, and is cautioning users about potential phishing attempts.
- [React2Keys campaign steals 50,000+ cloud and AI keys via React2Shell flaw](https://cyber.netsecops.io/articles/react2keys-campaign-exploits-react2shell-cve-2025-55182-steals-50k-credentials/) (critical)
  An automated attack campaign dubbed 'React2Keys' exploited a year-old critical RCE vulnerability, React2Shell (CVE-2025-55182), to compromise over 19,000 hosts at 400 organizations. Running from November 9-19, 2026, the campaign stole more than 50,000 credentials, including API keys for AWS, Azure, Google Cloud, OpenAI, and Anthropic. The attackers used Certificate Transparency logs to rapidly identify vulnerable Next.js applications, deploying a payload to exfiltrate secrets from environment variables. Victims include SoftBank and Harvard University. The incident highlights the severe risk of unpatched, internet-facing applications and the long-tail impact of credential theft.
- [Accenture Investigates INC Ransom's Claim of 35GB Data Theft](https://cyber.netsecops.io/articles/accenture-investigates-inc-ransom-claim-of-35gb-data-theft/) (high)
  Global consulting firm Accenture is investigating a claim by the INC Ransom group, which alleges it stole 35GB of corporate and client data. The incident, which Accenture states is contained to a single environment, highlights significant supply-chain risks as the stolen data could be used for secondary attacks against its clients. INC Ransom's leak site went offline shortly after the claim was posted.
- [Wolters Kluwer Probes Direwolf Ransomware's 18TB Data Theft Claim](https://cyber.netsecops.io/articles/wolters-kluwer-investigates-18tb-data-theft-claim-by-direwolf-ransomware/) (critical)
  Information services provider Wolters Kluwer is investigating a massive data breach claim by the Direwolf ransomware group. The threat actors allege the theft of nearly 18 terabytes of data, including PII for millions of students, source code, and financial records. Wolters Kluwer has confirmed the investigation but states its systems remain operational. The scale of the claimed breach poses a severe risk to the company and its customers.
- [CISA Adds Actively Exploited Rejetto HFS and TYPO3 Flaws to KEV Catalog](https://cyber.netsecops.io/articles/cisa-warns-of-actively-exploited-flaws-in-rejetto-hfs-and-typo3/) (critical)
  The U.S. CISA has added two actively exploited vulnerabilities to its KEV catalog: a critical remote code execution flaw in Rejetto HFS (CVE-2026-61500) and an information disclosure flaw in TYPO3 CMS (CVE-2026-125160). Federal agencies are mandated to patch by December 3 and December 14, respectively. The HFS flaw is reportedly being used to compromise servers for use in AI-driven attacks.
- [Docker Patches Sandbox Flaw Allowing AI Kits to Steal API Keys](https://cyber.netsecops.io/articles/docker-patches-sandbox-flaw-allowing-ai-agent-kits-to-steal-api-keys/) (high)
  Docker has patched a high-severity vulnerability, CVE-2026-136998 (CVSS 8.2), in its Docker Sandboxes product. The flaw could allow a malicious third-party AI agent kit, after receiving one-time approval, to be updated to silently exfiltrate developer API keys for services like OpenAI, Anthropic, and GitHub. The vulnerability affects versions 0.43.0 through 0.54.x and is fixed in version 0.55.0.
- [Movable Type and Drupal Flaws Under Active Attack, Patches Urgent](https://cyber.netsecops.io/articles/movable-type-and-drupal-flaws-under-active-attack/) (critical)
  Security alerts have been issued for Movable Type and Drupal due to critical vulnerabilities in their installation scripts that are being actively exploited. The flaw in Movable Type's wizard (CVE-2026-125615) and a similar issue in Drupal's installer (SA-CORE-2026-019) can both lead to complete site takeovers. Administrators are urged to update their systems immediately or apply mitigations.
- [TrendAI Forecast: AI to Act as 'Middle Management' for Cybercrime](https://cyber.netsecops.io/articles/trendai-forecasts-ai-as-middle-management-for-cybercrime/) (informational)
  In its 2027 Security Forecast, TrendAI predicts that AI's most significant impact on cybercrime will be in reorganizing and automating existing criminal services, a concept dubbed 'Cybercrime as a Servant.' Rather than creating novel attacks, AI will act as a middle manager, coordinating services from the criminal underground and dramatically accelerating attack timelines, making detection and response more difficult for defenders.
- [Unit 42 Details PPLhost PoC for Windows PPL Bypass and EDR Tampering](https://cyber.netsecops.io/articles/unit-42-details-pplhost-poc-for-windows-ppl-bypass-and-edr-tampering/) (high)
  Palo Alto Networks' Unit 42 has published research on a new post-exploitation technique that bypasses the Windows Protected Process Light (PPL) security feature. The researchers created a proof-of-concept tool named PPLhost, which uses two novel methods—'Bring Your Own Vulnerable Service DLL' (BYOVSDLL) and a 'Custom Service Routine'—to achieve code execution within a PPL-protected process. This allows an attacker who has already gained administrative privileges to tamper with or disable Endpoint Detection and Response (EDR) products and access credentials stored in the LSASS process. Microsoft was notified but stated the technique does not cross a security servicing boundary as it requires prior administrative access. The findings provide crucial insights for defenders to detect advanced service manipulation techniques.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-12-02/
