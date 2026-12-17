# Unpatched Cacti Zero-Day (4HTTP2SHELL) Allows Unauthenticated RCE

**Severity:** critical | **Category:** Vulnerability,Threat Intelligence,Patch Management | **Updated:** 2026-11-30

A critical unpatched zero-day vulnerability, dubbed 4HTTP2SHELL, affects the Cacti network monitoring tool, allowing unauthenticated remote code execution with a publicly available PoC exploit. The flaw, present in version 1.2.31, is a SQL injection that can be triggered with four HTTP requests if the guest account is enabled.

## Executive Summary
A **critical vulnerability** has been publicly disclosed for **[Cacti](https://www.cacti.net/)**, a popular open-source network monitoring tool. The zero-day flaw, named **4HTTP2SHELL**, allows an unauthenticated attacker to achieve remote code execution (RCE) on a vulnerable server. A proof-of-concept (PoC) exploit was released on November 26, 2026, by a researcher, increasing the risk of exploitation. The vulnerability affects Cacti Core version 1.2.31 and is exploitable if the guest account is enabled. The Cacti development team has acknowledged the flaw and is working on a patch, which is expected in version 1.2.32. In the meantime, all administrators are urged to disable the guest account immediately.

## Vulnerability Details
The vulnerability is a SQL injection that can be escalated to remote code execution. It exists in the latest stable version, `Cacti Core 1.2.31`. The key prerequisite for exploitation is that the Cacti guest account must be enabled. While this account has been disabled by default in new installations for many years, numerous existing deployments may still have it active for ease of access to public graphs.

The attack, as demonstrated by the public PoC, involves sending just four crafted HTTP requests. It does not require any authentication, API key, or user interaction. The attacker abuses the guest account's limited privileges to write a malicious, non-numeric value into a graph preference setting in the database. When Cacti's poller process next runs, it incorrectly processes this malicious string, leading to the execution of arbitrary commands on the underlying operating system with the permissions of the Cacti server user (e.g., `www-data`).

## Affected Systems
- **Product:** Cacti Core
- **Affected Version:** 1.2.31 and potentially prior versions.
- **Condition:** The 'Guest User' account must be enabled in the Cacti settings.

## Exploitation Status
> **WARNING:** A public proof-of-concept exploit is available. This significantly increases the likelihood of widespread scanning and exploitation attempts by threat actors.

The vulnerability was disclosed publicly without prior coordination with the Cacti development team. The Cacti team has since merged fixes into their development branches, but an official, stable patch was not available at the time of the disclosure. A second researcher had independently discovered and responsibly disclosed the same flaw on November 19, which is being tracked as `GHSA-5x85-g4vc-gq53`.

## Impact Assessment
Successful exploitation of 4HTTP2SHELL is critical. An attacker can gain full control over the Cacti server. Since Cacti is often used to monitor and manage critical network infrastructure, it frequently stores credentials (e.g., SNMP community strings) for routers, switches, and servers. An attacker who compromises the Cacti server could:
- Steal these credentials to pivot laterally into the wider corporate network.
- Disrupt network monitoring, blinding the organization to outages or other security incidents.
- Use the compromised server as a beachhead for further attacks.

## Cyber Observables — Hunting Hints
The following patterns may help identify vulnerable systems or exploitation attempts:

| Type | Value / Pattern | Description | Context |
|---|---|---|---|
| `url_pattern` | `cacti/graph_view.php` | Look for unusual POST requests to this and other Cacti pages from unauthenticated users. | Web server access logs | 
| `log_source` | `Cacti Audit Log` | Check for unexpected configuration changes made by the guest user account. | Cacti application logs | 
| `other` | `Cacti User Management` | Check `Console > User Management` to see if the 'Guest User' account is enabled. | Cacti web interface | 
| `log_source` | `Database Logs` | Monitor for malformed SQL queries related to graph preference updates. | MySQL/MariaDB logs | 

## Detection Methods
1.  **Check for Enabled Guest Account:** The most direct way to assess risk is to log into your Cacti instance, navigate to `Console > User Management`, and verify that the `Guest User` account is disabled. If it is enabled, your system is vulnerable.
2.  **Web Log Analysis:** Review web server access logs for a sequence of four HTTP requests from the same IP address targeting Cacti's PHP files, consistent with the PoC's methodology. Look for unusual parameters being passed in POST requests.
3.  **Vulnerability Scanners:** Update vulnerability scanning tools with plugins that check for this specific issue.

## Remediation Steps
> **IMMEDIATE ACTION REQUIRED:** Until Cacti version 1.2.32 is released, the following workarounds are critical.

1.  **Disable the Guest Account:** This is the most important mitigation step. 
    - Log in to Cacti as an administrator.
    - Go to `Console > User Management`.
    - Select the `guest` user and choose `Disable` from the action dropdown, then click `Go`.
2.  **Restrict Access:** Limit access to the Cacti web interface to trusted IP addresses and internal networks only. It should not be exposed directly to the public internet if possible.
3.  **Patch When Available:** Monitor the official Cacti website and apply the patch for version 1.2.32 as soon as it is released.
4.  **Hunt for Compromise:** After applying mitigations, review logs for any signs of past exploitation attempts.

**Tags:** 4http2shell, cacti, poc, rce, unpatched, vulnerability, zero-day

## Sources
- [Unpatched Cacti Zero-Day Enables RCE in Just 4 HTTP Requests](https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html) (2026-11-28)
- [Unpatched Cacti Zero-Day Gets a Public Exploit for Remote Code Execution](https://mlq.ai/news/unpatched-cacti-zero-day-gets-a-public-exploit-for-remote-code-execution/) (2026-11-28)
- [Cacti 4HTTP2SHELL Zero-Day: Unauthenticated RCE with Public PoC](https://infosecmonkey.com/cacti-4http2shell-zero-day/) (2026-11-28)
- [Researcher Releases 4HTTP2SHELL Exploit for Cacti Zero-Day Flaw](https://mahapps.com/security-privacy/researcher-releases-4http2shell-exploit-for-cacti-zero-day-flaw/) (2026-11-28)

---
Source: https://cyber.netsecops.io/articles/unpatched-cacti-zero-day-4http2shell-allows-unauthenticated-rce/
