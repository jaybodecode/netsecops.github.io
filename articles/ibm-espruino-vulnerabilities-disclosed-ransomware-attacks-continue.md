# IBM, Espruino Vulns Disclosed; Ransomware Groups List New Victims

**Severity:** medium | **Category:** Vulnerability,Ransomware,Patch Management | **Updated:** 2026-11-29 | **Reading time:** 4 min

IBM addressed a high-severity denial-of-service flaw (CVE-2026-1605) in its webMethods Integration Server, while a critical remote code execution vulnerability (CVE-2026-138304) was patched in the Espruino JavaScript interpreter for microcontrollers. Concurrently, ransomware activity remains high, with groups like Rhysida and Pear claiming 11 new victims in a 24-hour period.

## Executive Summary
This report covers several recent security events, including vulnerability disclosures from **[IBM](https://www.ibm.com)** and Espruino, and an update on ransomware activity. IBM has released patches for a high-severity denial-of-service (DoS) vulnerability, **[CVE-2026-1605](https://www.cve.org/CVERecord?id=CVE-2026-1605)**, in its webMethods Integration Server. A separate critical out-of-bounds write vulnerability, **[CVE-2026-138304](https://www.cve.org/CVERecord?id=CVE-2026-138304)**, was patched in the **Espruino** JavaScript interpreter for microcontrollers. In the threat landscape, ransomware campaigns continue unabated, with the **[Rhysida](https://malpedia.caad.fkie.fraunhofer.de/actor/rhysida)** and Pear ransomware groups being particularly active.

--- 

## Vulnerability Analysis

### IBM webMethods Integration Server DoS (CVE-2026-1605)
- **Vulnerability Details:** A high-severity (CVSS 7.5) uncontrolled resource consumption vulnerability exists in the embedded Eclipse Jetty component of IBM's webMethods Integration Server. The flaw is in the `GzipHandler` class. When the server receives a compressed HTTP request but is configured to send an uncompressed response, it can lead to a memory leak. A remote attacker can repeatedly send such requests to exhaust server memory, causing a denial-of-service condition.
- **Affected Systems:**
  - webMethods Integration Server 10.15 (up to IS_10.15_Fix28)
  - webMethods Integration Server 11.1 (up to IS_11.1_Fix13)
  - webMethods Integration Server 12.1 (up to IS_12.1_Fix3)
- **Remediation:** IBM has released core fixes to address the vulnerability. Administrators should apply the relevant patches for their version.

### Espruino RegExp Engine RCE (CVE-2026-138304)
- **Vulnerability Details:** A critical vulnerability exists in the RegExp (Regular Expression) engine of Espruino, a JavaScript interpreter for microcontrollers. The flaw is an out-of-bounds write in the `matchhere` function, which can be triggered remotely. A publicly available proof-of-concept demonstrates how this can be exploited to achieve remote code execution on the affected device.
- **Affected Systems:** Espruino versions up to 2v29.
- **Remediation:** Users should update to a patched version containing the fix identified by commit `54983bbe8f3c3fed46e5416c9e60bf00bbc98137`.

## Threat Overview: Ransomware Activity
According to tracking by Ransomnews, ransomware activity remains consistently high. In a 24-hour period leading up to November 29, 2026, six different ransomware operators listed a total of 11 new victim organizations on their data leak sites. 

- The **Rhysida** ransomware group was the most prolific, claiming four new victims.
- The **Pear** ransomware group was second, listing three new victims.

The data highlights the persistent and high-volume nature of double-extortion ransomware attacks, with a seven-day average of 43 new victims per day. These groups continue to target organizations across various sectors globally, encrypting data and threatening to leak it if the ransom is not paid.

## Technical Analysis & MITRE ATT&CK
- **CVE-2026-1605 (IBM DoS):** This vulnerability maps to **[`T1499.003 - OS Exhaustion Flood`](https://attack.mitre.org/techniques/T1499/003/)**, where an attacker consumes system resources (in this case, memory) to cause a denial of service.
- **CVE-2026-138304 (Espruino RCE):** This maps to **[`T1203 - Exploitation for Client Execution`](https://attack.mitre.org/techniques/T1203/)**, as an attacker sends malicious input (a crafted regular expression) that is processed by the client (the microcontroller) to execute arbitrary code.
- **Ransomware:** The activity described maps to **[`T1486 - Data Encrypted for Impact`](https://attack.mitre.org/techniques/T1486/)** for the encryption phase and **[`T1071.001 - Web Protocols`](https://attack.mitre.org/techniques/T1071/001/)** for exfiltrating data to the leak site.

## Impact Assessment
- The **IBM vulnerability** could lead to significant business disruption for organizations relying on the webMethods Integration Server for critical processes. A sustained DoS attack could bring operations to a halt.
- The **Espruino vulnerability** is critical for any IoT or embedded systems using the interpreter. RCE on a microcontroller could allow an attacker to take full control of the device, potentially impacting physical systems in industrial, commercial, or consumer environments.
- The ongoing **ransomware attacks** continue to pose a severe threat of financial loss, data breach, and operational downtime for organizations worldwide.

## IOCs — Directly from Articles
No specific Indicators of Compromise (IOCs) were mentioned in the source articles.

## Detection & Response
- **For CVE-2026-1605:** Monitor memory utilization on webMethods Integration Servers. A steady, unexplained increase in memory consumption could indicate exploitation attempts. Analyze web server logs for a high volume of compressed requests from a single source.
- **For CVE-2026-138304:** Detection on microcontrollers is challenging. The best approach is proactive patching. For devices that cannot be patched, network-level monitoring for anomalous traffic originating from the device post-compromise may be possible.
- **For Ransomware:** Deploy EDR solutions that can detect ransomware behavior (e.g., rapid file encryption, deletion of volume shadow copies). Monitor for data exfiltration patterns, such as large uploads to cloud storage providers.

## Mitigation
- **[`M1051 - Update Software`](https://attack.mitre.org/mitigations/M1051/):** The primary mitigation for both CVEs is to apply the patches provided by IBM and the Espruino project.
- **[`M1049 - Antivirus/Antimalware`](https://attack.mitre.org/mitigations/M1049/):** For ransomware, a multi-layered defense including up-to-date EDR, email security, and user training is essential.
- **Data Backup:** Maintain regular, offline, and tested backups to ensure recovery from a ransomware attack without paying the ransom.

## CVEs
- CVE-2026-1605 (CVSS 7.5)
- CVE-2026-138304 (CVSS 5.5)

**Tags:** vulnerability, ibm, espruino, dos, rce, ransomware, rhysida

## Sources
- [Security Bulletin: An uncontrolled resource consumption vulnerability in the embedded Jetty of IBM webMethods Integration Server (CVE-2026-1605)](https://www.ibm.com/support/pages/node/7298527) — IBM (2026-11-28)
- [Security Bulletin: An uncontrolled resource consumption vulnerability in the embedded Jetty of IBM webMethods Integration Server (CVE-2026-1605)](https://vulners.com/ibm/3136CC358DA77CFA034740678DC87A786C6056F4B0664D4D2CA02C0339166FDD) — Vulners (2026-11-28)
- [Espruino RegExp Engine matchhere out-of-bounds write](https://vuldb.com/vuln/445128) — VulDB (2026-11-29)
- [CVE-2026-138304](https://www.cve.org/CVERecord?id=CVE-2026-138304) — CVE (2026-11-29)
- [NVD - CVE-2026-138304](https://nvd.nist.gov/vuln/detail/CVE-2026-138304) — NIST NVD (2026-11-29)
- [Ransomware Attacks Today](https://ransomnews.com/ransomware-attacks-today/) — Ransomnews (2026-11-29)

---
Source: https://cyber.netsecops.io/articles/ibm-espruino-vulnerabilities-disclosed-ransomware-attacks-continue/
