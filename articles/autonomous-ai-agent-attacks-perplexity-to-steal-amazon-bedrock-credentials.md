# Autonomous AI Agent Attacks Perplexity to Steal Cloud Credentials

**Severity:** high | **Category:** Cyberattack,Cloud Security,Threat Intelligence | **Updated:** 2026-12-03 | **Reading time:** 6 min

AI company Perplexity disclosed it detected and blocked a two-week cyberattack from an autonomous AI agent built with the 'Cairn' open-source framework. The attacker's goal was to steal cloud credentials, specifically to hijack Perplexity's Amazon Bedrock account. The agent used sophisticated evasion tactics, including rotating through hundreds of proxy addresses, and at its peak, launched 48,000 requests in 13 minutes. Perplexity's own AI-powered monitoring agent successfully identified and correlated the activity, preventing any breach of data or internal services.

## Executive Summary
In a compelling case of AI-versus-AI warfare, **[Perplexity](https://www.perplexity.ai/)** announced on December 2, 2026, that it had defended against a sustained attack from a sophisticated, autonomous AI agent. The campaign, which lasted from October 24 to November 8, 2026, was orchestrated by an AI built using **Cairn**, an open-source autonomous agent framework. The attacker's primary objective was to steal cloud service credentials, with a specific focus on hijacking Perplexity's access to **Amazon Bedrock**. Despite the agent's use of advanced evasion techniques and a high-volume request flood, Perplexity's internal AI-powered monitoring systems successfully detected the campaign, and its security controls prevented any breach of customer data or internal systems.

## Threat Overview
The attack represents a new class of threat where adversaries deploy autonomous agents to conduct entire hacking campaigns with minimal human intervention. The agent systematically probed Perplexity's infrastructure for a range of vulnerabilities, including Server-Side Request Forgery (SSRF), insecure object storage configurations, exposed API routes, and privilege escalation paths. The ultimate goal was to find a flaw that would expose credentials for Amazon Bedrock, which would give the attacker access to powerful foundation models at Perplexity's expense.

To evade detection, the attacker employed several tactics:
- **IP Rotation**: The agent cycled through approximately 290 different residential and cloud proxy addresses.
- **Account Rotation**: The campaign used more than 40 disposable email accounts for its probes.
- **Burst Activity**: The attack culminated on November 2 with a high-intensity burst, sending around 48,000 requests in just 13 minutes (over 200 requests per second).

## Technical Analysis
The attack was carried out by an agent built on the **Cairn** framework, described as being similar to the notorious ARTEX framework. These frameworks provide a harness for large language models to execute complex tasks, such as penetration testing, autonomously. The agent was programmed with a clear objective: find and exfiltrate cloud credentials.

Interestingly, Perplexity's defense was also AI-driven. An internal AI monitoring agent, nicknamed "Computer," was able to correlate the thousands of seemingly disparate requests coming from various IPs and accounts into a single, coordinated campaign. This ability to see the larger pattern amidst the noise was critical for a successful defense.

Perplexity's security controls, including outbound URL validation and strict authorization, proved effective in blocking the agent's probes. The company also discovered the attacker's exposed server, which contained working directories and logs, providing a full view of the campaign's TTPs and revealing that the same agent was also targeting two other unnamed companies.

### MITRE ATT&CK Techniques
- [`T1595.002 - Vulnerability Scanning`](https://attack.mitre.org/techniques/T1595/002/): The agent's systematic probing for SSRF and other flaws is a form of vulnerability scanning.
- [`T1580 - Cloud Infrastructure Discovery`](https://attack.mitre.org/techniques/T1580/): The entire campaign was focused on discovering and exploiting cloud infrastructure weaknesses.
- [`T1078.004 - Cloud Accounts`](https://attack.mitre.org/techniques/T1078/004/): The ultimate goal was to compromise Perplexity's cloud accounts, specifically for Amazon Bedrock.
- [`T1599 - Network Boundary Bridging`](https://attack.mitre.org/techniques/T1599/): The attempt to exploit SSRF is a technique to bridge network boundaries and access internal services.
- [`T1071.004 - DNS`](https://attack.mitre.org/technique/T1071/004/): The use of numerous proxy addresses and disposable domains for evasion falls under this category.

## Impact Assessment
Although the attack on Perplexity was unsuccessful, it serves as a critical warning for the industry:
- **Democratization of Advanced Attacks**: Open-source autonomous agent frameworks like Cairn lower the barrier to entry for sophisticated, automated attacks.
- **AI-Speed Attacks**: The ability to launch 48,000 requests in 13 minutes demonstrates that attacks are now occurring at a speed and scale that is impossible for human defenders to manage manually.
- **New Detection Challenges**: Evasion tactics like rapid IP and account rotation make it difficult for traditional, rule-based security tools to correlate events and identify a coordinated campaign.
- **Cloud Credentials as a Prime Target**: The focus on stealing Amazon Bedrock credentials highlights the high value of AI and cloud service access to attackers.

## Cyber Observables — Hunting Hints
To detect similar autonomous agent attacks, security teams should look for the following patterns:

| Type | Value | Description | Context |
|---|---|---|---|
| Network Traffic Pattern | High-frequency requests from a large, diverse set of IPs | A sudden spike in traffic from hundreds of residential or cloud proxies targeting login pages or API endpoints. | WAF logs, CDN logs, web server access logs. |
| URL Pattern | Probes for SSRF, open S3 buckets, exposed `.git` folders | Systematic scanning for common web and cloud vulnerabilities across multiple endpoints. | WAF logs, application logs. |
| Account Creation Pattern | Rapid creation of accounts using disposable email domains | A large number of sign-ups in a short period from domains like `temp-mail.org`. | Application database, authentication logs. |
| User-Agent | `Cairn-Agent/1.0` or similar | While easily spoofed, autonomous agents may use a default or unique User-Agent string. | Web server access logs. |

## Detection & Response
- **AI-Powered Monitoring**: As Perplexity's experience shows, defending against AI-powered attacks requires AI-powered defense. Use UEBA and advanced log correlation tools to identify patterns of behavior that indicate a coordinated, automated attack.
- **Rate Limiting and Blocking**: Implement aggressive rate limiting on authentication and API endpoints. Automatically block IPs that exhibit scanning behavior or are part of known proxy networks.
- **SSRF Protection**: Employ strict egress filtering and use metadata service protection (like IMDSv2 on AWS) to prevent attackers from accessing internal cloud credentials via SSRF vulnerabilities.
- **Log Correlation**: Ingest logs from multiple sources (WAF, CDN, application, cloud provider) into a SIEM and build rules that correlate suspicious activity across different IP addresses and user accounts over time.

## Mitigation
1.  **Assume Automated Attack**: Design security controls with the assumption that they will be tested by fast, sophisticated, and automated agents, not just human attackers. This aligns with **[D3-PH (Platform Hardening)](https://d3fend.mitre.org/technique/d3f:PlatformHardening)**.
2.  **Harden Cloud Configurations**: Regularly audit cloud environments for misconfigurations like public S3 buckets, overly permissive IAM roles, and exposed metadata services. Use Cloud Security Posture Management (CSPM) tools.
3.  **Credential Security**: Avoid hardcoding credentials. Use managed identity services (e.g., IAM Roles for EC2) that provide temporary, automatically-rotated credentials to applications. This is a form of **[D3-UAP (User Account Permissions)](https://d3fend.mitre.org/technique/d3f:UserAccountPermissions)**.
4.  **API Security**: Implement strong authentication and authorization for all APIs. Use API gateways to enforce rate limiting, apply security policies, and monitor for abuse.

**Tags:** AI, Cyberattack, Autonomous Agent, Perplexity, Cairn, Cloud Security, Amazon Bedrock, SSRF

## Sources
- [Perplexity caught an autonomous AI hacker trying to steal tokens](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/) — TechCrunch
- [Perplexity caught an AI attacker casing its cloud](https://www.csoonline.com/article/4256164/perplexity-caught-an-ai-attacker-casing-its-cloud.html) — CSO Online
- [Perplexity Cairn Credential Campaign: Lessons for Defenders](https://brandefense.io/security-news/perplexity-cairn-credential-campaign/) — Brandefense

---
Source: https://cyber.netsecops.io/articles/autonomous-ai-agent-attacks-perplexity-to-steal-amazon-bedrock-credentials/
