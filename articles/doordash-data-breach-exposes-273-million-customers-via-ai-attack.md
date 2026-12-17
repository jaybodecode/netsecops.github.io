# DoorDash Data Breach Attributed to AI Tools Exposes 273M Customers

**Severity:** high | **Category:** Data Breach,Cyberattack,Threat Intelligence | **Updated:** 2026-12-16 | **Reading time:** 4 min

Food delivery service DoorDash has suffered a massive data breach affecting over 273 million customers. The company stated the intrusion, which occurred between October and November 2026, was carried out using "automated AI tools." Compromised data includes customer names, email addresses, phone numbers, and physical delivery addresses. The scale of the breach was revealed after the data was obtained by the 'Have I Been Pwned' notification service. Financial information was reportedly not compromised.

## Executive Summary
**[DoorDash](https://www.doordash.com/)**, a leading food delivery company, has confirmed it was the victim of a large-scale data breach that exposed the personal information of over 273 million users. The company disclosed on December 3, 2026, that it had discovered an intrusion in November, attributing the attack to the use of "automated AI tools." The full scope of the breach became public on December 7, when the 'Have I Been Pwned' service added the dataset to its platform. The compromised information includes customer names, emails, phone numbers, and physical delivery addresses, posing a significant risk of follow-on phishing and social engineering attacks. DoorDash has stated that financial data and passwords were not accessed.

---

## Threat Overview
The attackers gained unauthorized access to DoorDash's systems for over a month, from October 22 to November 25, 2026. The company's statement highlighted the use of sophisticated methods, specifically mentioning "automated AI tools." While technical details are scarce, this suggests the attackers may have used AI-powered vulnerability scanners or exploit frameworks to rapidly identify and compromise a weakness in the company's infrastructure. The breach impacted customers across the United States, Canada, Australia, and New Zealand.

## Technical Analysis
DoorDash has not provided a technical breakdown of the "automated AI tools" used in the attack. However, this terminology likely refers to emerging offensive security tools that leverage large language models (LLMs) or machine learning to automate phases of an attack lifecycle. This could include:
- **Automated Reconnaissance:** AI tools to scan for and identify misconfigurations or vulnerabilities in public-facing applications and APIs.
- **Intelligent Fuzzing:** Using AI to generate novel inputs to test for vulnerabilities like SQL injection or insecure direct object references (IDOR) in APIs.
- **Exploit Generation:** In more advanced scenarios, AI could assist in crafting exploit code for a discovered vulnerability.

Given the scale of data exfiltrated, the attackers likely compromised a database or storage bucket containing customer records, possibly through a vulnerable API endpoint.

## Impact Assessment
The breach has exposed a massive amount of personally identifiable information (PII) for 273 million individuals.
- **Data Exposed:**
  - Full Names
  - Email Addresses
  - Phone Numbers
  - Physical drop-off locations and delivery addresses
- **Risks to Victims:** The combination of names with physical addresses and contact information creates a significant risk for users. This data can be used for highly targeted phishing campaigns, smishing (SMS phishing), identity theft, and even physical threats like stalking or burglary.
- **Dasher Data:** For a subset of delivery drivers ('Dashers'), the breach also exposed the number of deliveries made and referral bonus amounts.
- **Company Impact:** DoorDash faces significant reputational damage, potential regulatory fines under privacy laws like CCPA, and the cost of incident response and customer support.

DoorDash has confirmed that passwords in their hashed format, full payment card numbers, and bank account details were **not** compromised.

## IOCs — Directly from Articles
No specific Indicators of Compromise (IOCs) were mentioned in the source articles.

## Cyber Observables — Hunting Hints
Security teams at other e-commerce or delivery platforms should consider hunting for the following:
- **Anomalous API Usage:** Look for high-volume, repetitive requests to API endpoints that return user data. Pay attention to requests that cycle through user IDs or other parameters.
- **Atypical User Agents:** Monitor for user agent strings associated with common security scanning tools or Python libraries (`requests`, `httpx`), especially if they are accessing sensitive API endpoints.
- **Data Exfiltration Patterns:** Monitor network egress traffic for large, unexpected data transfers from production databases or application servers to unknown external IP addresses.

## Detection & Response
- **API Security Monitoring:** Implement dedicated API security tools that can baseline normal traffic and detect anomalous behavior, such as broken object-level authorization (BOLA/IDOR) attempts or large data responses.
- **Bot Detection:** Deploy bot management solutions to identify and block automated scraping and scanning activity before it can discover a vulnerability.
- **Web Application Firewall (WAF):** A properly configured WAF can help block common attack patterns, but may be less effective against sophisticated, AI-driven business logic abuse.

## Mitigation
- **API Security Best Practices:** Enforce strict authentication and authorization on all API endpoints. Implement rate limiting to prevent automated enumeration and scraping attacks.
- **Data Minimization:** Only store the data that is absolutely necessary for business operations and ensure it is properly classified and protected.
- **Vulnerability Management:** Conduct regular, in-depth penetration testing and vulnerability scanning, including dynamic application security testing (DAST) on all public-facing applications and APIs.
- **User Notification:** Affected users should be on high alert for phishing emails or text messages that claim to be from DoorDash or other services and leverage their leaked personal information.

**Tags:** Data Breach, DoorDash, AI, PII, Cyberattack

## Sources
- [DoorDash data breach leaks over 273M users' addresses](https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/) — TechCrunch (2026-12-07)
- [DoorDash data breach: what the AI-assisted attack took, and how businesses should defend against automated hacking](https://www.vgentive.com/insights/doordash-data-breach-ai-attack-what-to-do) (2026-12-07)
- [DoorDash disclosed on 3 December 2026 that unauthorised actors had gained access to user information](https://www.orcarouter.ai/blog/2026-10-22-doordash-automated-ai-tools-user-data-breach) (2026-12-07)
- [DoorDash Discloses Data Breach Stemming From AI-Assisted Intrusion](https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/) — SecurityWeek (2026-12-07)
- [imasters.com](https://imasters.com/news/doordash-confirms-data-breach-after-intrusion-using-automated-ai-tools)
- [buncosmos.ai](https://buncosmos.ai/news/global-cybersecurity-intelligence-briefing-7-december-2026)

---
Source: https://cyber.netsecops.io/articles/doordash-data-breach-exposes-273-million-customers-via-ai-attack/
