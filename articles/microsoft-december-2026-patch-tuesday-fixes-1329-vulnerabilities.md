# Microsoft's December Patch Tuesday fixes 1,329 flaws

**Severity:** high | **Category:** Patch Management,Vulnerability | **Updated:** 2026-12-10

Microsoft's final Patch Tuesday for 2026 is one of the largest on record, addressing 1,329 CVEs across its product portfolio, including Windows, Office, SQL Server, and Azure. The update includes patches for 107 critical vulnerabilities and 79 remote code execution flaws. Notably, two vulnerabilities are already under active exploitation: an Azure API Management flaw (CVE-2026-139934) and an Exchange spoofing vulnerability (CVE-2026-145693). While the Azure issue was remediated on the backend, a full patch for the Exchange zero-day is still pending, with Microsoft providing mitigations in the interim.

## Executive Summary
**[Microsoft](https://www.microsoft.com/security)** has released its December 2026 Patch Tuesday security updates, addressing an exceptionally large volume of 1,329 vulnerabilities across its software suite. This final update of the year is critical, with 107 of the flaws rated as critical and 79 enabling remote code execution (RCE). The patches cover a wide range of products, including **[Windows](https://en.wikipedia.org/wiki/Microsoft_Windows)**, **[Microsoft Office](https://en.wikipedia.org/wiki/Microsoft_Office)**, **[SQL Server](https://en.wikipedia.org/wiki/Microsoft_SQL_Server)**, and **[Azure](https://azure.microsoft.com)**. Of particular concern are two zero-day vulnerabilities confirmed to be under active exploitation: `CVE-2026-139934`, a critical privilege escalation flaw in Azure API Management, and `CVE-2026-145693`, a spoofing vulnerability in **[Microsoft Exchange Server](https://www.microsoft.com/en-us/microsoft-365/exchange/)**. While Microsoft has provided mitigations for the Exchange flaw, a formal patch is not yet available, increasing risk for organizations using the platform. Given the sheer scale of this release, security teams are advised to prioritize widespread deployment of the updates immediately.

---

## Vulnerabilities Addressed
This Patch Tuesday is one of the largest ever recorded, highlighting a significant effort to close security gaps before the holiday season. Key statistics include:

- **Total CVEs**: 1,329
- **Critical Vulnerabilities**: 107
- **Remote Code Execution (RCE) Flaws**: 79
- **Actively Exploited (Zero-Days)**: 2
- **Publicly Disclosed**: 2

### Actively Exploited Vulnerabilities
- **`CVE-2026-139934`** (CVSS 9.8, Critical): An elevation of privilege vulnerability in Azure API Management. Microsoft states the flaw was remediated on the Azure infrastructure in November, but the advisory serves as a notification for customers to rotate any credentials that may have been exposed.
- **`CVE-2026-145693`** (Spoofing): A vulnerability in Microsoft Exchange that allows an unauthenticated attacker to send a specially crafted email. When viewed in Outlook on the web (OWA), the email can execute scripts in the victim's session. A patch is not yet available, but mitigation steps have been provided.

### Publicly Disclosed Vulnerabilities
- **`CVE-2026-20961`** (CVSS 7.2, High): An elevation of privilege vulnerability in **[Microsoft Entra Connect](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect)**.
- **`CVE-2026-135312`** (CVSS 6.8, Medium): An elevation of privilege vulnerability in Windows Narrator that requires physical access to exploit.

## Affected Products
The update covers a vast array of Microsoft products, including but not limited to:
- Windows Operating Systems (Client and Server)
- Microsoft Office and SharePoint Server
- Microsoft Exchange Server
- SQL Server
- Azure and Azure API Management
- Microsoft Entra Connect
- Microsoft Defender
- Developer Tools (e.g., Visual Studio)

## Impact Assessment
The primary risk stems from the two actively exploited zero-day vulnerabilities. The Exchange spoofing flaw (`CVE-2026-145693`) poses a significant threat, as it can be used as a vector for phishing and credential theft campaigns by tricking users into interacting with malicious content that appears legitimate. The lack of a patch requires immediate application of the recommended mitigations. The sheer number of critical and RCE vulnerabilities means that unpatched systems across the enterprise are at high risk of compromise. Failure to apply these updates could expose organizations to a wide range of attacks, from privilege escalation to full system takeover.

## Deployment Priority
Due to the massive number of fixes, attempting to triage individual CVEs is impractical and not recommended. The deployment strategy should be risk-based and focus on rapid, widespread application.

1.  **Internet-Facing Systems**: Prioritize all systems with direct internet exposure, especially Exchange Servers, which are targeted by an unpatched zero-day.
2.  **Critical Servers**: Apply patches to domain controllers, database servers (SQL Server), and other critical infrastructure.
3.  **Widespread Workstation Deployment**: Roll out updates to all Windows and Office clients to protect end-users.
4.  **Verify Mitigations**: For the unpatched Exchange flaw, ensure Microsoft's recommended mitigations are correctly implemented and verified.

## Cyber Observables — Hunting Hints
The following indicators could help identify unpatched systems or active exploitation:

| Type | Value | Description |
|---|---|---|
| `log_source` | `OWA Logs` | For `CVE-2026-145693`, monitor Outlook on the Web logs for unusual script execution events or suspicious email rendering patterns. |
| `log_source` | `Azure Activity Logs` | For `CVE-2026-139934`, review Azure logs for any anomalous administrative actions or credential access related to API Management instances prior to November. |
| `api_endpoint` | `/api/` | Monitor for unusual access patterns or unauthorized activity against Azure API Management endpoints. |
| `process_name` | `Narrator.exe` | On physically accessible systems, monitor for unexpected execution of `Narrator.exe` followed by privilege escalation attempts. |

## Remediation Steps
1.  **Apply All Updates**: Utilize Windows Server Update Services (WSUS), Microsoft Endpoint Configuration Manager (MECM), or Windows Update for Business to deploy all relevant December 2026 security updates.
2.  **Implement Exchange Mitigations**: For `CVE-2026-145693`, follow Microsoft's official guidance to apply the necessary mitigations. This is a critical step until a full security update is released.
3.  **Rotate Azure Credentials**: For `CVE-2026-139934`, although Microsoft has patched its infrastructure, it is crucial to follow the recommendation to rotate secrets and keys associated with Azure API Management instances as a precaution.
4.  **Reboot Systems**: Many of these updates require a system reboot to be fully effective. Plan for reboots, especially for critical servers.

## CVEs
- CVE-2026-135312 (CVSS 6.8)
- CVE-2026-139934 (CVSS 9.8) — CISA KEV
- CVE-2026-145693 — CISA KEV
- CVE-2026-20961 (CVSS 7.2)

**Tags:** Azure, Microsoft Exchange, Patch Tuesday, RCE, Vulnerability Management, Zero-Day

## Sources
- [isc.sans.edu](https://isc.sans.edu/diary/Microsoft+Patch+Tuesday+December+2026/33588/)
- [Microsoft's December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/) (2026-12-08)
- [Microsoft Patch Tuesday for December 2026: A breakdown](https://blog.talosintelligence.com/planning-for-the-holidays-and-your-next-cybersecurity-event/) (2026-12-09)
- [December 2026 Patch Tuesday Analysis](https://www.fortra.com/blog/december-2026-patch-tuesday-analysis) (2026-12-08)
- [December 2026 Patch Tuesday: 1,314 CVEs Include Four Zero-Days, 105 Critical Vulnerabilities](https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/) (2026-12-08)

---
Source: https://cyber.netsecops.io/articles/microsoft-december-2026-patch-tuesday-fixes-1329-vulnerabilities/
