# Multiple Ransomware Groups Claim New Victims in Ongoing Attacks

**Severity:** high | **Category:** Ransomware,Data Breach,Threat Actor | **Updated:** 2026-12-16 | **Reading time:** 5 min

A fresh wave of ransomware attacks has been disclosed, with several prominent groups listing new victims on their data leak sites on December 16, 2026. The Play ransomware group targeted a la mode, a US software provider. The Rhysida gang claimed attacks on a Dutch design firm and a Brazilian cargo company. The notorious LockBit group hit US e-bike manufacturer Aventon Bikes. Additionally, a newly identified actor, Syntax, has emerged, claiming an attack on US law firm Becker Lawyers. Other victims include Bahrain Specialist Hospital (by SANGUIS) and a Dutch food distributor (by Payload), underscoring the relentless and widespread nature of the global ransomware threat.

## Executive Summary
On December 16, 2026, multiple ransomware groups updated their data leak sites with new victims, demonstrating the continuous and widespread nature of the ransomware-as-a-service (RaaS) ecosystem. Prominent threat actors including **Play**, **[Rhysida](https://malpedia.caad.fkie.fraunhofer.de/actor/rhysida)**, and **[LockBit](https://attack.mitre.org/groups/G0116/)** have claimed responsibility for attacks on organizations across the United States, Europe, and South America. A new ransomware group calling itself **Syntax** has also surfaced, adding a US law firm to its list of victims. The targeted industries are diverse, spanning software, legal services, manufacturing, logistics, healthcare, and food distribution. This activity highlights the persistent, high-volume threat posed by numerous independent and affiliated ransomware operations conducting simultaneous campaigns globally.

---

## Threat Overview
The following is a summary of the recently disclosed ransomware victims:

- **Play Ransomware:**
  - **Victim:** a la mode LLC, a US-based real estate software provider owned by CoreLogic.
  - **Tactic:** Play is known for exploiting vulnerabilities in public-facing services and using double extortion, leaking stolen data if the ransom is not paid.

- **Rhysida Ransomware:**
  - **Victims:** ABB interieurs (a Dutch interior design firm) and Aereo Leste Cargas (a Brazilian cargo company).
  - **Tactic:** Rhysida often targets organizations in various sectors and has been linked to attacks on healthcare and education.

- **LockBit Ransomware:**
  - **Victim:** Aventon Bikes Inc., a US-based electric bike manufacturer.
  - **Tactic:** LockBit remains one of the most prolific RaaS operations, known for its sophisticated encryptor and broad network of affiliates.

- **Syntax (New Actor):**
  - **Victim:** Becker Lawyers, a multi-practice US law firm.
  - **Tactic:** As a new group, Syntax's TTPs are still being analyzed, but its emergence on the scene with a law firm as a victim indicates a focus on data-rich targets.

- **Other Actors:**
  - **SANGUIS:** Claimed an attack on Bahrain Specialist Hospital.
  - **Payload:** Targeted Bickery Food Group B.V., a Dutch food distributor.

This constant stream of victims posted on leak sites is a core component of the double extortion model, used to pressure victims into paying the ransom demand to prevent public data release.

---

## Technical Analysis
While specific TTPs for each of these individual breaches are not detailed, ransomware groups generally follow a common attack lifecycle. Based on the known behaviors of groups like LockBit and Play, the attacks likely involved:

1.  **Initial Access:** Gained through various methods, including exploiting unpatched vulnerabilities in public-facing infrastructure (e.g., VPNs, RDP) (**[T1190 - Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)**), phishing campaigns (**[T1566 - Phishing](https://attack.mitre.org/techniques/T1566/)**), or purchasing access from initial access brokers.
2.  **Execution and Persistence:** Deployment of legitimate remote access tools like **[Cobalt Strike](https://attack.mitre.org/software/S0154/)** or AnyDesk to maintain control and move through the network. Persistence is often established via scheduled tasks or new services (**[T1543.003 - Windows Service](https://attack.mitre.org/techniques/T1543/003/)**).
3.  **Privilege Escalation and Discovery:** Use of tools like **[Mimikatz](https://attack.mitre.org/software/S0002/)** to dump credentials and escalate privileges. Attackers then map out the internal network, identifying domain controllers, file servers, and backup systems.
4.  **Data Exfiltration:** Before encryption, large volumes of sensitive data are exfiltrated to attacker-controlled cloud storage to be used in the double extortion scheme (**[T1537 - Transfer Data to Cloud Account](https://attack.mitre.org/techniques/T1537/)**).
5.  **Impact:** The ransomware payload is deployed across the network, encrypting critical systems and leaving a ransom note (**[T1486 - Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/)**). Often, backups are also targeted and deleted to prevent recovery (**[T1490 - Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/)**).

---

## Impact Assessment
The impact on the named victims is severe, resulting in business disruption, potential data loss, and significant financial and reputational damage. For organizations like Becker Lawyers and a la mode, the exfiltration of sensitive client data and intellectual property poses a particularly grave threat, potentially leading to legal liability and loss of competitive advantage. The attack on Bahrain Specialist Hospital highlights the ongoing risk to the healthcare sector, where downtime can have life-threatening consequences. This wave of attacks demonstrates that no industry is immune and that the RaaS model enables a continuous, high-tempo threat environment.

---

## IOCs — Directly from Articles
No specific Indicators of Compromise were provided in the source material.

---

## Detection & Response
- **EDR and SIEM Monitoring:** Monitor for common ransomware TTPs, such as the execution of `vssadmin.exe delete shadows`, disabling of security tools, and mass file modification/encryption. This aligns with **[D3-PA: Process Analysis](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis)**.
- **Network Egress Monitoring:** Look for large, unexpected data transfers to cloud storage providers or other unusual external destinations. This is a key indicator of data exfiltration before the final encryption stage and is a form of **[D3-OTF: Outbound Traffic Filtering](https://d3fend.mitre.org/technique/d3f:OutboundTrafficFiltering)**.
- **Decoy Accounts and Files:** Use decoy accounts (honeypots) and canary files on file shares. Any access or modification of these assets should trigger a high-priority alert, as it indicates active reconnaissance or encryption. This is an application of **[D3-DO: Decoy Object](https://d3fend.mitre.org/technique/d3f:DecoyObject)**.

---

## Mitigation
1.  **Patch Management:** Aggressively patch internet-facing systems and critical vulnerabilities, especially those known to be exploited by ransomware groups (e.g., in VPNs, firewalls, and email servers).
2.  **Multi-Factor Authentication (MFA):** Enforce MFA on all remote access solutions (VPN, RDP), email accounts, and critical internal systems to prevent credential-based attacks.
3.  **Network Segmentation:** Segment the network to prevent ransomware from spreading laterally from workstations to critical servers and backup systems.
4.  **Immutable Backups:** Maintain multiple, tested backups, with at least one copy stored offline or in an immutable format, ensuring it cannot be deleted or encrypted by attackers.

**Tags:** Ransomware, Data Leak, Double Extortion, Play Ransomware, LockBit, Rhysida

## Sources
- [breachsense.com](https://www.breachsense.com/breaches/) — BreachSense

---
Source: https://cyber.netsecops.io/articles/play-rhysida-lockbit-and-syntax-ransomware-groups-claim-new-victims/
