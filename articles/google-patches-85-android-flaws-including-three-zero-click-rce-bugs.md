# Google Fixes 85 Flaws in Android, Including 3 Zero-Click RCE Bugs

**Severity:** critical | **Category:** Vulnerability,Mobile Security,Patch Management | **Updated:** 2026-12-03 | **Reading time:** 5 min

Google's December 2026 security update for Android addresses 85 vulnerabilities, including three high-severity zero-click flaws in Android 17 QPR2. Two of these, CVE-2026-59024 (CVSS 9.8) in the video decoder and CVE-2026-59039 in the IMS component, could allow for remote code execution without user interaction. A third, CVE-2026-49928, allows for proximal code execution. While Google reports no active exploitation, the severity of these vulnerabilities makes immediate patching critical for all Android users.

## Executive Summary
**[Google](https://www.google.com)** has released its December 2026 security update for the **[Android](https://www.android.com/)** operating system, addressing a total of 85 security flaws. The patch release is notable for fixing three high-severity vulnerabilities in Android 17 QPR2 that can be exploited without any user interaction, a class of bugs known as "zero-click." Two of these flaws could lead to remote code execution (RCE), representing a critical risk to users. The most severe of these, **CVE-2026-59024**, carries a CVSS score of 9.8. Although Google has stated there is no evidence of these vulnerabilities being actively exploited in the wild, their potential for silent, remote compromise makes updating to the latest security patch level an urgent priority for all Android device users.

## Vulnerability Details
The update addresses a wide range of flaws, but the three zero-click vulnerabilities are of primary concern.

- **CVE-2026-59024 (CVSS 9.8 - Critical)**: This is a logic error in the MPEG-2 video decoding component of Android. A specially crafted video file sent to a device could trigger an out-of-bounds write, leading to remote code execution. Because it affects a media processing component, an attacker could potentially trigger it by sending a message via a chat app or by tricking a user into visiting a webpage, with no further interaction required.

- **CVE-2026-59039 (High)**: This is a race condition vulnerability in the IP Multimedia Subsystem (IMS), which is used by mobile carriers for services like Voice over IP (VoIP) and Wi-Fi calling. An attacker could exploit this flaw to cause memory corruption, which could also lead to remote code execution.

- **CVE-2026-49928 (High)**: This is an integer overflow vulnerability that enables code execution. Unlike the other two, exploitation requires the attacker to be on a proximal or adjacent network (e.g., the same Wi-Fi network). While not fully remote, it is still considered zero-click as it requires no user interaction.

Another critical vulnerability, **CVE-2026-45530**, was also patched. This is a permission bypass in the APEX manifest reading code, but it requires local access to the device for exploitation.

## Affected Systems
The vulnerabilities affect devices running **Android 17 QPR2**. Protection is achieved by updating to a security patch level of **2026-12-01** or later. These updates are delivered to Google's Pixel devices directly and are provided to other Android manufacturers, who then release them for their own devices on their own schedules.

## Exploitation Status
As of the announcement on December 1, 2026, Google stated that it had received no reports of active customer exploitation or abuse for any of the 85 vulnerabilities patched in this update. However, zero-click RCEs are highly sought after by sophisticated threat actors and nation-state groups for targeted surveillance, so the risk of future exploitation is high.

## Impact Assessment
The potential impact of a successful zero-click RCE is severe. An attacker could gain complete control over an affected Android device without the owner's knowledge. This would allow them to:
- Read emails, text messages, and other sensitive data.
- Listen to calls and activate the microphone for eavesdropping.
- Track the user's location via GPS.
- Steal credentials for banking and other online accounts.
- Use the device as a pivot point to attack other networks.

Because no user interaction is needed, even security-conscious users are vulnerable. The discovery of three such flaws in a single monthly update is a significant event.

## Detection Methods
Detecting the exploitation of a zero-click vulnerability is extremely difficult for end-users and even for many security tools, as the attack is designed to be silent and leave minimal traces.
- **Network Monitoring**: For **CVE-2026-49928**, which requires adjacent network access, monitoring Wi-Fi network traffic for anomalous connections or malformed packets targeting specific devices could be a potential detection method for enterprise security teams.
- **Device Behavior**: Post-compromise, an EDR or Mobile Threat Defense (MTD) solution might detect anomalous behavior, such as unexpected processes running, unusual network traffic, or attempts to escalate privileges. However, sophisticated spyware is designed to evade this type of detection.

## Remediation Steps
1.  **Apply Security Updates**: The only effective remediation is to install the December 2026 Android security update. Users should go to `Settings > System > System update` to check for and apply the update. This is a direct application of **[D3-SU (Software Update)](https://d3fend.mitre.org/technique/d3f:SoftwareUpdate)**.
2.  **Enable Advanced Protection**: The update includes new opt-in features for Advanced Protection. Users can enable enhanced USB protection to block attacks from malicious charging cables or accessories, and a feature to prevent automatic reconnection to unsecured Wi-Fi networks.
3.  **Reboot Regularly**: While not a fix, regularly rebooting a device can sometimes disrupt the persistence mechanisms of some types of mobile spyware.
4.  **Limit Attack Surface**: Be cautious about the apps you install and the permissions you grant them. While this would not prevent a zero-click attack, it is a good general security practice.

## CVEs
- CVE-2026-59024 (CVSS 9.8)
- CVE-2026-59039
- CVE-2026-49928
- CVE-2026-45530

**Tags:** Android, Google, Vulnerability, Zero-Click, RCE, Patch Management, Mobile Security, CVE-2026-59024

## Sources
- [Three Zero-Click Bugs in Android Could Allow Remote Code Execution](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html) — The Hacker News

---
Source: https://cyber.netsecops.io/articles/google-patches-85-android-flaws-including-three-zero-click-rce-bugs/
