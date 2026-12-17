# VMware Issues Advisory for 23 Flaws, Including Four Critical Bugs

**Severity:** critical | **Category:** Vulnerability,Patch Management,Cloud Security | **Updated:** 2026-12-16 | **Reading time:** 4 min

VMware, under Broadcom, has released a security advisory, VMSA-2026-0011, addressing 23 vulnerabilities in its products. Four of these are rated critical, including an authentication bypass in vCenter (CVE-2026-123903) with a 9.8 CVSS score, two remote code execution flaws in ESX hosts (CVE-2026-123910, CVE-2026-123911), and a guest escape flaw in its desktop products (CVE-2026-123912). System administrators are urged to apply the patches immediately.

## Executive Summary
**[VMware](https://www.vmware.com)** has released a significant security advisory (VMSA-2026-0011) detailing 23 vulnerabilities across its product suite. The advisory, published on November 25, 2026, includes patches for four **critical vulnerabilities** that could allow for authentication bypass, remote code execution, and virtual machine escape. The most severe flaw, **CVE-2026-123903**, is an authentication bypass in **[vCenter](https://www.vmware.com/products/vcenter-server.html)** with a CVSS score of 9.8, which could allow an attacker to gain complete administrative control over a virtual environment. Given the criticality of these flaws, VMware is strongly urging customers to prioritize the installation of these patches to protect their infrastructure from potential compromise.

## Vulnerability Details
The advisory covers a range of flaws, but four stand out due to their critical severity and potential impact.

*   **CVE-2026-123903 (CVSS 9.8) - vCenter Authentication Bypass:** This is the most critical vulnerability. It allows a malicious actor with network access to the vCenter server to bypass authentication mechanisms. A successful exploit would grant the attacker administrative privileges, allowing them to manage, modify, or delete virtual machines and hosts.

*   **CVE-2026-123910 (CVSS 9.8) - ESXi Remote Code Execution:** A heap out-of-bounds write vulnerability in the I/O filter service of ESX hosts. An attacker could exploit this flaw to execute arbitrary code on the underlying hypervisor, compromising the entire host.

*   **CVE-2026-123911 (CVSS 9.8) - ESXi Remote Code Execution:** A use-after-free vulnerability, also in the I/O filter service. Similar to the flaw above, this could be exploited to achieve RCE on the ESX host, giving the attacker control over all guest VMs running on it.

*   **CVE-2026-123912 (Critical) - Workstation/Fusion Guest Escape:** This vulnerability affects VMware's desktop hypervisors, **[Workstation](https://www.vmware.com/products/workstation-pro.html)** and **[Fusion](https://www.vmware.com/products/fusion.html)**. It could allow malicious code running inside a guest virtual machine to "escape" its isolated environment and execute code on the host operating system. This breaks the fundamental security boundary of virtualization.

## Affected Systems
*   VMware vCenter Server
*   VMware ESXi
*   VMware Workstation Pro / Player
*   VMware Fusion Pro / Fusion

Customers should consult the official VMSA-2026-0011 advisory for a detailed list of affected product versions.

## Exploitation Status
The source articles do not mention evidence of active in-the-wild exploitation. However, vulnerabilities in VMware products, especially vCenter, are historically high-value targets for threat actors, including ransomware groups and nation-states. The high CVSS scores and critical impact make it highly likely that these flaws will be reverse-engineered and exploited soon.

## Impact Assessment
The potential impact of these vulnerabilities is catastrophic for organizations relying on VMware for their infrastructure. A compromise of vCenter is equivalent to handing over the keys to the entire datacenter. RCE on an ESXi host allows an attacker to control all virtual machines on that host, bypassing any in-guest security controls. A guest escape flaw undermines the security of any multi-tenant or sandboxed environment. Successful exploitation could lead to massive data breaches, widespread ransomware deployment, and complete infrastructure takeover.

## Cyber Observables — Hunting Hints
Security teams should monitor for signs of attempted exploitation:
| Type | Value | Description |
|---|---|---|
| `log_source` | vCenter Server Logs (`vpxd.log`) | Look for successful authentication events from unexpected IP addresses or without corresponding preceding failed logins. |
| `log_source` | ESXi Host Logs (`hostd.log`) | Monitor for crashes or unexpected restarts of the I/O filter service (`iofiltervpd`). |
| `process_name` | Unusual child processes of `vmx.exe` | On a host running Workstation/Fusion, any unexpected processes spawned by a VM process could indicate an escape. |
| `network_traffic_pattern` | vCenter management interface access from internet | The vCenter UI and API should never be exposed directly to the internet. Any access from an external IP is highly suspicious. |

## Detection Methods
1.  **Asset Inventory and Version Scanning:** The first step is to identify all vulnerable VMware assets in your environment and their current patch levels. This is crucial for prioritizing remediation.
2.  **Log Monitoring:** Ingest VMware logs into a SIEM and create alerts for anomalous authentication and service behavior as described in the hunting hints. This aligns with D3FEND's [`Process Analysis`](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis).
3.  **Network Access Control:** Monitor network traffic to ensure that access to management interfaces like vCenter is strictly limited to a small set of administrative jump boxes.

## Remediation Steps
1.  **Patch Immediately:** The primary remediation is to apply the patches provided in VMSA-2026-0011 as quickly as possible, prioritizing internet-facing and critical production systems.
2.  **Implement Workarounds:** If patching is delayed, VMware may provide workarounds in the advisory. These often involve disabling the vulnerable service but may have operational impacts.
3.  **Restrict Access:** As a compensating control, ensure that network access to vCenter and ESXi management interfaces is restricted to a dedicated and secured management network. This is a form of D3FEND's [`Network Isolation`](https://d3fend.mitre.org/technique/d3f:NetworkIsolation).

## CVEs
- CVE-2026-123903 (CVSS 9.8)
- CVE-2026-123910 (CVSS 9.8)
- CVE-2026-123911 (CVSS 9.8)
- CVE-2026-123912

**Tags:** VMware, vCenter, ESXi, vulnerability, RCE, auth bypass, Patch Management

## Sources
- [Broadcom's VMware issues security advisory for 23 flaws](https://www.thelec.net/news/articleView.html?idxno=15959) — TheElec

---
Source: https://cyber.netsecops.io/articles/vmware-issues-advisory-for-23-flaws-including-four-critical/
