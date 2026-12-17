# Cyberattack Cripples Omaha and Douglas County, Forcing Office Closures

**Severity:** high | **Category:** Cyberattack,Incident Response,Regulatory | **Updated:** 2026-12-17 | **Reading time:** 4 min

A significant cyberattack has disrupted the shared IT infrastructure of the City of Omaha and Douglas County, Nebraska, forcing the closure of some government offices and a reversion to manual, paper-based processes. The attack, which began on December 13, is being treated as an active criminal investigation involving the FBI. Officials have warned that full restoration of services could take days or weeks, and have not disclosed the nature of the attack or whether a ransom was demanded.

## Executive Summary
Beginning on December 13, 2026, the **[City of Omaha](https://www.cityofomaha.org/)** and **Douglas County**, Nebraska, have been responding to a major cyberattack that has crippled their shared government IT systems. The attack targeted the Douglas Omaha Technology Commission (DOTComm), the agency providing IT services to approximately 70 local government entities. The incident has caused widespread disruption, forcing the closure of public offices, including the health department, and compelling departments like police booking to revert to paper-based operations. The **[FBI](https://www.fbi.gov)** is involved in what officials have described as an "active criminal investigation." Full service restoration is expected to be a prolonged process, potentially taking weeks.

## Incident Timeline
*   **December 13, 2026**: The cyberattack begins, targeting the DOTComm infrastructure.
*   **December 16, 2026**: The impact becomes severe enough to force the closure of several city and county government offices. Officials hold a press conference to inform the public.
*   **Ongoing**: Restoration efforts are underway, but officials warn of a staggered recovery that could take days or weeks.

## Response Actions
In response to the attack, city and county officials have taken several steps:

*   **Public Notification**: Officials held a press conference to inform the public of the disruptions and advise them to call ahead before visiting government facilities.
*   **Office Closures**: Non-essential offices and those unable to operate without IT systems were closed to the public.
*   **Manual Processes**: Departments have reverted to manual, paper-based systems to continue providing essential services where possible.
*   **Investigation**: A multi-agency criminal investigation has been launched, involving local, state, and federal law enforcement, including the **FBI**.
*   **Containment and Recovery**: DOTComm is working to contain the threat and restore systems. The CIO, Derek Kruse, has emphasized that the recovery will be gradual to ensure systems are brought back online securely.

## Technical Findings
Officials have been tight-lipped about the technical details of the attack, citing the ongoing criminal investigation. They have not confirmed the type of attack (e.g., ransomware, wiper) or whether a ransom demand was made. However, the nature of the disruption—crippling everything from computers to printers across multiple departments—is highly characteristic of a ransomware attack where servers and endpoints are encrypted en masse ([`T1486 - Data Encrypted for Impact`](https://attack.mitre.org/techniques/T1486/)). The CIO's comment that attackers' tools have been "supersized" by AI suggests they may be facing a sophisticated adversary using modern techniques for intrusion and lateral movement.

## Impact Assessment
The cyberattack has had a significant impact on the provision of public services to the residents of Omaha and Douglas County. The closure of offices and the reversion to slower, manual processes directly affect citizens attempting to access services like general assistance or public health resources. The attack also carries a significant financial cost, including the expense of the investigation, remediation, system restoration, and potential overtime for staff. The long recovery timeline suggests the damage may be extensive, possibly requiring a complete rebuild of certain parts of the IT infrastructure. This incident underscores the vulnerability of local governments, which are often high-value targets for cybercriminals due to their critical role and potentially limited cybersecurity budgets.

## Lessons Learned
While the investigation is ongoing, several preliminary lessons can be drawn:

*   **Shared Services Risk**: The attack on the shared DOTComm service demonstrates the cascading impact of a single point of failure. The compromise of a central IT provider affected dozens of dependent government entities.
*   **Operational Resilience**: The need for robust business continuity and disaster recovery plans that account for a complete loss of IT systems is paramount. The ability of departments to revert to paper processes, while inefficient, is a critical part of this resilience.
*   **Proactive Defense**: The incident highlights the need for continuous investment in proactive cybersecurity measures, including network segmentation, robust monitoring, and regular security assessments, to prevent such widespread compromises.

## Mitigation Recommendations
To prevent and respond to similar incidents, local governments should prioritize the following:

1.  **Network Segmentation**: Implement strong network segmentation to limit an attacker's ability to move laterally. Critical services should be isolated from each other to contain the blast radius of an attack. This is a core principle of **[D3FEND's Network Isolation (D3-NI)](https://d3fend.mitre.org/technique/d3f:NetworkIsolation)**.
2.  **Immutable Backups**: Maintain multiple, tested backups of all critical systems, with at least one copy stored offline or in an immutable format, protected from encryption by ransomware. This is the most critical component of recovery.
3.  **Incident Response Plan**: Develop and regularly test a comprehensive incident response plan that includes communication strategies, roles and responsibilities, and playbooks for various scenarios, including ransomware.
4.  **Endpoint and Network Monitoring**: Deploy and properly configure EDR solutions and network monitoring tools to detect early signs of compromise, such as unusual lateral movement, credential dumping, or connections to known malicious infrastructure. This aligns with **[D3FEND's Process Analysis (D3-PA)](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis)**.

**Tags:** cyberattack, omaha, nebraska, government, incident response, ransomware

## Sources
- [nebraskapublicmedia.org](https://nebraskapublicmedia.org/en/news/news-articles/a-cyberattack-seized-the-city-of-omaha-experts-say-theyre-increasingly-common/) — Nebraska Public Media
- [therecord.media](https://therecord.media/omaha-and-county-offices-closed-cyberattack) — The Record
- [kfab.iheart.com](https://kfab.iheart.com/featured/kfab-local-news/content/2026-12-16-omaha-and-douglas-county-governments-forge-on-after-cyberattack/)
- [mlq.ai](https://mlq.ai/news/omaha-and-douglas-county-close-offices-as-cyberattack-cuts-phones/)
- [kios.org](https://www.kios.org/2026-12-16/kios-fm-local-news-for-wednesday-12-16-26)
- [youtube.com](https://www.youtube.com/watch?v=791n-ADqX30) — YouTube

---
Source: https://cyber.netsecops.io/articles/cyberattack-disrupts-omaha-douglas-county-government-systems/
