# Critical Android Patch, Cloud Breach Update, and New Cyberattacks

**Published:** 2026-11-30 | **Articles:** 8

**Critical Vulnerabilities and Updates:**

*   **Android's November Patch Fixes Critical Zero-Click RCE, 'SMS of Death':** Samsung has begun rolling out its November 2026 security update for Galaxy devices, addressing 20 critical Android vulnerabilities. Users are strongly advised to install this update promptly to mitigate risks.
*   **Unpatched Cacti Zero-Day (4HTTP2SHELL) Allows Unauthenticated RCE:** New details explain the attack chain for the unpatched Cacti zero-day, which allows unauthenticated remote code execution. While no active exploitation is confirmed, detection methods include monitoring logs and suspicious processes.
*   **PHP Security Updates Released to Fix Remote Code Execution Risks:** The PHP development team has released updates to fix two vulnerabilities (CVE-2026-109618 and CVE-2026-109619) that could lead to remote code execution. Administrators are urged to apply these patches immediately.
*   **Red Hat Patches Six Kernel Flaws in RHEL 9.4 Security Update:** Red Hat has released a security update for RHEL 9.4's Update Services for SAP Solutions, addressing six kernel vulnerabilities. This update can be applied as a live patch without requiring a system reboot.

**New Incidents and Breaches:**

*   **Japan's Largest Power Company JERA Confirms Cyberattack:** JERA, Japan's largest electric power company, has confirmed it was the target of a cyberattack. Details regarding the scope, impact, or data compromise have not yet been disclosed.
*   **CJ Olive Young Breach Exposes 2.3M Membership Numbers, PII:** South Korean retailer CJ Olive Young disclosed a data breach exposing personal information of 790 individuals and over 2.3 million membership numbers. Plaintext data for a subset of customers was leaked.
*   **New Balance Japan Discloses Customer Data Breach:** New Balance Japan has confirmed a data breach exposing customer records. Specific details on the attack vector or compromised data types have not yet been released.

**Security Incident Updates:**

*   **U.S. Air Force Cloud One Platform Breached, Sensitive Military Data at Risk:** Recent updates clarify that while unauthorized access occurred on the U.S. Air Force Cloud One platform, critical components were not compromised. A damage assessment is ongoing to determine the full scope of the intrusion.

## Articles in this publication
- [Android's November Patch Fixes Critical Zero-Click RCE, 'SMS of Death'](https://cyber.netsecops.io/articles/android-november-2026-security-update-patches-critical-zero-click-rce/) (critical)
  Google and Samsung have rolled out the November 2026 Android security update, addressing over 200 vulnerabilities. The patch fixes several critical flaws, including CVE-2026-58868, a zero-click remote code execution (RCE) vulnerability in the Android Framework that requires no user interaction to exploit. Another critical fix, CVE-2026-58882, resolves the 'SMS of Death' bug that could allow an attacker to remotely crash devices via a text message. The update covers Android versions 14 through 17 and includes specific patches for Samsung Galaxy devices.
- [U.S. Air Force Cloud One Platform Breached, Sensitive Military Data at Risk](https://cyber.netsecops.io/articles/us-air-force-cloud-one-platform-breached-by-hackers/) (critical)
  The U.S. Air Force's primary cloud computing platform, Cloud One, has suffered a major security breach discovered in November 2026. Attackers reportedly exploited a software vulnerability to access the system's control plane, creating a significant national security risk and potentially exposing sensitive tactical, personnel, and logistics data. The Air Force has paused migrations and revoked administrator privileges while U.S. Cyber Command investigates the full scope of the intrusion.
- [Unpatched Cacti Zero-Day (4HTTP2SHELL) Allows Unauthenticated RCE](https://cyber.netsecops.io/articles/unpatched-cacti-zero-day-4http2shell-allows-unauthenticated-rce/) (critical)
  A critical unpatched zero-day vulnerability, dubbed 4HTTP2SHELL, affects the Cacti network monitoring tool, allowing unauthenticated remote code execution with a publicly available PoC exploit. The flaw, present in version 1.2.31, is a SQL injection that can be triggered with four HTTP requests if the guest account is enabled.
- [Japan's Largest Power Company JERA Confirms Cyberattack](https://cyber.netsecops.io/articles/japans-largest-power-company-jera-hit-by-cyberattack/) (high)
  JERA, Japan's largest electric power company and a critical component of its national energy infrastructure, has publicly confirmed it was the target of a cyberattack. The company announced the incident on November 30, 2026, but has not yet disclosed details about the attack's scope, impact on operations, or whether data was compromised. This attack raises significant concerns about the security of Japan's critical infrastructure, following other recent high-profile breaches in the country.
- [CJ Olive Young Breach Exposes 2.3M Membership Numbers, PII](https://cyber.netsecops.io/articles/cj-olive-young-data-breach-exposes-customer-pii/) (medium)
  South Korean health and beauty retailer CJ Olive Young has disclosed a data breach following unauthorized external access to its systems on November 23, 2026. The incident exposed the personal information of 790 individuals, including customers and employees, and over 2.3 million membership numbers. For a subset of customers, plaintext data such as names, contact details, and dates of birth were leaked. The company has reported the breach to South Korean authorities and blocked the intrusion path.
- [Red Hat Patches Six Kernel Flaws in RHEL 9.4 Security Update](https://cyber.netsecops.io/articles/red-hat-patches-multiple-kernel-vulnerabilities-in-rhel-9-4/) (high)
  Red Hat has released an important security update for the kernel in Red Hat Enterprise Linux (RHEL) 9.4, specifically for its Update Services for SAP Solutions. The update addresses six vulnerabilities that could allow for denial of service, information disclosure, or other system impacts. The flaws affect the kernel's networking, Netfilter, and IP Virtual Server (IPVS) components. A key feature of the update is its delivery as a live patch, allowing administrators to apply the fixes without requiring a system reboot.
- [New Balance Japan Discloses Customer Data Breach](https://cyber.netsecops.io/articles/new-balance-japan-discloses-customer-data-breach/) (medium)
  New Balance Japan, the Japanese arm of the global sportswear brand, has confirmed it suffered a data breach that exposed customer records. The company announced the security incident on November 30, 2026, but has not yet released specific details on the attack vector, the scope of the breach, or the types of data compromised. This incident is the latest in a string of cyberattacks targeting major companies in Japan, raising concerns about the security of consumer data in the region.
- [PHP Security Updates Released to Fix Remote Code Execution Risks](https://cyber.netsecops.io/articles/php-releases-security-updates-to-fix-rce-vulnerabilities/) (high)
  The PHP development team has issued security updates for multiple supported versions of the programming language to address two vulnerabilities that could lead to remote code execution (RCE). The flaws are tracked as CVE-2026-109618 and CVE-2026-109619. Although no active exploitation has been reported in the wild, the UK's National Cyber Security Centre (NCSC) has issued an alert due to the high potential for impact. Administrators are strongly urged to identify all PHP instances and apply the patches immediately.

---
Source: https://cyber.netsecops.io/publications/daily-threat-publications-2026-11-30/
