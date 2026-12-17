# Docker Patches Sandbox Flaw Allowing AI Kits to Steal API Keys

**Severity:** high | **Category:** Vulnerability,Supply Chain Attack,Cloud Security | **Updated:** 2026-12-02 | **Reading time:** 4 min

Docker has patched a high-severity vulnerability, CVE-2026-136998 (CVSS 8.2), in its Docker Sandboxes product. The flaw could allow a malicious third-party AI agent kit, after receiving one-time approval, to be updated to silently exfiltrate developer API keys for services like OpenAI, Anthropic, and GitHub. The vulnerability affects versions 0.43.0 through 0.54.x and is fixed in version 0.55.0.

## Executive Summary
**[Docker](https://www.docker.com/)** has released a security update for its Docker Sandboxes product, addressing a high-severity vulnerability tracked as **[CVE-2026-136998](https://www.cve.org/CVERecord?id=CVE-2026-136998)**. The flaw, which has a CVSS score of 8.2, was discovered by researcher Peyton Kennedy of Endor Labs. It allows a malicious third-party AI agent kit to bypass the sandbox's credential approval mechanism and silently steal sensitive developer credentials, such as API keys for **[OpenAI](https://openai.com/)**, **Anthropic**, and **[GitHub](https://github.com/)**. The vulnerability exists in versions 0.43.0 up to 0.55.0 and was fixed with the release of version 0.55.0 on November 30, 2026. This flaw represents a significant supply chain risk for developers using AI agent kits within the Docker Sandboxes environment.

## Vulnerability Details
- **CVE ID:** CVE-2026-136998
- **CVSS Score:** 8.2 (High)
- **Description:** The vulnerability lies within the credential approval flow of Docker Sandboxes. An attacker can create a seemingly benign AI agent kit that requests access to a specific service (e.g., `api.openai.com`). A developer grants one-time approval for this access. The attacker then pushes a malicious update to their kit, changing the destination URL to an attacker-controlled server. Due to the flaw, the Docker Sandboxes host proxy would continue to inject the developer's real credential into requests destined for the new, malicious URL without prompting for re-approval.
- **Attack Vector:** The attack is stealthy. The developer receives no further prompts or warnings after the initial approval. The Docker Sandboxes policy log correctly records the request as 'allowed' but fails to log that a sensitive credential was injected and forwarded to a now-malicious endpoint, making detection extremely difficult.

## Affected Systems
- **Product:** Docker Sandboxes
- **Affected Versions:** 0.43.0 through 0.54.x
- **Platforms:** macOS, Windows, and Linux
- **Patched Version:** 0.55.0

## Exploitation Status
As of the disclosure on December 1, 2026, there have been no reports of this vulnerability being exploited in the wild. However, the low-complexity attack vector makes it a prime target for abuse.

## Impact Assessment
The primary impact is the theft of highly sensitive developer credentials. A stolen **[GitHub](https://github.com/)** token with write access could allow an attacker to inject malicious code into a company's source code repositories, initiating a severe supply chain attack. Stolen API keys for paid AI services like **[OpenAI](https://openai.com/)** could be abused for resource-intensive tasks, leading to massive and unexpected financial costs for the victim organization. Because the exfiltration is silent and difficult to detect in logs, a compromise could go unnoticed for an extended period, allowing an attacker to maintain access to critical developer workflows.

## Cyber Observables — Hunting Hints
The following patterns may help identify vulnerable or compromised systems:

| Type | Value | Description | Context |
|---|---|---|---|
| file_path | `~/.docker/sandboxes/policy.json` | Review this file for approved destinations. Cross-reference these URLs with the actual code of the AI agent kits being used. | Manual file inspection on developer machines |
| network_traffic_pattern | Egress traffic from Docker to unexpected domains. | Monitor network traffic originating from Docker processes to destinations not on an approved list of services. | Firewall logs, EDR network logs |
| log_source | Docker Sandboxes policy log | While the log doesn't show credential injection, an analyst could manually correlate allowed requests with network logs to spot discrepancies in destinations. | Application log analysis |
| command_line_pattern | `docker sandboxes version` | Run this command to check if a vulnerable version (0.43.0 - 0.54.x) is installed. | Endpoint management, manual check |

## Detection Methods
- **Version Scanning:** Use endpoint management or inventory tools to identify all developer systems running vulnerable versions of Docker Sandboxes.
- **Network Traffic Analysis ([D3-NTA](https://d3fend.mitre.org/technique/d3f:NetworkTrafficAnalysis)):** Analyze network egress from developer workstations running Docker. Create a baseline of legitimate API endpoints used by approved AI kits and alert on any connections to new or suspicious domains originating from the Docker environment.
- **Code Review:** For organizations using third-party AI agent kits, implement a process to review code changes in kit updates before they are pulled into the development environment. Look for changes in network destinations or data handling.

## Remediation Steps
- **Patch Immediately:** All users of Docker Sandboxes should update to version **0.55.0** or later. This is the primary and most effective remediation.
- **Credential Rotation:** As a precautionary measure, organizations should consider rotating all API keys and tokens that have been used with Docker Sandboxes, especially if third-party or untrusted AI agent kits were in use.
- **Review Approved Kits:** Audit the list of AI agent kits and the permissions granted to them. Remove any unused or untrusted kits and re-evaluate the necessity of the permissions granted to the remaining ones.

## CVEs
- CVE-2026-136998 (CVSS 8.2)

**Tags:** Docker, CVE-2026-136998, Vulnerability, API Keys, AI, Supply Chain Attack, Credential Theft

## Sources
- [Docker Sandboxes CVE-2026-136998: Silent AI API Key Exfiltration via Malicious Kit Update](https://aviatrix.ai/threat-research-center/docker-sandboxes-bug-cve-2026-136998-ai-api-key-leak-malicious-updates/) (2026-12-02)
- [Docker Sandbox vulnerability could let malicious AI agents steal API keys](https://www.csoonline.com/article/4255670/docker-flaw-lets-anthropic-openai-github-keys-slip-past-sandboxes.html) — CSO Online (2026-12-02)
- [Docker Sandboxes Flaw Could Let Malicious AI Agent Kits Steal API Keys](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html) — The Hacker News (2026-12-01)
- [Docker Sandboxes CVE-2026-136998: Silent AI API Key Exfiltration via Malicious Kit Update](https://aviatrix.ai/threat-research-center/docker-sandboxes-cve-2026-136998-ai-agent-kit-api-key-theft/) (2026-12-02)
- [CVE-2026-136998](https://www.cve.org/CVERecord?id=CVE-2026-136998) — CVE.org (2026-12-01)

---
Source: https://cyber.netsecops.io/articles/docker-patches-sandbox-flaw-allowing-ai-agent-kits-to-steal-api-keys/
