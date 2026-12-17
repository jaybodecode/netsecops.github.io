# Ransomware Attacks Surge 60% in 2026 as Victim Payments Fall

**Severity:** informational | **Category:** Threat Intelligence,Ransomware | **Updated:** 2026-12-11 | **Reading time:** 4 min

Ransomware attacks surged by 60% in 2026, with over 10,000 victims posted on leak sites, according to a new report from Orange Cyberdefense. Despite the increase in volume, the rate of ransom payments has plummeted from 50% to below 21%. A separate Sophos report on the manufacturing sector shows a tactical shift, with 77% of attacks now originating from identity compromises like phishing, up from 66% last year, while vulnerability exploitation has decreased.

## Executive Summary
Two new reports published on December 10, 2026, paint a complex picture of the 2026 ransomware landscape. A report from **[Orange Cyberdefense](https://orangecyberdefense.com/global/)** reveals a 60% surge in the number of ransomware victims posted on dark web leak sites, exceeding 10,000 by year-end. This explosion in attack volume is contrasted by a sharp decline in the willingness of victims to pay, with payment rates falling from 50% to under 21%. Meanwhile, a report from **[Sophos](https://www.sophos.com)** focusing on the manufacturing sector highlights a significant tactical shift by attackers. Identity-based attacks, such as phishing and compromised credentials, are now the root cause of 77% of incidents in this sector, while attacks leveraging software vulnerabilities have declined. This indicates a move towards exploiting human factors and identity management weaknesses over purely technical flaws.

---

## Threat Overview
### Macro Trends (Orange Cyberdefense)
- **Attack Volume:** A 60% increase in publicly named victims from 2025 to 2026. The total number of victims recorded between January and September 2026 (7,515) had already surpassed the full-year total for 2025.
- **Payment Rate:** A dramatic drop in ransom payments, with fewer than 21% of victims paying, down from 50% previously. This may be due to better backups, law enforcement actions, and a refusal to fund criminal enterprises.
- **Geographic Shift:** Attacks on European victims nearly doubled. The share of victims in the US and Canada fell from 67% to 49%, while emerging markets grew from 10% to 19%.
- **Threat Actor Ecosystem:** The number of active ransomware groups grew from 114 in 2025 to 151 in 2026, indicating a thriving and competitive criminal market.

### Sector-Specific Trends: Manufacturing (Sophos)
- **Initial Access Vector Shift:**
  - **Identity-based attacks** ([`T1566 - Phishing`](https://attack.mitre.org/techniques/T1566/), [`T1078 - Valid Accounts`](https://attack.mitre.org/techniques/T1078/)) are now the root cause of 77% of attacks, up from 66% in 2025.
  - **Exploited vulnerabilities** ([`T1190 - Exploit Public-Facing Application`](https://attack.mitre.org/techniques/T1190/)) as the root cause fell from 32% to 21%.
- **Encryption Rate:** The rate of successful data encryption in attacks on manufacturing rose from 40% in 2025 to 51% in 2026, suggesting attackers are becoming more effective once inside a network.
- **Recovery Cost:** The average recovery cost for manufacturing firms was $1.25 million, the lowest of any sector surveyed.

---

## Impact Assessment
The data indicates that while ransomware remains a high-volume threat, defender strategies are evolving. The falling payment rate is a positive sign, suggesting that investments in resilience, such as immutable backups and incident response planning, are paying off. However, the 60% increase in attacks means the overall risk remains incredibly high.

The tactical shift towards identity-based attacks is a critical finding for security teams. It shows that attackers are finding it easier or more profitable to trick people or abuse stolen credentials than to find and exploit software flaws. This puts a premium on security awareness training, phishing-resistant multi-factor authentication (MFA), and identity and access management (IAM) controls.

For the manufacturing sector, the lower recovery cost may reflect a higher tolerance for downtime or more effective use of operational technology (OT) segmentation and recovery plans. However, the rising encryption rate is a worrying counter-signal.

---

## Detection & Response
- **Focus on Identity:** Security monitoring must be heavily weighted towards identity-based threats. This includes monitoring for impossible travel, suspicious MFA push notifications, and anomalous credential usage.
- **Behavioral Analytics:** Deploy User and Entity Behavior Analytics (UEBA) to detect when a valid account begins acting anomalously, which could indicate it has been compromised.
- **Endpoint Detection:** EDR remains crucial for detecting the later stages of a ransomware attack, such as the execution of discovery commands, disabling of security tools, and the final encryption process.

---

## Mitigation
1.  **Phishing-Resistant MFA:** The single most effective control against identity-based attacks. Prioritize the rollout of FIDO2/WebAuthn or similar technologies for all users, especially privileged ones.
2.  **Security Awareness Training:** Continuous training to help employees recognize and report phishing attempts is essential. This should be coupled with regular, realistic phishing simulations.
3.  **Identity and Access Management (IAM):** Enforce the principle of least privilege. Regularly review account permissions and disable stale accounts. Implement robust controls around privileged access management (PAM).
4.  **Immutable Backups:** The falling payment rate is likely tied to improved backup strategies. Ensure backups are offline, immutable, and regularly tested to guarantee restorability. This removes the attacker's primary leverage in an encryption-based attack.

**Tags:** Ransomware, Threat Intelligence, Statistics, Orange Cyberdefense, Sophos, Phishing, Identity, Manufacturing

## Sources
- [Ransomware Victims Surge 60% in 2026 as Payments Fall](https://www.infosecurity-magazine.com/news/ransomware-attacks-up-sharp-drop/) — Infosecurity Magazine (2026-12-10)
- [The State of Ransomware in Manufacturing and Production 2026](https://www.sophos.com/en-us/blog/the-state-of-ransomware-in-manufacturing-and-production-2026) — Sophos

---
Source: https://cyber.netsecops.io/articles/ransomware-attacks-surge-60-percent-in-2026-as-victim-payments-decline/
