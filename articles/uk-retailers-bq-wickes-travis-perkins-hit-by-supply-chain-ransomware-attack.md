# UK Retailers Hit by Supply Chain Ransomware Attack via IT Supplier

**Severity:** high | **Category:** Supply Chain Attack,Ransomware,Cyberattack | **Updated:** 2026-12-11 | **Reading time:** 5 min

Three major UK retailers—B&Q, Wickes, and Travis Perkins—experienced prolonged website outages due to a suspected supply chain ransomware attack. The 'n0n' ransomware group claimed responsibility, with evidence pointing to a single compromise at a shared IT supplier responsible for services like chatbots. The incident highlights the cascading risk of third-party compromises in the retail sector.

## Executive Summary
Three major UK home improvement and building supply retailers—**B&Q**, **Wickes**, and **Travis Perkins**—suffered significant, multi-day website outages starting around December 9, 2026. The disruption is attributed to a coordinated supply chain ransomware attack originating from a single, shared IT supplier. The emerging ransomware group **n0n** has claimed responsibility for the incident. The attack appears to have compromised a third-party provider responsible for services such as retail chatbots, leading to the exfiltration of shopper queries and conversations. This event underscores the significant operational risk posed by supply chain vulnerabilities, where a single breach can simultaneously impact multiple major brands.

---

## Threat Overview
- **Victims:** **B&Q**, **Wickes**, **Travis Perkins**. A fourth retailer, **New Look**, also experienced a separate cyber incident around the same time.
- **Threat Actor:** **n0n** (a ransomware group that reportedly emerged in mid-November 2026).
- **Attack Type:** Supply Chain Ransomware Attack.
- **Attack Vector:** [`T1199 - Trusted Relationship`](https://attack.mitre.org/techniques/T1199/). The attackers compromised a common IT supplier to the three main victims, rather than breaching each retailer's network individually.
- **Impact:** Prolonged website outages, disruption of online sales, and exfiltration of customer interaction data (chatbot conversations).

Security researchers at **[Sophos](https://www.sophos.com)** support the supply chain theory, noting that such an attack allows threat actors to impact multiple high-profile companies by finding and exploiting a single weak link in their shared digital ecosystem.

---

## Technical Analysis
The attack leveraged a trusted third-party relationship to cause widespread disruption. While specific technical details of the compromise at the IT supplier are not public, the attack chain likely involved the following stages:

1.  **Initial Compromise of Supplier:** The **n0n** group gained access to the IT supplier's network. The initial vector could have been phishing, exploitation of a public-facing vulnerability, or stolen credentials.
2.  **Discovery and Lateral Movement:** Once inside the supplier's network, the attackers identified the systems and services connected to the supplier's retail clients (B&Q, Wickes, Travis Perkins).
3.  **Impact on Downstream Customers:** The attackers leveraged their control over the supplier's systems to disrupt services for the connected retailers. This could have involved:
    - Deploying ransomware on the supplier's infrastructure that hosted the retailers' website components (e.g., chatbot services). ([`T1486 - Data Encrypted for Impact`](https://attack.mitre.org/techniques/T1486/))
    - Exfiltrating data managed by the supplier on behalf of the retailers. ([`T1530 - Data from Cloud Storage Object`](https://attack.mitre.org/techniques/T1530/))
    - Abusing legitimate access to disable services, causing the website outages.

The claim of stealing shopper queries and chatbot conversations strongly suggests the compromised supplier was involved in customer-facing web applications.

---

## Impact Assessment
The primary business impact was the prolonged disruption of online operations for three major retailers during a critical sales period. This leads to direct revenue loss, customer frustration, and reputational damage.

- **Operational Impact:** Websites were down or severely degraded for several days, preventing online sales and customer service interactions.
- **Data Impact:** The exfiltration of customer chatbot conversations, while perhaps not containing financial data, represents a breach of customer privacy and could expose sensitive personal queries or complaints.
- **Systemic Risk:** This incident demonstrates the systemic risk within the retail sector, where multiple competing brands may unknowingly share a dependency on a single, vulnerable IT provider. The compromise of one supplier can trigger a sector-wide event.

The **n0n** group's claim, though the data had not yet been leaked, follows the double-extortion model: disrupt operations and threaten to leak stolen data to pressure victims into paying a ransom.

## IOCs — Directly from Articles
No specific file hashes, IP addresses, or domains were provided in the source articles.

---

## Detection & Response
- **Third-Party Service Monitoring:** Retailers need to implement uptime and performance monitoring for all critical third-party services integrated into their websites. An outage or severe degradation in a supplier's service should trigger an immediate security incident investigation.
- **Log Aggregation:** Ingest logs from third-party services (where possible via API) into a central SIEM to correlate supplier activity with internal events.
- **Incident Response Planning:** Incident response plans must include specific playbooks for supply chain incidents, outlining steps for communicating with the vendor, isolating affected services, and managing customer communications.

---

## Mitigation
1.  **Thorough Vendor Due Diligence:** Go beyond questionnaires. Conduct technical security assessments of critical IT suppliers. Request and review third-party audit reports (e.g., SOC 2 Type II) to validate their security controls.
2.  **Architectural Resilience:** Design websites and applications to be resilient to third-party service failures. Critical functionality (e.g., checkout) should not have a hard dependency on non-essential services (e.g., a chatbot). The site should degrade gracefully rather than failing completely.
3.  **Contractual Obligations:** Ensure supplier contracts include strong security requirements, such as immediate notification of security incidents, defined service level agreements (SLAs) for security, and right-to-audit clauses.
4.  **Data Minimization:** When integrating with third parties, share the absolute minimum amount of data necessary for the service to function. Avoid sharing sensitive customer data with non-essential service providers.

**Tags:** Ransomware, Supply Chain Attack, n0n, Retail, UK, B&Q, Wickes, Travis Perkins, Cyberattack

## Sources
- [UK retailers face outages amid ransomware attack claims](https://www.scworld.com/brief/major-uk-retailers-face-website-outages-amid-suspected-ransomware-attack) — SC Magazine (2026-12-11)
- [B&Q, Wickes and Travis Perkins websites go down after apparent cyber-attack](https://www.theguardian.com/business/2026/dec/11/bq-wickes-travis-perkins-websites-cyber-attack-hack) — The Guardian (2026-12-11)

---
Source: https://cyber.netsecops.io/articles/uk-retailers-bq-wickes-travis-perkins-hit-by-supply-chain-ransomware-attack/
