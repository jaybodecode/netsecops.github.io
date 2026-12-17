# PHP Issues Critical Security Update for 15 Flaws, Including 5 Critical

**Severity:** high | **Category:** Patch Management,Vulnerability | **Updated:** 2026-12-17 | **Reading time:** 5 min

The PHP development team has released security updates for all supported branches, addressing 15 vulnerabilities. The patches fix five critical flaws, including a SQL injection bug (CVE-2026-151070) with a CVSS score of 9.3, as well as several memory corruption issues. While the most severe vulnerabilities require non-default server configurations to be exploited, administrators are strongly urged to update to the latest versions (8.6.1, 8.5.14, 8.4.29, 8.3.38, and 8.2.37) to mitigate all risks.

## Executive Summary
On December 17, 2026, the **[PHP](https://www.php.net)** project released security updates for all currently supported versions, addressing a total of 15 security flaws. The release is notable for including fixes for five vulnerabilities rated as critical, three as high, and seven as medium. The most severe flaw, `CVE-2026-151070`, is a SQL injection vulnerability in the **[MySQL](https://www.mysql.com/)** driver with a CVSS score of 9.3. Other critical issues involve memory corruption and use-after-free bugs. The PHP team noted that the critical vulnerabilities are only exploitable under non-default or uncommon server configurations. Nevertheless, all users are strongly advised to upgrade immediately to the patched versions: PHP 8.6.1, 8.5.14, 8.4.29, 8.3.38, and 8.2.37. This release is expected to be the final security update for the PHP 8.2 branch, which is scheduled to reach its end-of-life on December 31, 2026.

## Vulnerability Details
The security release addresses a range of vulnerabilities, with the five critical flaws posing the most significant risk under specific conditions.

*   **`CVE-2026-151070` (CVSS 9.3 - Critical)**: A SQL injection vulnerability in PHP's MySQL driver when using the `gb18030` character set. This is particularly dangerous for applications that use PDO with emulated prepared statements, as it could bypass typical defenses against SQL injection.
*   **`CVE-2026-151113` & `CVE-2026-150630` (CVSS 9.2 - Critical)**: Use-after-free and memory corruption vulnerabilities that affect PHP when running as an **[Apache](https://httpd.apache.org/)** module (`mod_php`). These could potentially lead to remote code execution.
*   **`CVE-2026-150691` (CVSS 9.2 - Critical)**: A memory corruption vulnerability in the OPcache Just-In-Time (JIT) compiler.
*   **`CVE-2026-128988` (CVSS 9.2 - Critical)**: Another critical memory-related flaw.

While the exploitability of these critical bugs is limited by server configuration, the high and medium severity flaws are likely more broadly applicable and still present a substantial risk to unpatched systems.

## Affected Systems
The vulnerabilities affect all supported PHP branches. Administrators should upgrade to the following patched versions or newer:

*   PHP 8.6.x users should upgrade to **PHP 8.6.1**
*   PHP 8.5.x users should upgrade to **PHP 8.5.14**
*   PHP 8.4.x users should upgrade to **PHP 8.4.29**
*   PHP 8.3.x users should upgrade to **PHP 8.3.38**
*   PHP 8.2.x users should upgrade to **PHP 8.2.37**

It is critical for users of PHP 8.2 to upgrade not only for these patches but also to migrate to a supported version, as the 8.2 branch will no longer receive security support after December 31, 2026.

## Exploitation Status
At the time of the announcement, there were no known public exploits or evidence of in-the-wild exploitation for these specific vulnerabilities. However, following a public disclosure, threat actors frequently reverse-engineer patches to develop exploits. Given the prevalence of PHP in web applications, it is highly likely that scanning and exploitation attempts will begin shortly.

## Impact Assessment
A successful exploitation of these vulnerabilities could have severe consequences. The SQL injection flaw (`CVE-2026-151070`) could allow an attacker to read, modify, or delete sensitive data from the application's database. The memory corruption vulnerabilities could lead to denial of service or, in a worst-case scenario, arbitrary code execution on the server. This would give an attacker full control over the web application and potentially the underlying server, leading to data theft, website defacement, or use of the server in further attacks.

## Cyber Observables — Hunting Hints
The following patterns may help identify vulnerable systems or exploitation attempts:

| Type | Value | Description | Context | Confidence |
|---|---|---|---|---|
| `configuration_file` | `php.ini` | Check for `opcache.jit=on` or `opcache.jit_buffer_size` being set, which would enable the vulnerable JIT compiler. | Server configuration audit | high |
| `configuration_file` | `httpd.conf` | The presence of `LoadModule php_module` indicates the use of `mod_php`, which is required for two of the critical vulnerabilities. | Apache server configuration audit | high |
| `database_query_log` | `SET NAMES 'gb18030'` | Monitoring for database connections setting the `gb18030` character set could indicate a server configured in a way that is vulnerable to CVE-2026-151070. | MySQL query logs | medium |

## Detection Methods
*   **Version Scanning**: The most reliable detection method is to check the installed PHP version on all web servers using `php -v`. Compare the installed version against the patched versions listed above.
*   **Configuration Review**: Audit `php.ini` and web server configuration files to determine if any of the non-default configurations required for the critical vulnerabilities are in use (e.g., `mod_php`, OPcache JIT, `gb18030` charset).
*   **Web Application Firewall (WAF)**: A properly configured WAF may be able to detect and block attempts to exploit the SQL injection vulnerability, although this should not be relied upon as a primary defense. This aligns with **[D3FEND's Inbound Traffic Filtering (D3-ITF)](https://d3fend.mitre.org/technique/d3f:InboundTrafficFiltering)**.

## Remediation Steps
Immediate patching is the recommended course of action.

1.  **Backup**: Before upgrading, perform a full backup of your web application files and databases.
2.  **Upgrade PHP**: Use your operating system's package manager (e.g., `apt`, `yum`) or compile from source to upgrade all PHP installations to a patched version. This is the core of **[D3FEND's Software Update (D3-SU)](https://d3fend.mitre.org/technique/d3f:SoftwareUpdate)**.
3.  **Test**: After the upgrade, thoroughly test your application to ensure that the new PHP version has not introduced any functional regressions.
4.  **Plan Migration**: If you are running PHP 8.2 or an older, unsupported version, create an immediate plan to migrate to a currently supported branch (8.3, 8.4, 8.5, or 8.6) to ensure you continue to receive security updates.

## CVEs
- CVE-2026-151070 (CVSS 9.3)
- CVE-2026-128988 (CVSS 9.2)
- CVE-2026-151113 (CVSS 9.2)
- CVE-2026-150691 (CVSS 9.2)
- CVE-2026-150630 (CVSS 9.2)

**Tags:** php, vulnerability, patch management, sqli, memory corruption, cve-2026-151070

## Sources
- [laravel.com](https://laravel.com/forge/docs/knowledge-base/php-security-advisory-december-2026) — Laravel
- [support.cpanel.net](https://support.cpanel.net/hc/en-us/articles/45888463377431-Security-Critical-PHP-Security-Release-on-December-17-2026) — cPanel
- [securityonline.info](https://securityonline.info/php-critical-security-update-december-2026/) — Security Online
- [aikido.dev](https://www.aikido.dev/blog/php-security-release-17-december-2026) — Aikido Security
- [updatephp.com](https://www.updatephp.com/php-security-release-17-december-2026)
- [teramont.net](https://teramont.net/blog/php-december-2026-security-update-patched-versions)

---
Source: https://cyber.netsecops.io/articles/php-critical-security-update-patches-15-vulnerabilities/
