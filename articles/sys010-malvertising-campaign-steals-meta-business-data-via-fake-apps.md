# SYS010 Malvertising on Meta Steals Business Data via Malicious Browser Extensions

**Severity:** high | **Category:** Malware,Phishing,Data Breach | **Updated:** 2026-11-27 | **Reading time:** 5 min

A malvertising campaign dubbed 'SYS010' is targeting Meta Business account holders with paid ads promoting fake animated wallpaper apps. According to Bitdefender, the campaign, first seen in October 2026, tricks users into running a loader that force-installs malicious browser extensions for Chrome, Edge, and Firefox. These extensions are designed to steal session cookies, ad account information, payment details, and can even read and delete emails from connected Gmail and Outlook accounts to hide the compromise.

## Executive Summary

Researchers at **[Bitdefender](https://www.bitdefender.com/)** have identified an ongoing malvertising campaign, tracked as **SYS010**, that uses paid advertisements on **[Meta](https://about.facebook.com/)** platforms to distribute malware targeting Meta Business accounts. The campaign, which is an evolution of the earlier "SYS01" operation, promotes free animated wallpaper apps that serve as a decoy. When a user downloads and runs the installer, a malicious loader force-installs a browser extension for **[Google Chrome](https://www.google.com/chrome/)**, **[Microsoft Edge](https://www.microsoft.com/edge)**, or **[Mozilla Firefox](https://www.mozilla.org/firefox/)**. This extension then steals session cookies, advertising account data, and financial information. The Chrome version has advanced capabilities, including the ability to read and delete recent emails from linked **Gmail** and **[Outlook](https://www.microsoft.com/microsoft-365/outlook)** accounts, allowing the attackers to intercept security alerts and cover their tracks.

---

## Threat Overview

The attack chain begins with a user clicking a paid ad on a Meta platform that impersonates legitimate software like Wallpaper Engine. The ad directs them to a deceptive website hosting a ZIP archive.

1.  **Decoy and Loader:** The ZIP file contains a legitimate, digitally signed application that runs as a decoy, while a malicious loader executes in the background.
2.  **Forced Extension Installation:** The loader abuses legitimate enterprise browser management features (e.g., Group Policy on Windows) to force-install a malicious browser extension. This method also prevents the user from easily removing or disabling the extension via the browser's UI.
3.  **Data Theft:** Once installed, the extension gains access to the user's browser activity. It is specifically designed to steal:
    *   Browser session cookies, allowing account takeover.
    *   Meta Business account information, including ad account IDs, ad spend, and payment details.
4.  **Email Interception (Chrome only):** The Chrome variant can access the user's connected Gmail or Outlook account to read, upload, and permanently delete up to 50 recent emails. This is a powerful technique to intercept MFA codes, password reset links, and security notifications from Meta, effectively hiding the compromise from the victim.

The campaign has a global reach, with infrastructure requests observed from numerous countries across multiple continents.

---

## Technical Analysis

The SYS010 campaign combines social engineering with technical abuse of legitimate browser features:

*   **User Execution:** The initial trigger is the user running the downloaded executable ([`T1204.002 - Malicious File`](https://attack.mitre.org/techniques/T1204/002/)).
*   **Defense Evasion & Persistence:** The malware achieves persistence and evades simple removal by installing itself as a managed browser extension ([`T1176 - Browser Extensions`](https://attack.mitre.org/techniques/T1176/)). This is a more robust method than typical extension sideloading.
*   **Credential Access:** The primary goal is to steal active session cookies to bypass MFA and take over accounts ([`T1539 - Steal Web Session Cookie`](https://attack.mitre.org/techniques/T1539/)).
*   **Collection:** The malware collects sensitive data directly from the browser's interaction with the Meta Business platform. The Chrome version also collects data from email accounts ([`T1114.002 - Remote Email Collection`](https://attack.mitre.org/techniques/T1114/002/)).

By categorizing compromised accounts based on their advertising budgets, the attackers can prioritize high-value targets for monetization, likely by running their own ad campaigns using the victim's funds or selling access to the accounts.

---

## Impact Assessment

Victims of the SYS010 campaign face several risks:

*   **Financial Loss:** Attackers can take over ad accounts and use the associated payment methods to run their own fraudulent ad campaigns, leading to direct financial losses.
*   **Account Lockout:** The ability to intercept and delete emails can prevent victims from recovering their accounts after they have been compromised.
*   **Data Breach:** The theft of business data, ad performance metrics, and customer information from the Meta Business suite constitutes a data breach.
*   **Reputational Damage:** Loss of control over a corporate social media presence can lead to reputational harm.

---

## IOCs — Directly from Articles

No specific Indicators of Compromise (IOCs) were mentioned in the source articles.

---

## Cyber Observables — Hunting Hints

System administrators and security teams can hunt for this activity by checking for:

| Type | Value | Description | Context |
|---|---|---|---|
| `registry_key` | `HKLM\SOFTWARE\Policies\Google\Chrome\ExtensionInstallForcelist` | Check this registry key for unexpected or unauthorized entries forcing extension installation. | Windows Registry, EDR |
| `file_path` | `C:\Users\[Username]\AppData\Local\[Browser]\User Data\Default\Extensions` | Review installed browser extensions for any that are unfamiliar or were not installed by the user. | Endpoint File System, EDR |
| `log_source` | Email server logs | Monitor for unusual email deletion activity or access from unfamiliar clients, if logs are available. | Microsoft 365/Google Workspace Audit Logs |

---

## Detection & Response

*   **Browser Extension Auditing:** Regularly audit installed browser extensions across the enterprise. Use EDR or system management tools to get an inventory of all extensions and compare it against an approved list.
*   **Policy Monitoring:** Monitor for changes to browser policies in the Windows Registry or via Group Policy that would force-install extensions.
*   **User Training:** Educate users, especially those managing corporate social media and advertising accounts, about the risks of malvertising and downloading software from unvetted sources.

---

## Mitigation

*   **Restrict Extension Installation ([M1033 - Limit Software Installation](https://attack.mitre.org/mitigations/M1033/)):** Use browser management policies to block users from installing extensions from outside the official web store and create an allowlist of approved extensions required for business purposes.
*   **User Training ([M1017 - User Training](https://attack.mitre.org/mitigations/M1017/)):** This is a key mitigation. Train users to be skeptical of ads, even on trusted platforms, and to only download software from official vendor websites.
*   **Endpoint Protection:** Use a reputable endpoint protection solution that can detect and block malicious loaders and scripts before they can install the malicious extension.
*   **Principle of Least Privilege:** Employees managing social media accounts should use standard, non-administrator user accounts for their daily work to limit the malware's ability to modify system-level policies.

**Tags:** malvertising, malware, browser extension, Meta, Facebook, cookie theft, SYS010

## Sources
- [SYS010 Malvertising Campaign Uses Fake Wallpaper Apps to Steal Meta Business Data](https://www.bitdefender.com/en-us/blog/labs/sys010-reloaded-malvertising-campaign-targeting-meta-business-accounts) — Bitdefender (2026-11-26)
- [SYS010 Malware Abuses Browser Management to Target Meta Business Accounts](https://cyberinsider.co.uk/sys010-malware-targets-corporate-advertising-accounts/) — Cyber Insider (2026-11-27)
- [Fake Animated Wallpaper Ads on Facebook Distribute Malware](https://hackread.com/facebook-ads-fake-wallpapers-sys010-malware-windows/) — HackRead (2026-11-26)
- [What is SYS010 malvertising and what should you do?](https://brandefense.io/security-news/sys010-malvertising-meta-business-accounts/) — Brandefense (2026-11-26)
- [SYS010 Steals Meta Business Access and Email Through Browser Management Abuse](https://mallory.ai/stories/01a21720-f2b5-75ca-a272-abe994cc9776) — Mallory (2026-11-26)

---
Source: https://cyber.netsecops.io/articles/sys010-malvertising-campaign-steals-meta-business-data-via-fake-apps/
