# Critical IIS Flaw Exploited, Nestlé Breach Details Emerge, AI Cybercrime Forecast

**Published:** 2026-12-10 | **Articles:** 5

**Critical Vulnerabilities Under Active Exploitation:**

*   **Critical 'NemesIIS' flaw in Microsoft IIS under widespread attack:** Mass exploitation of the NemesIIS vulnerability (CVE-2026-142748) has intensified, with over 3,000 servers compromised. Attackers are deploying web shells, cryptominers, and Cobalt Strike, with threat actors targeting ASP.NET machine keys for persistence. CISA added the flaw to its KEV catalog, and organizations should assume compromise for unpatched internet-facing IIS servers.
*   **Microsoft's December Patch Tuesday fixes 1,329 flaws:** The December update addresses 1,330 CVEs, including 108 critical flaws. The Exchange Server spoofing vulnerability (CVE-2026-145693) has a CVSS score of 9.3, and older Exchange Server versions will not receive a fix, necessitating migration. The Azure API Management flaw (CVE-2026-139934) affects 'Classic' tiers.

**Data Breaches and Sophisticated Threats:**

*   **Nestlé confirms data breach as two rival groups claim credit:** Investigations confirm the Emperador ransomware group used a custom tool, 'SystemKiller,' to disable EDR solutions. The breach compromised nearly one million employee records, ID photos, benefits records, and millions of payment-related log messages.
*   **Emperador Ransomware Uses 'SystemKiller' Tool to Disable EDR Products:** The Emperador ransomware group is employing a kernel-level tool named 'SystemKiller' to neutralize endpoint security. This tool utilizes a 'Bring Your Own Vulnerable Driver' technique to gain kernel privileges and terminate security processes from various vendors.

**Future Threat Landscape:**

*   **AI to Make Sophisticated, Personalized Cybercrime Cheaper in 2027:** Gen Threat Labs predicts that AI will enable sophisticated, personalized attacks at scale, making them economically viable. Personal AI assistants are expected to become a primary target for scammers, acting as compromised intermediaries.

## Articles in this publication
- [Critical 'NemesIIS' flaw in Microsoft IIS under widespread attack](https://cyber.netsecops.io/articles/critical-microsoft-iis-vulnerability-nemesiis-under-active-exploitation/) (critical)
  A critical remote code execution vulnerability in Microsoft's .NET Framework, CVE-2026-142748 or 'NemesIIS,' is being actively exploited just hours after its disclosure. The flaw, affecting Internet Information Services (IIS), allows unauthenticated attackers to gain full control of servers. The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has added the vulnerability to its Known Exploited Vulnerabilities (KEV) catalog, mandating immediate patching for federal agencies. Security researchers report thousands of servers have already been compromised, with attackers deploying Cobalt Strike and stealing sensitive configuration data.
- [Microsoft's December Patch Tuesday fixes 1,329 flaws](https://cyber.netsecops.io/articles/microsoft-december-2026-patch-tuesday-fixes-1329-vulnerabilities/) (high)
  Microsoft's final Patch Tuesday for 2026 is one of the largest on record, addressing 1,329 CVEs across its product portfolio, including Windows, Office, SQL Server, and Azure. The update includes patches for 107 critical vulnerabilities and 79 remote code execution flaws. Notably, two vulnerabilities are already under active exploitation: an Azure API Management flaw (CVE-2026-139934) and an Exchange spoofing vulnerability (CVE-2026-145693). While the Azure issue was remediated on the backend, a full patch for the Exchange zero-day is still pending, with Microsoft providing mitigations in the interim.
- [Nestlé confirms data breach as two rival groups claim credit](https://cyber.netsecops.io/articles/nestle-confirms-data-breach-as-two-hacker-groups-claim-attack/) (high)
  Swiss food giant Nestlé has confirmed it is investigating a cybersecurity incident after two separate hacker groups claimed responsibility for a breach. The 'Emperador' ransomware gang alleges it stole 51 GB of data and is demanding an $80 million ransom. Simultaneously, a data theft group known as 'The Cabal' claims to have exfiltrated nearly one million records from Nestlé's Microsoft Entra ID. Nestlé has stated the incident is contained and business operations are unaffected, but has not clarified whether the claims from the two groups are related.
- [Emperador Ransomware Uses 'SystemKiller' Tool to Disable EDR Products](https://cyber.netsecops.io/articles/systemkiller-tool-lets-emperador-ransomware-disable-edr-products/) (high)
  The Emperador ransomware group is deploying a sophisticated kernel-level tool named 'SystemKiller' to neutralize endpoint security solutions before encryption. The tool uses a 'Bring Your Own Vulnerable Driver' (BYOVD) technique, leveraging a legitimate, Microsoft-signed driver to gain kernel privileges. It can terminate processes associated with 30 different security vendors, including CrowdStrike, SentinelOne, and Microsoft Defender, effectively blinding defenses and enabling the ransomware to execute unimpeded.
- [AI to Make Sophisticated, Personalized Cybercrime Cheaper in 2027](https://cyber.netsecops.io/articles/ai-to-make-sophisticated-cybercrime-cheaper-in-2027/) (informational)
  In its 2027 predictions, Gen Threat Labs warns that artificial intelligence will fundamentally reshape the cybercrime landscape by making sophisticated, personalized attacks economically viable at a massive scale. Researchers predict that personal AI assistants will become a primary target for scammers, acting as a compromised 'inside man' with access to sensitive user data and the ability to perform actions on their behalf. This evolution will necessitate a shift in consumer cybersecurity strategies.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-12-10/
