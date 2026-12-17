# Over 350 Million Consumer Records Exposed in Series of Data Breaches

**Severity:** high | **Category:** Data Breach,Cyberattack | **Updated:** 2026-12-14 | **Reading time:** 5 min

A rapid succession of data breaches disclosed in early December has impacted major companies including DoorDash, Avant, and Australia Post, exposing the personal information of over 350 million consumers. The DoorDash breach alone affected 273 million customers and was reportedly 'AI-assisted.' These incidents highlight an escalating trend of large-scale attacks on consumer data across food delivery, financial, and postal service sectors.

## Executive Summary
In early December 2026, a significant cluster of data breaches was disclosed, collectively exposing the personal records of more than 350 million individuals. The wave of incidents impacted several major companies, including **DoorDash**, financial services firm **Avant**, and **Australia Post**. The largest breach involved DoorDash, where attackers accessed the names, phone numbers, and addresses of 273 million customers, reportedly using "AI-assisted" methods. Other affected companies include **NRG Energy**, **Fnatic**, and **Conduent**. This series of breaches underscores the immense value of large consumer databases to cybercriminals and the increasing scale of attacks targeting them.

## Threat Overview
The breaches occurred across a diverse range of industries, demonstrating that no sector is immune. The attackers' motives appear to be focused on large-scale data theft for purposes such as identity theft, phishing campaigns, and sale on dark web marketplaces. The mention of an "AI-assisted" attack in the DoorDash incident, while vague, suggests that threat actors may be using advanced techniques to automate reconnaissance, exploit vulnerabilities, or bypass security controls at a scale not previously seen. This could involve using AI to discover API vulnerabilities, craft highly convincing phishing emails, or automate the process of data exfiltration.

### Breach Details:
- **DoorDash**: Over 273 million customers affected. Exposed data includes names, phone numbers, and addresses.
- **Avant**: Nearly 11 million individuals affected. The financial services firm has not detailed the specific data types compromised.
- **Australia Post**: Approximately 5 million customers and 335,000 current and former employees affected. Personal data was stolen.
- **Other Breaches**: **NRG Energy** and esports company **Fnatic** also reported incidents, with the full scope still being determined.

## Technical Analysis
While the source articles lack specific technical details on the attack vectors for each breach, we can infer likely TTPs based on common patterns in large-scale data theft.

- **Initial Access**: Could range from exploiting a vulnerability in a public-facing web application ([`T1190 - Exploit Public-Facing Application`](https://attack.mitre.org/techniques/T1190/)), successful phishing campaigns targeting employees with database access ([`T1566 - Phishing`](https://attack.mitre.org/techniques/T1566/)), or the use of stolen credentials for cloud infrastructure ([`T1078.004 - Cloud Accounts`](https://attack.mitre.org/techniques/T1078/004/)).
- **Discovery**: Once inside, attackers would perform reconnaissance to locate the databases containing valuable customer PII.
- **Collection**: Attackers would then query the databases to collect the target data ([`T1530 - Data from Cloud Storage Object`](https://attack.mitre.org/techniques/T1530/) or `T1074 - Data Staged`).
- **Exfiltration**: The collected data would be compressed and exfiltrated over an encrypted channel to avoid detection ([`T1048 - Exfiltration Over Alternative Protocol`](https://attack.mitre.org/techniques/T1048/)). The "AI-assisted" nature of the DoorDash attack may point to automated, low-and-slow exfiltration designed to blend in with normal traffic.

## Impact Assessment
The exposure of over 350 million records creates a massive pool of data for malicious actors. The immediate impact on affected individuals is a significantly increased risk of targeted phishing attacks, identity theft, and financial fraud. For the breached companies, the consequences are severe: substantial regulatory fines (under frameworks like GDPR and CCPA), costs associated with incident response and customer notifications, loss of customer trust, and long-term reputational damage. The concentration of these breaches in a short period suggests either a coordinated campaign by a single threat actor or multiple actors taking advantage of a widely known vulnerability or technique.

## IOCs — Directly from Articles
No specific Indicators of Compromise were provided in the source materials.

## Cyber Observables — Hunting Hints
To detect similar large-scale data theft, security teams should monitor for the following:

| Type | Value | Description |
|---|---|---|
| Log Source | `Database Audit Logs` | Unusually large queries or queries from non-application service accounts against customer data tables. |
| Network Traffic Pattern | Sustained, large outbound data transfers from database servers to external IP addresses. | A primary indicator of data exfiltration. |
| API Endpoint | `/api/v1/users/export` | High volume of requests to data export APIs, or access from unusual user agents or IP ranges. |
| Cloud Security Log | `S3 bucket permission change` | Alerts on public access being granted to S3 buckets or other cloud storage containing sensitive data. |

## Detection & Response
1.  **Data Loss Prevention (DLP)**: Implement DLP solutions that can detect and block the exfiltration of sensitive data patterns (e.g., PII, credit card numbers) over network channels and at the endpoint.
2.  **Database Activity Monitoring (DAM)**: Deploy DAM tools to monitor access to critical databases. Establish a baseline of normal query behavior and alert on anomalies, such as a service account suddenly attempting to export an entire table.
3.  **Cloud Security Posture Management (CSPM)**: Use CSPM tools to continuously monitor cloud environments for misconfigurations, such as publicly accessible S3 buckets or overly permissive IAM roles, which are common causes of data breaches.
4.  **User and Entity Behavior Analytics (UEBA)**: Employ UEBA to detect compromised employee or service accounts being used to access and exfiltrate data. This is part of D3FEND's [`User Behavior Analysis`](https://d3fend.mitre.org/technique/d3f:UserBehaviorAnalysis).

## Mitigation
1.  **Data Minimization**: Only collect and retain customer data that is absolutely necessary for business operations. Encrypt sensitive data both at rest and in transit ([`Data Encryption`](https://d3fend.mitre.org/technique/d3f:DataEncryption)).
2.  **Access Control**: Enforce the principle of least privilege. Ensure that employees and service accounts only have access to the specific data they need to perform their roles.
3.  **Vulnerability Management**: Maintain a robust vulnerability management program to identify and patch flaws in public-facing applications and systems before they can be exploited.
4.  **API Security**: Implement strong authentication and authorization controls for all APIs. Use rate limiting and input validation to protect against automated attacks.

**Tags:** Data Breach, DoorDash, Avant, Australia Post, PII, Cyberattack, AI

## Sources
- [Consumer Data Breaches December 2026: 500 Million Records](https://www.mafurad.com/blog/consumer-data-breaches-december-2026-500-million-records-20261213) — Mafurad (2026-12-13)
- [Confirmed Data Breaches December 2026](https://playciso.com/blog/confirmed-data-breaches-december-2026) — PlayCISO (2026-12-14)

---
Source: https://cyber.netsecops.io/articles/cluster-of-data-breaches-exposes-over-350-million-records/
