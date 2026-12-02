# CyberAv3ngers Escalates ICS Attacks on Water and Energy Sectors

**Severity:** high | **Category:** Cyberattack,Threat Actor,Industrial Control Systems | **Updated:** 2026-12-01 | **Reading time:** 12 min

A detailed analysis by Unit 42 reveals the threat group CyberAv3ngers (TGR-STA-1128) has significantly evolved its attack methodology, moving beyond simple defacements to the direct manipulation of industrial control systems. The group is actively targeting internet-exposed PLCs in water, wastewater, and energy organizations in the U.S. and UK. This escalation, which includes modifying safety and control logic, marks a shift to more dangerous, hands-on-keyboard attacks that could have serious physical consequences for critical infrastructure operations.

## Executive Summary

Security researchers have identified a sustained and evolving campaign by the threat actor group **[CyberAv3ngers](https://attack.mitre.org/groups/G1022/)** (also tracked as TGR-STA-1128 and Storm-0784), targeting critical infrastructure in the United States and the United Kingdom. Analysis from **[Palo Alto Networks](https://www.paloaltonetworks.com/)**' **[Unit 42](https://unit42.paloaltonetworks.com/)**, in partnership with **[Siemens ProductCERT](https://new.siemens.com/global/en/products/services/cert.html)**, shows the group has progressed from opportunistic HMI defacements to the direct manipulation of safety and control logic within Industrial Control Systems (ICS). The campaign relies on exploiting internet-exposed Programmable Logic Controllers (PLCs), allowing attackers to interfere with physical processes in the water, wastewater, and energy sectors. This escalation, combined with the actor's deliberate pre-positioning of infrastructure, raises significant concerns about the potential for cyber-physical incidents.

---

## Threat Overview

The campaign, observed over an 18-month period, marks a dangerous evolution in the tactics of **CyberAv3ngers**. Previously known for ideological defacements on HMI screens in late 2023, the actor now engages in direct, hands-on-keyboard interference with the operational technology (OT) that governs physical processes. The core of the attack vector is the exploitation of network misconfigurations that leave PLCs and other OT endpoints directly accessible from the internet, a technique tracked by MITRE as [`T0883 - Internet-Accessible Device`](https://attack.mitre.org/techniques/T0883/).

Once connected to an exposed device, the threat actor has demonstrated the ability to:
- Manipulate control logic.
- Degrade or disable alarm mechanisms.
- Induce a loss of view and control for legitimate operators.

According to a **[CISA](https://www.cisa.gov)** advisory (CSA AA26-097A), this activity poses serious physical safety risks. The attacks are no longer opportunistic but are part of a methodical, multi-vendor campaign targeting internet-exposed devices from major manufacturers. The actor appears to use standard engineering workstation software to connect to the PLCs, making their activity harder to distinguish from legitimate maintenance.

---

## Technical Analysis

**CyberAv3ngers**' operation is characterized by long-term planning and a structured infrastructure.

### Infrastructure and Pre-positioning
The group relies on a consistent set of servers leased from European Virtual Private Server (VPS) providers, including **BelCloud** and **MivoCloud**. This repeated use of specific hosting operators across different attack waves strongly indicates a single, coordinated actor. Analysis shows this infrastructure was pre-positioned long before its use in attacks. For example, the host `88.80.150.200` was under the actor's control since at least January 2024, more than two years before public reporting.

### Tooling and Capabilities
The threat actor has expanded its capabilities from a single-vendor focus to a multi-vendor ICS tooling environment. Over an 11-week period, automated analysis of one host showed the staged assembly of capabilities for various industrial protocols, including `OPC-UA`. The actor's infrastructure was observed exposing services on numerous ports associated with industrial protocols and middleware, including:
- **Microsoft Message Queuing (MSMQ)**: Port `1801`
- **RPC helper ports**: `2103`, `2105`, `2107`
- **.NET Remoting**: Port `8082`
- **EtherNet/IP**: Port `44818`

This indicates a deliberate effort to build a versatile toolkit capable of interacting with a wide range of OT devices from different manufacturers.

### MITRE ATT&CK TTPs
The observed activity maps to the following MITRE ATT&CK techniques:

| Tactic | Technique ID | Name | Description |
|---|---|---|---|
| Reconnaissance | [`T1595.002`](https://attack.mitre.org/techniques/T1595/002/) | Vulnerability Scanning | The actor actively scans the internet to identify exposed PLCs and other vulnerable ICS devices. |
| Resource Development | [`T1583.006`](https://attack.mitre.org/techniques/T1583/006/) | Web Services | The group leases servers from European VPS providers to stage their attack infrastructure. |
| Initial Access | [`T0883`](https://attack.mitre.org/techniques/T0883/) | Internet-Accessible Device | The primary attack vector is the exploitation of PLCs and other ICS components left exposed to the public internet. |
| Initial Access | [`T1078.001`](https://attack.mitre.org/techniques/T1078/001/) | Default Credentials | Analyst assessment suggests actors likely leverage default or weak credentials to gain access to exposed devices. |
| Impact | [`T0829`](https://attack.mitre.org/techniques/T0829/) | Manipulation of Control | Attackers directly modified the control logic on PLCs, altering physical processes. |
| Impact | [`T0830`](https://attack.mitre.org/techniques/T0830/) | Manipulation of View | By altering HMI screens and disabling alarms, the actor manipulates the operator's view of the system's status. |
| Impact | [`T0850`](https://attack.mitre.org/techniques/T0850/) | Inhibit Response Function | The actor degraded alarm mechanisms, preventing operators from being notified of hazardous conditions. |

---

## Impact Assessment

The impact of this campaign extends far beyond digital intrusion. By targeting the control and safety logic of critical infrastructure in the water and energy sectors, **CyberAv3ngers** poses a direct threat to public health and safety. The manipulation of water treatment processes or the disruption of power distribution could have immediate and severe real-world consequences. The degradation of alarm systems is particularly concerning, as it blinds operators to potentially dangerous system states, increasing the likelihood of a physical incident. This evolution from nuisance-level defacement to potentially destructive attacks represents a significant escalation in the threat landscape for OT environments.

---

## IOCs — Directly from Articles
The following indicators of compromise have been associated with **CyberAv3ngers**' infrastructure.

| Type | Value | Description |
|---|---|---|
| ip_address_v4 | `88.80.150.200` | Actor-controlled host on BelCloud, active since Jan 2024. |
| ip_address_v4 | `185.225.17.225` | Actor-controlled host on MivoCloud, active as of Sept 2026. |
| ip_address_v4 | `185.82.73.175` | Bridge node linking actor infrastructure clusters. |
| ip_address_v4 | `185.82.73.176` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.177` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.178` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.179` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.180` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.181` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.182` | Part of actor's engineering workstation environment. |
| ip_address_v4 | `185.82.73.183` | Part of actor's engineering workstation environment. |

---

## Cyber Observables — Hunting Hints
Security teams may want to hunt for the following patterns to detect related activity:

| Type | Value | Description | Context |
|---|---|---|---|
| port | `1801` | Microsoft Message Queuing (MSMQ) | Monitor for unexpected inbound connections to this port on OT network segments. |
| port | `2103`, `2105`, `2107` | RPC helper ports | Monitor for external connections to these ports, which could indicate actor activity. |
| port | `44818` | EtherNet/IP for ICS | Inbound connections from the internet to this port are highly suspicious and warrant immediate investigation. |
| port | `8082` | .NET Remoting endpoint | External connections to this port could be indicative of actor staging or control. |
| log_source | `Firewall/Netflow Logs` | Inbound traffic from European VPS providers | Correlate network logs against known IP ranges for providers like BelCloud and MivoCloud. |
| network_traffic_pattern | `Unexpected external connections to PLCs` | Any direct connection from an external IP to a PLC should be treated as a potential compromise. | Review firewall, VPN, and network sensor logs for anomalous traffic patterns to the OT zone. |

---

## Detection & Response

Detecting this activity requires a defense-in-depth approach focused on both network and endpoint visibility within the OT environment.

1.  **Identify Exposed Assets**: Utilize external attack surface management tools like **Cortex Xpanse** to continuously scan for and identify internet-exposed OT devices, including PLCs, HMIs, and engineering workstations.
2.  **Network Traffic Analysis**: Implement **[D3-NTA: Network Traffic Analysis](https://d3fend.mitre.org/technique/d3f:NetworkTrafficAnalysis)**. Monitor all traffic entering and leaving the OT network. Establish a baseline of normal communication patterns and alert on deviations, especially connections from untrusted external IP addresses or to unusual ports.
3.  **Log Monitoring**: Collect and analyze logs from firewalls, VPNs, and the OT devices themselves. Look for authentication attempts from the IOCs listed above or from IP ranges associated with the identified VPS providers. 
4.  **Configuration Integrity Monitoring**: Implement file and system integrity monitoring on engineering workstations and other critical OT assets to detect unauthorized changes to control logic or software configurations. This aligns with **[D3-SFA: System File Analysis](https://d3fend.mitre.org/technique/d3f:SystemFileAnalysis)**.
5.  **Threat Hunting**: Proactively hunt for connections to the ports and IP addresses listed in the IOCs and Cyber Observables sections. Review historical network data for any past communication with the actor's infrastructure.

---

## Mitigation

Organizations can significantly reduce their risk by implementing the following controls:

1.  **Eliminate Internet Exposure**: The most critical mitigation is to ensure that no ICS/OT devices, especially PLCs, are directly accessible from the internet. Use a firewall to block all inbound traffic to the OT network that is not explicitly required and authorized. This is a core principle of **[D3-NI: Network Isolation](https://d3fend.mitre.org/technique/d3f:NetworkIsolation)**.
2.  **Network Segmentation**: Implement strict network segmentation between IT and OT environments. All communication between the two zones should be mediated through a secure gateway or DMZ, with tightly controlled access policies.
3.  **Secure Remote Access**: If remote access is necessary, use a secure, multi-factor authentication (MFA)-enabled VPN solution. Do not rely on single-factor authentication for remote access to the OT network.
4.  **Credential Hardening**: Change all default passwords on PLCs, routers, and other OT devices. Enforce a strong password policy for all accounts with access to the OT environment.
5.  **Patch Management**: Develop and implement a robust patch management program for all OT systems. While challenging in OT, it is critical to apply security updates for known vulnerabilities in a timely manner, aligning with **[D3-SU: Software Update](https://d3fend.mitre.org/technique/d3f:SoftwareUpdate)**.

**Tags:** ICS, OT, PLC, Critical Infrastructure, Water Systems, Energy Sector, Nation-State, Defacement, Control Systems, TGR-STA-1128

## Sources
- [The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting](https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/) — Unit 42 (2026-11-30)

---
Source: https://cyber.netsecops.io/articles/evolution-of-cyberav3ngers-water-and-wastewater-systems-targeting/
