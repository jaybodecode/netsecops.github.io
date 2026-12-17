# Critical Exploits, Supply Chain Breaches, and PHP Updates Dominate Cybersecurity News

**Published:** 2026-12-17 | **Articles:** 7

**Critical Vulnerabilities Under Active Exploitation:**

*   **Cisco ASA & FTD Firewalls RCE (CVE-2026-131524):** Cisco has issued a warning about a critical, unauthenticated remote code execution vulnerability (CVSS 10.0) in its Secure Firewall ASA and FTD software, which is actively being exploited. This flaw allows for root privilege escalation and complete device takeover, prompting CISA to add it to its KEV catalog with a mandate for urgent patching.
*   **CISA Adds 22 Exploited Flaws to KEV Catalog:** The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has incorporated 22 newly identified vulnerabilities into its Known Exploited Vulnerabilities (KEV) catalog, indicating active exploitation. The list includes 12 critical flaws affecting major vendors like Cisco, SAP, and Fortinet, with federal agencies facing an urgent remediation deadline of December 19, 2026.

**New Threats and Advisories:**

*   **'RandReaper' UEFI Wiper:** Security researchers have discovered 'RandReaper,' a new destructive UEFI wiper malware written in Rust, attributed to a suspected Iran-aligned group named 'Rusty Boots.' The wiper was used in an attack against an Israeli firm, aiming to render systems unbootable, though it lacked a mechanism to bypass UEFI Secure Boot.
*   **PHP Security Update:** The PHP development team has released critical security updates for all supported branches, addressing 15 vulnerabilities, including five critical flaws. Notably, a SQL injection bug (CVE-2026-151070) with a CVSS score of 9.3 is patched, alongside several memory corruption issues, urging administrators to update to the latest versions.

**Supply Chain and Infrastructure Disruptions:**

*   **Julia Language CI/CD Systems Breached:** The Julia programming language project has experienced its second supply chain security breach of 2026, compromising its CI systems and exposing sensitive credentials like AWS access keys and PyPI tokens. The breach stemmed from a reused and inadvertently leaked secret-sealing key.
*   **Cyberattack Cripples Omaha and Douglas County:** A significant cyberattack has disrupted the shared IT infrastructure of Omaha and Douglas County, Nebraska, forcing office closures and a return to manual processes. The FBI is involved in the ongoing criminal investigation, with service restoration expected to take days or weeks.

**Industry and Funding News:**

*   **Plumber Raises $2M for CI/CD Security:** Cybersecurity startup Plumber has secured $2 million in seed funding to develop a security posture management platform for CI/CD pipelines. The company aims to combat software supply chain attacks, particularly those involving AI coding agents, by offering a 'zero-trust agent for code'.

## Articles in this publication
- [Cisco Warns of Actively Exploited CVSS 10.0 RCE in ASA & FTD Firewalls](https://cyber.netsecops.io/articles/cisco-firewall-critical-rce-vulnerability-actively-exploited/) (critical)
  Cisco has disclosed a critical, unauthenticated remote code execution vulnerability, CVE-2026-131524, affecting its Secure Firewall ASA and FTD software. The flaw carries the maximum CVSS score of 10.0 and is being actively exploited in the wild. A successful attack allows a remote actor to execute arbitrary code with root privileges, enabling a complete takeover of the device. CISA has added the vulnerability to its Known Exploited Vulnerabilities (KEV) catalog, mandating urgent patching for federal agencies.
- [New 'RandReaper' UEFI Wiper Attributed to Iran-Aligned Group 'Rusty Boots'](https://cyber.netsecops.io/articles/randreaper-uefi-wiper-targets-israeli-firm-iran-aligned-group-suspected/) (high)
  Security researchers have uncovered a new destructive UEFI wiper malware named 'RandReaper.' Written in Rust, the wiper was used in an attack against an Israeli construction and manufacturing firm with ties to the defense industry. The attack, which aimed to render systems unbootable, is attributed to a newly identified, suspected Iran-aligned threat actor dubbed 'Rusty Boots.' While the wiper's objective was sophisticated, researchers noted its execution was flawed, as it lacked a mechanism to bypass UEFI Secure Boot.
- [PHP Issues Critical Security Update for 15 Flaws, Including 5 Critical](https://cyber.netsecops.io/articles/php-critical-security-update-patches-15-vulnerabilities/) (high)
  The PHP development team has released security updates for all supported branches, addressing 15 vulnerabilities. The patches fix five critical flaws, including a SQL injection bug (CVE-2026-151070) with a CVSS score of 9.3, as well as several memory corruption issues. While the most severe vulnerabilities require non-default server configurations to be exploited, administrators are strongly urged to update to the latest versions (8.6.1, 8.5.14, 8.4.29, 8.3.38, and 8.2.37) to mitigate all risks.
- [CISA Adds 22 Exploited Flaws to KEV Catalog, Mandates Urgent Patching](https://cyber.netsecops.io/articles/cisa-adds-22-exploited-vulnerabilities-to-kev-catalog/) (critical)
  The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has added 22 new vulnerabilities to its Known Exploited Vulnerabilities (KEV) catalog, signaling that all are under active exploitation. The list includes 12 critical flaws impacting widely used products from Cisco, SAP, and Fortinet. In accordance with Binding Operational Directive (BOD) 26-04, federal agencies are now required to remediate these vulnerabilities, with an urgent deadline of December 19, 2026, for the most critical ones.
- [Julia Language CI/CD Systems Breached, Exposing Cloud and PyPI Keys](https://cyber.netsecops.io/articles/julia-language-ci-cd-breach-leaks-aws-pypi-keys/) (high)
  The Julia programming language project has disclosed its second supply chain security breach of 2026, where attackers compromised its Continuous Integration (CI) systems. The threat actor stole sensitive credentials, including AWS access keys and PyPI publishing tokens. The root cause was a critical failure in secrets management: a secret-sealing key that was compromised in a May 2026 incident was reused and had been inadvertently leaked in public build logs, allowing attackers to decrypt and use active CI secrets.
- [Cyberattack Cripples Omaha and Douglas County, Forcing Office Closures](https://cyber.netsecops.io/articles/cyberattack-disrupts-omaha-douglas-county-government-systems/) (high)
  A significant cyberattack has disrupted the shared IT infrastructure of the City of Omaha and Douglas County, Nebraska, forcing the closure of some government offices and a reversion to manual, paper-based processes. The attack, which began on December 13, is being treated as an active criminal investigation involving the FBI. Officials have warned that full restoration of services could take days or weeks, and have not disclosed the nature of the attack or whether a ransom was demanded.
- [CI/CD Security Startup Plumber Raises $2M to Combat Supply Chain Attacks](https://cyber.netsecops.io/articles/plumber-raises-2m-seed-funding-to-secure-ci-cd-pipelines/) (informational)
  Cybersecurity startup Plumber has announced a $2 million seed funding round led by OVNI Capital. The company is developing a security posture management platform specifically for CI/CD pipelines, aiming to address the escalating threat of software supply chain attacks. Plumber's founders highlight the growing risk from AI coding agents, which are increasingly responsible for pipeline changes, and aim to provide a 'zero-trust agent for code' to secure the software development lifecycle.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-12-17/
