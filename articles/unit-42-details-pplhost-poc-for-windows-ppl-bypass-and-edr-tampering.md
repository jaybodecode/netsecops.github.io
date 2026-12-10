# Unit 42 Details PPLhost PoC for Windows PPL Bypass and EDR Tampering

**Severity:** high | **Category:** Vulnerability,Threat Intelligence,Malware | **Updated:** 2026-12-02 | **Reading time:** 10 min

Palo Alto Networks' Unit 42 has published research on a new post-exploitation technique that bypasses the Windows Protected Process Light (PPL) security feature. The researchers created a proof-of-concept tool named PPLhost, which uses two novel methods—'Bring Your Own Vulnerable Service DLL' (BYOVSDLL) and a 'Custom Service Routine'—to achieve code execution within a PPL-protected process. This allows an attacker who has already gained administrative privileges to tamper with or disable Endpoint Detection and Response (EDR) products and access credentials stored in the LSASS process. Microsoft was notified but stated the technique does not cross a security servicing boundary as it requires prior administrative access. The findings provide crucial insights for defenders to detect advanced service manipulation techniques.

## Executive Summary

Palo Alto Networks' **[Unit 42](https://unit42.paloaltonetworks.com/)** has disclosed a novel technique for bypassing the **[Windows](https://www.microsoft.com/en-us/windows/)** Protected Process Light (PPL) security control, a mechanism designed to shield critical system processes like the Local Security Authority Subsystem Service (**[LSASS](https://en.wikipedia.org/wiki/Local_Security_Authority_Subsystem_Service)**) and Endpoint Detection and Response (EDR) solutions from tampering, even by users with administrative privileges. The researchers developed a proof-of-concept (PoC) tool named **PPLhost** that demonstrates how an attacker with admin rights can circumvent PPL protections.

The technique involves manipulating Windows services to load a vulnerable, but legitimately signed, Microsoft DLL, thereby gaining code execution within the protected process's context. This allows for subsequent defense evasion activities, such as disabling EDR telemetry or dumping credentials from LSASS. **[Microsoft](https://www.microsoft.com/security)** has reviewed the findings and determined that since the attack requires pre-existing administrative privileges, it does not meet the bar for immediate security servicing. This research highlights a significant gap in defense-in-depth strategies, providing advanced attackers with a powerful post-exploitation method to operate undetected.

---

## Threat Overview

Protected Process Light (PPL) is a critical Windows security feature introduced to mitigate the risk of administrative account compromise. It prevents processes, even those running with the highest privileges like `SYSTEM`, from accessing or modifying the memory of designated PPL processes. This is intended to protect EDR agents from being disabled and to prevent credential theft from LSASS through tools like **Mimikatz**.

Unit 42's research challenges this security boundary by introducing two new techniques implemented in their **PPLhost** PoC:

1.  **Bring Your Own Vulnerable Service DLL (BYOVSDLL)**: This technique leverages the fact that an administrator can configure a standard Windows service (`svchost.exe`) to run as a PPL process. The attacker then modifies the service's registry configuration to load an older, vulnerable version of a legitimate, Microsoft-signed DLL. By exploiting a known vulnerability in this downgraded DLL (e.g., a Use-After-Free flaw in `tapisrv.dll`), the attacker can execute arbitrary shellcode within the PPL process space.

2.  **Custom Service Routine**: This second method, also implemented in **PPLhost**, provides another vector to bypass PPL after an administrative compromise, further demonstrating weaknesses in the service mechanics surrounding PPL.

These methods effectively create a seam in the PPL armor, allowing a privileged attacker to undermine the very defenses designed to contain them. The attack vector is not a remote exploit but a sophisticated post-exploitation technique used for defense evasion and privilege maintenance.

---

## Technical Analysis

The core of the attack relies on abusing the Windows Service Control Manager (SCM) and the registry. An administrator can set the `LaunchProtected` registry value for a service to `2`, which instructs the SCM to launch the associated `svchost.exe` instance as a PPL process.

The BYOVSDLL technique proceeds as follows:

1.  **Service Configuration**: An attacker with administrative privileges creates or modifies a Windows service. They set the `LaunchProtected` value in the service's registry key to designate it as a PPL service.
2.  **Vulnerable DLL Staging**: The attacker places an older, vulnerable but still legitimately Microsoft-signed DLL onto the target system. The research used a version of `tapisrv.dll` (Windows Telephony Server service) with a known, public Use-After-Free exploit.
3.  **Registry Manipulation**: The attacker modifies the service's `ServiceDll` parameter in the registry to point to the path of the staged vulnerable DLL.
4.  **Service Execution**: The attacker starts the service. The SCM launches `svchost.exe` as a PPL process, which in turn loads the specified vulnerable DLL.
5.  **Exploitation**: The attacker triggers the vulnerability in the loaded DLL to execute shellcode. Since the shellcode is now running inside a PPL process, it inherits its privileges and protections, allowing it to interact with other PPL processes of the same or lower protection level, such as EDR agents.

This bypasses the primary PPL defense—code signing requirements—by using a legitimately signed (albeit outdated and vulnerable) binary. The attack highlights that PPL's trust model can be subverted if an attacker can control which signed DLLs are loaded into a protected service context.

### MITRE ATT&CK Mapping

The techniques used by **PPLhost** map to the following MITRE ATT&CK techniques:

*   [`T1562.001 - Impair Defenses: Disable or Modify Tools`](https://attack.mitre.org/techniques/T1562/001/): The primary goal of the technique is to tamper with and disable EDR solutions.
*   [`T1543.003 - Create or Modify System Process: Windows Service`](https://attack.mitre.org/techniques/T1543/003/): The attack vector relies on modifying a Windows service's configuration to load a malicious payload.
*   [`T1112 - Modify Registry`](https://attack.mitre.org/techniques/T1112/): Attackers modify registry keys like `LaunchProtected` and `ServiceDll` to configure the attack.
*   [`T1574.002 - Hijack Execution Flow: DLL Side-Loading`](https://attack.mitre.org/techniques/T1574/002/): While not a classic side-loading attack, the technique involves forcing a process to load a specific, attacker-chosen DLL to execute malicious code.
*   [`T1003.001 - OS Credential Dumping: LSASS Memory`](https://attack.mitre.org/techniques/T1003/001/): Bypassing PPL is a key enabler for accessing and dumping credentials from the LSASS process.
*   [`T1548 - Abuse Elevation Control Mechanism`](https://attack.mitre.org/techniques/T1548/): The technique subverts PPL, which is a specialized control for managing process privileges and access.

---

## Impact Assessment

While this technique requires administrative privileges, its impact is significant in post-exploitation scenarios. By bypassing PPL, an attacker can effectively neutralize a critical layer of modern endpoint security. The primary impacts include:

*   **EDR Evasion**: An attacker can tamper with, blind, or completely disable EDR agents, rendering them unable to detect or report further malicious activity. This allows the attacker to operate freely on the compromised host without triggering alerts.
*   **Credential Theft**: With PPL protections bypassed, an attacker can use tools like **Mimikatz** to dump credentials, tokens, and keys from the **LSASS** process memory. These credentials can then be used for lateral movement across the network.
*   **Undermining Defense-in-Depth**: PPL is a defense-in-depth control designed to contain an attacker who has already escalated to admin. This technique breaks that containment, demonstrating that administrative privilege can still lead to a full system compromise even with PPL active.

The technique is most relevant for targeted attacks by sophisticated threat actors who prioritize stealth and persistence after gaining initial access.

---

## IOCs — Directly from Articles

No specific Indicators of Compromise (IOCs) such as file hashes, IP addresses, or domains were provided in the source article, as this is security research detailing a technique and a proof-of-concept tool.

---

## Cyber Observables — Hunting Hints

Security teams can hunt for activity related to this technique by looking for the following patterns:

| Type | Value | Description |
|---|---|---|
| Registry Key | `HKLM\SYSTEM\CurrentControlSet\Services\*\LaunchProtected` | Monitor for modifications to this key, especially setting the value to `2` (PPL). |
| Registry Key | `HKLM\SYSTEM\CurrentControlSet\Services\*\Parameters\ServiceDll` | Monitor for changes, especially if it points to an unusual path or a known-vulnerable DLL. |
| Event ID | `4657` | Look for Registry Value Modification events related to the `LaunchProtected` and `ServiceDll` keys. Correlate with the process making the change. |
| Event ID | `7045` | A new service was installed. Scrutinize services configured to run as PPL. |
| File Monitoring | `tapisrv.dll` | Monitor for file creation events involving older versions of this or other system DLLs in non-standard locations. |
| Process Monitoring | `svchost.exe` | Correlate `svchost.exe` process creation events with services configured to run as PPL and inspect the DLLs they load. |

---

## Detection & Response

Detecting this technique requires focused monitoring on service and registry configurations. Since the actions are performed by a privileged account, detection must focus on anomalous behaviors rather than simple permission violations.

1.  **Registry Monitoring**: Implement SIEM or EDR rules to alert on any modification to the `LaunchProtected` value for any service under `HKLM\SYSTEM\CurrentControlSet\Services`. While legitimate services may use this, any change should be considered suspicious and investigated.
2.  **Service Monitoring**: Monitor for the creation of new services (Windows Event ID `7045`) and modifications to existing ones. Pay close attention to services whose `ImagePath` is `svchost.exe -k <group>` and check the corresponding `ServiceDll` parameter for suspicious paths.
3.  **File Integrity Monitoring (FIM)**: Deploy FIM to monitor for the creation of outdated system DLLs (e.g., `tapisrv.dll`) in system directories or temporary folders. Compare file versions and hashes against a known-good baseline for the current OS patch level.
4.  **Behavioral Analysis**: Use an EDR solution capable of detecting suspicious parent-child process relationships and API call chains. A process modifying a service's PPL status and then starting that service could be flagged as a suspicious sequence of events.

Defensive techniques from the **[D3FEND](https://d3fend.mitre.org/)** framework that apply include [`D3-SFA: System File Analysis`](https://d3fend.mitre.org/technique/d3f:SystemFileAnalysis) to baseline and detect rogue DLLs, and [`D3-PA: Process Analysis`](https://d3fend.mitre.org/technique/d3f:ProcessAnalysis) to monitor `svchost.exe` behavior.

---

## Mitigation

Since the prerequisite is administrative access, the most effective mitigations focus on preventing that level of compromise and hardening systems against post-exploitation activities.

1.  **Principle of Least Privilege**: Strictly enforce the principle of least privilege for all user and service accounts. Administrators should use non-privileged accounts for daily tasks and only use administrative accounts when necessary. This reduces the window of opportunity for an attacker to capture and use admin credentials.
2.  **Application Control**: Implement application control solutions like Windows Defender Application Control (WDAC) or AppLocker. A properly configured policy can prevent the loading of unauthorized or outdated DLLs, even if they are legitimately signed. This is a highly effective mitigation against the BYOVSDLL technique.
3.  **Privileged Access Management (PAM)**: Use PAM solutions to control, monitor, and audit all privileged sessions. This adds a layer of oversight and can help detect anomalous activity by privileged accounts.
4.  **System Hardening and Patching**: While patching doesn't directly stop this technique (as it uses older DLLs), maintaining a fully patched system is a critical baseline. Hardening configurations to reduce the attack surface can also limit an attacker's options after gaining access.

Relevant D3FEND countermeasures include [`D3-UAP: User Account Permissions`](https://d3fend.mitre.org/technique/d3f:UserAccountPermissions) and [`D3-EAL: Executable Allowlisting`](https://d3fend.mitre.org/technique/d3f:ExecutableAllowlisting).

**Tags:** PPL, EDR, Windows Security, Post-Exploitation, LSASS, PPLhost, BYOVSDLL, Defense Evasion, Unit 42

## Sources
- [Pushing the Boundaries of PPL: EDR Tampering via PPLhost](https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/) — Unit 42 (2026-12-01)

---
Source: https://cyber.netsecops.io/articles/unit-42-details-pplhost-poc-for-windows-ppl-bypass-and-edr-tampering/
