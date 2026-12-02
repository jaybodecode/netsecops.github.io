# Movable Type and Drupal Flaws Under Active Attack, Patches Urgent

**Severity:** critical | **Category:** Vulnerability,Cyberattack,Patch Management | **Updated:** 2026-12-02 | **Reading time:** 4 min

Security alerts have been issued for Movable Type and Drupal due to critical vulnerabilities in their installation scripts that are being actively exploited. The flaw in Movable Type's wizard (CVE-2026-125615) and a similar issue in Drupal's installer (SA-CORE-2026-019) can both lead to complete site takeovers. Administrators are urged to update their systems immediately or apply mitigations.

## Executive Summary
On December 1, 2026, both the **Six Apart** (developer of **Movable Type**) and **Drupal** project teams issued urgent warnings about critical vulnerabilities in their respective Content Management Systems (CMS) that are under active attack. A vulnerability in the Movable Type installation wizard, **[CVE-2026-125615](https://www.cve.org/CVERecord?id=CVE-2026-125615)**, and a flaw in the Drupal installer, **SA-CORE-2026-019**, can allow threat actors to take over affected websites. Due to confirmed in-the-wild exploitation, administrators of sites using these platforms are strongly advised to apply the latest security updates immediately or, if patching is not possible, implement the recommended workarounds to prevent compromise.

## Vulnerability Details

### Movable Type - CVE-2026-125615
- **Description:** A critical vulnerability exists in the Movable Type installation wizard script, `mt-wizard.cgi`. While specific details of the flaw were not provided in the summary, vulnerabilities in installation scripts often arise from being left on a server after setup is complete. They can allow an attacker to re-run the installation process, overwrite configuration files, and ultimately gain administrative control or execute arbitrary code.
- **Exploitation Status:** Six Apart has explicitly confirmed that this vulnerability is being actively exploited in the wild.

### Drupal - SA-CORE-2026-019
- **Description:** This vulnerability affects Drupal sites that are in an unusual or incomplete installation state. If the installer script, `install.php`, remains accessible on a production server, attackers can potentially use it to take over the site. This is a common configuration mistake where post-installation cleanup steps are missed.
- **Exploitation Status:** The Drupal security team has also confirmed active exploitation of this vulnerability.

## Affected Systems
- **Movable Type:** All versions with the `mt-wizard.cgi` file present and accessible.
- **Drupal:** Production sites where the `install.php` file is publicly accessible and the site is in a state that allows the installer to run.

## Impact Assessment
For both vulnerabilities, the impact is **critical**. Successful exploitation leads to a full site takeover. An attacker can:
- Deface the website.
- Steal sensitive data from the website's database, including user information.
- Inject malicious code, such as credit card skimmers (magecart) or scripts to attack site visitors (drive-by downloads).
- Use the compromised server as a platform to launch further attacks, send spam, or host malicious content.

## Cyber Observables — Hunting Hints
The following patterns can help identify vulnerable or compromised systems:

| Type | Value | Description | Context |
|---|---|---|---|
| url_pattern | `*/mt-wizard.cgi` | Any request to this file on a production Movable Type server is highly suspicious and indicates either scanning or an active exploit attempt. | Web server access logs |
| url_pattern | `*/install.php` | Requests to this file on a production Drupal site are a strong indicator of malicious activity. | Web server access logs |
| file_path | `mt-wizard.cgi` | The presence of this file on a Movable Type server after installation is a vulnerability indicator. | File system scan |
| file_path | `install.php` | The presence and public accessibility of this file on a Drupal server is a vulnerability indicator. | File system scan, Web server configuration review |

## Detection Methods
- **Log Review:** Search web server access logs for any GET or POST requests to `mt-wizard.cgi` or `install.php`. Any successful (200 OK) requests to these files on a live site warrant immediate investigation.
- **File Integrity Monitoring (FIM):** FIM solutions can be configured to alert on changes to critical configuration files (e.g., `mt-config.cgi` for Movable Type, `settings.php` for Drupal), which would likely be modified during a takeover.
- **Vulnerability Scanning:** Web application scanners can be configured to check for the presence of leftover installation files like `install.php` and `mt-wizard.cgi`.

## Remediation Steps
- **Movable Type:**
  1.  **Primary Mitigation:** Delete the `mt-wizard.cgi` file from the server. This is the most effective way to remove the attack surface.
  2.  **Patching:** Update to the latest version of Movable Type, which may include additional security enhancements.
  3.  **Post-Incident:** If compromise is suspected, review web server logs for requests to `mt-wizard.cgi`, check for unauthorized file changes, and assume a full compromise.

- **Drupal:**
  1.  **Primary Mitigation:** Ensure that public access to `install.php` is blocked. This can be done via web server configuration (e.g., `.htaccess` or Nginx rules).
  2.  **Update Core:** Update to the latest version of Drupal core to receive all security fixes.
  3.  **Best Practice:** Follow Drupal's post-installation best practices, which include securing file permissions and removing the installer script.

## CVEs
- CVE-2026-125615 — CISA KEV

**Tags:** Movable Type, Drupal, CVE-2026-125615, SA-CORE-2026-019, Vulnerability, Active Exploitation, CMS

## Sources
- [Daily CyberSecurity News Summary for December 01 2026](https://wolfcore.co.uk/cyber-news-businesses-1-december-2026/) (2026-12-01)

---
Source: https://cyber.netsecops.io/articles/movable-type-and-drupal-flaws-under-active-attack/
