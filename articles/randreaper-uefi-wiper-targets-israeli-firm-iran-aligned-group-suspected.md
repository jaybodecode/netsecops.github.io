# New 'RandReaper' UEFI Wiper Attributed to Iran-Aligned Group 'Rusty Boots'

**Severity:** high | **Category:** Malware,Threat Actor,Cyberattack | **Updated:** 2026-12-17 | **Reading time:** 6 min

Security researchers have uncovered a new destructive UEFI wiper malware named 'RandReaper.' Written in Rust, the wiper was used in an attack against an Israeli construction and manufacturing firm with ties to the defense industry. The attack, which aimed to render systems unbootable, is attributed to a newly identified, suspected Iran-aligned threat actor dubbed 'Rusty Boots.' While the wiper's objective was sophisticated, researchers noted its execution was flawed, as it lacked a mechanism to bypass UEFI Secure Boot.

## Executive Summary
On December 16, 2026, researchers from **[ESET](https://www.eset.com)** published an analysis of a destructive cyberattack that targeted an Israeli company in late March 2026. The attack deployed a novel UEFI (Unified Extensible Firmware Interface) wiper named **RandReaper**. This malware, written in the Rust programming language, is designed to corrupt the pre-OS boot environment by overwriting every block device with random data, rendering the system inoperable. **ESET** attributes the campaign to a previously unknown threat actor, which it has named **Rusty Boots**, assessing with low to medium confidence that the group is aligned with Iran. This assessment is based on the target's profile, the destructive nature of the payload, and the use of Hebrew-language taunts left on compromised systems.

## Threat Overview
The threat actor **Rusty Boots** appears to be a new entrant in the landscape of nation-state-aligned groups. The choice of target—an Israeli construction and device manufacturing firm with indirect links to the military—is consistent with the geopolitical motivations of Iran-aligned actors. The attack's primary goal was destruction, not espionage or financial gain. The **RandReaper** wiper is the group's main tool observed in this campaign. It functions by systematically overwriting all accessible block devices, ensuring data is irrecoverable and the system cannot boot. The attackers also defaced compromised systems by changing the desktop wallpaper and overwriting the Master Boot Record (MBR) with politically motivated messages in Hebrew.

## Technical Analysis
**RandReaper** is a sophisticated piece of malware due to its targeting of the UEFI firmware, a layer below the main operating system. This makes it highly persistent and difficult to remove through standard OS-level remediation.

*   **Malware**: **RandReaper** is a 64-bit UEFI application written in Rust. Its primary function is to iterate through all `EFI_BLOCK_IO_PROTOCOL` instances and write random data to them, effectively wiping all storage devices. This is an example of [`T1561.002 - Disk Wipe: Disk Content Wipe`](https://attack.mitre.org/techniques/T1561/002/).
*   **Execution Vector**: A key unanswered question is how the wiper was executed. **RandReaper** is an unsigned binary. On modern Windows systems with UEFI Secure Boot enabled, the firmware should have blocked its execution. Researchers found no evidence of a Secure Boot bypass mechanism ([`T1542.001 - Pre-OS Boot: System Firmware`](https://attack.mitre.org/techniques/T1542/001/)). This suggests either Secure Boot was disabled on the target machines, or the attackers had another method to load the malicious driver, which was not discovered.
*   **Defacement**: The attackers overwrote the MBR with the message "Unfortunately, we have destroyed your system" and changed the wallpaper to an image with Hebrew text. This tactic, [`T1491 - Defacement`](https://attack.mitre.org/techniques/T1491/), serves to intimidate and publicize the attack.

> The use of a UEFI wiper is a significant escalation, but the apparent lack of a Secure Boot bypass indicates a potential gap between the attacker's strategic goals and their technical capabilities. This 'sloppy' execution, as some researchers termed it, does not diminish the destructive impact on systems where it successfully runs.

## Impact Assessment
For the targeted Israeli firm, the impact was severe operational disruption and permanent data loss on affected systems. UEFI-level attacks are particularly damaging because they can require physical intervention and specialized tools to restore firmware, if restoration is even possible. Beyond the immediate victim, the emergence of a new wiper and a new threat actor targeting critical industries is a significant development for threat intelligence teams. The attribution to a suspected Iran-aligned group signals a continued focus on destructive attacks in the Middle East. The use of Rust for malware development also follows a growing trend, as the language offers benefits in performance and cross-platform compatibility.

## IOCs — Directly from Articles
No specific file hashes, IP addresses, or domains were provided in the source articles.

## Cyber Observables — Hunting Hints
Security teams may want to hunt for the following patterns to detect similar threats:

| Type | Value | Description | Context | Confidence |
|---|---|---|---|---|
| `log_source` | `UEFI/BIOS Logs` | Look for errors related to Secure Boot policy violations or the loading of unsigned drivers/applications during the boot process. | Firmware-level event logs | high |
| `file_path` | `EFI\Boot\bootx64.efi` | Unauthorized modification of the default bootloader file on the EFI System Partition (ESP) is a key indicator of a UEFI bootkit or wiper. | File integrity monitoring on the ESP | high |
| `registry_key` | `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecureBoot\State` | Monitor for changes to the Secure Boot state in the Windows registry, which could indicate tampering. | Windows Registry monitoring | medium |
| `event_id` | `3001` | In Windows System event log, Event ID 3001 from source `Microsoft-Windows-CodeIntegrity` can indicate a Secure Boot policy violation. | Windows Event Logs | medium |

## Detection & Response
Detecting UEFI-level threats is challenging and requires specialized tools.

*   **Firmware Integrity Monitoring**: Use tools that can verify the integrity of the UEFI firmware against a known-good baseline. Technologies like Intel Boot Guard or AMD Secure Boot can help ensure firmware integrity.
*   **Secure Boot**: Ensure UEFI Secure Boot is enabled and properly configured on all endpoints. This is the primary defense against unsigned UEFI applications like **RandReaper**. Use **[D3FEND's Bootloader Authentication (D3-BA)](https://d3fend.mitre.org/technique/d3f:BootloaderAuthentication)**.
*   **Endpoint Detection and Response (EDR)**: While EDR operates at the OS level, it may detect the dropper or exploit used to deploy the UEFI wiper. Monitor for suspicious PowerShell commands or processes that attempt to interact with firmware variables or mount the EFI System Partition.

## Mitigation
Preventing UEFI attacks requires hardening the lowest levels of a system.

1.  **Enable and Enforce Secure Boot**: This is the most critical mitigation. Ensure Secure Boot is active across the entire fleet of endpoints. This is a fundamental component of **[D3FEND's Platform Hardening (D3-PH)](https://d3fend.mitre.org/technique/d3f:PlatformHardening)**.
2.  **Patch Firmware**: Keep system BIOS/UEFI firmware updated. Vendors may release updates that patch vulnerabilities used to bypass or disable Secure Boot.
3.  **Restrict Administrative Privileges**: The deployment of a UEFI wiper likely requires administrative privileges on the host. Adhering to the principle of least privilege can prevent the initial execution of the malware dropper.
4.  **Data Backup and Recovery**: For destructive attacks like this, having a robust, offline, and immutable backup strategy is the only way to recover. Ensure backups are regularly tested.

**Tags:** randreaper, wiper, malware, uefi, eset, rusty boots, iran, israel, rust

## Sources
- [eset.com](https://www.eset.com/blog/en/research/randreaper-uefi-wiper-targets-israeli-company/) — ESET
- [medium.com](https://medium.com/@y0tz/randreaper-a-sloppy-uefi-wiper-is-still-a-wiper-a8438eaf6e17) — Medium
- [helpnetsecurity.com](https://www.helpnetsecurity.com/2026/12/17/randreaper-uefi-wiper-israeli-firm/) — Help Net Security
- [globenewswire.com](https://www.globenewswire.com/news-release/2026/12/16/3422753/0/en/eset-research-iran-aligned-threat-group-targets-an-israeli-company-with-military-ties.html) — GlobeNewswire

---
Source: https://cyber.netsecops.io/articles/randreaper-uefi-wiper-targets-israeli-firm-iran-aligned-group-suspected/
