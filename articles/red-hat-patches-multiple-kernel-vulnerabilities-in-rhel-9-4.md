# Red Hat Patches Six Kernel Flaws in RHEL 9.4 Security Update

**Severity:** high | **Category:** Patch Management,Vulnerability | **Updated:** 2026-11-30 | **Reading time:** 4 min

Red Hat has released an important security update for the kernel in Red Hat Enterprise Linux (RHEL) 9.4, specifically for its Update Services for SAP Solutions. The update addresses six vulnerabilities that could allow for denial of service, information disclosure, or other system impacts. The flaws affect the kernel's networking, Netfilter, and IP Virtual Server (IPVS) components. A key feature of the update is its delivery as a live patch, allowing administrators to apply the fixes without requiring a system reboot.

## Executive Summary
**[Red Hat](https://www.redhat.com/en)** has released an important security advisory, RHSA-2026:104968, addressing six vulnerabilities in the Linux kernel for **[Red Hat Enterprise Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)** (RHEL) 9.4. The update primarily impacts systems using RHEL 9.4 Update Services for SAP Solutions. The patched flaws could lead to denial of service (DoS), information disclosure, and other unspecified impacts. A significant advantage for administrators is that the fix is delivered as a kernel live patch (`kpatch`), enabling remediation on running systems without downtime. Users are strongly urged to apply this update to mitigate the risks.

---

## Vulnerabilities Addressed
The update resolves six distinct CVEs affecting various kernel components. The overall impact is rated as 'Important'.

| CVE ID | Component | Potential Impact |
|---|---|---|
| **`CVE-2026-46099`** | IPv6 segment routing | Denial of Service |
| **`CVE-2026-53000`** | Netfilter | Denial of Service, Information Disclosure |
| **`CVE-2026-53002`** | Netfilter | Denial of Service, Information Disclosure |
| **`CVE-2026-68476`** | IP Virtual Server (IPVS) | Denial of Service |
| **`CVE-2026-74669`** | IP Virtual Server (IPVS) | Denial of Service |
| **`CVE-2026-80714`** | IP Virtual Server (IPVS) | Denial of Service |

These vulnerabilities expose critical networking subsystems to potential attack, making patching a high priority.

## Affected Products
The advisory specifically targets several versions of RHEL 9.4, including:
-   Red Hat Enterprise Linux for x86_64 9.4
-   Red Hat Enterprise Linux for Power, little endian 9.4
-   Red Hat Enterprise Linux for SAP Solutions 9.4 (for x86_64 and Power LE)

The live patch modules are `kpatch-patch-5_14_0-427_100_1`, `kpatch-patch-5_14_0-427_113_1`, and others detailed in the advisory.

## Impact Assessment
While none of the vulnerabilities are rated 'Critical', their location in the kernel's networking stack presents a significant risk. A successful DoS attack against these components could render a server unreachable, disrupting business-critical applications, especially in SAP environments where availability is paramount. Information disclosure flaws could leak sensitive kernel memory, which might be used to bypass security mechanisms like KASLR and facilitate further exploitation. The availability of a live patch significantly reduces the operational friction of applying the update, removing the common trade-off between security and uptime.

## Deployment Priority
Priority for this patch should be given to:
1.  **Internet-facing RHEL 9.4 systems:** Any server exposed directly to the internet is at the highest risk.
2.  **Critical SAP environments:** Systems running SAP Solutions on RHEL 9.4 should be patched immediately to prevent application downtime.
3.  **All other affected RHEL 9.4 systems:** The update should be rolled out across the environment in accordance with standard patch management policies.

## Installation Instructions
Administrators can apply the update using the `yum` or `dnf` package manager. The key benefit is the use of `kpatch`.

1.  **Install the update:**
    ```bash
    sudo yum update kpatch-patch
    ```
2.  **Verify the patch:** Once installed, the live patch is automatically applied to the running kernel. No reboot is necessary.
3.  **System Reboot:** Red Hat advises that a system reboot to the latest kernel is still recommended during the next planned maintenance window to ensure the system is fully updated.

## Cyber Observables — Hunting Hints
The following indicators could help identify unpatched systems or active exploitation:

| Type | Value | Description |
|---|---|---|
| `command_line_pattern` | `uname -r` | Use this command to identify systems running vulnerable kernel versions (related to RHEL 9.4's `5.14.0` series). |
| `log_source` | `/var/log/messages` or `journalctl` | Monitor kernel logs for panics, oopses, or warnings related to the `nf_tables`, `ipv6`, or `ip_vs` modules, which could indicate an exploitation attempt. |
| `network_traffic_pattern` | `Malformed IPv6 packets` | Network intrusion detection systems (NIDS) may have signatures to detect malformed packets targeting `CVE-2026-46099`. |


## CVEs
- CVE-2026-46099
- CVE-2026-53000
- CVE-2026-53002
- CVE-2026-68476
- CVE-2026-74669
- CVE-2026-80714

**Tags:** Red Hat, RHEL, Linux, Kernel, Vulnerability, Patch Management, DoS

## Sources
- [kpatch-patch for RHEL 9.4 E4S security update (Important)](https://access.redhat.com/errata/RHSA-2026:104968) — Red Hat (2026-11-30)

---
Source: https://cyber.netsecops.io/articles/red-hat-patches-multiple-kernel-vulnerabilities-in-rhel-9-4/
