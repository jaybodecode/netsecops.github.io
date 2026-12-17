# 'ICU' phishing campaign targets US banks with over 800 fake domains

**Severity:** high | **Category:** Phishing,Threat Actor,Cyberattack | **Updated:** 2026-12-01 | **Reading time:** 6 min

A large-scale phishing campaign dubbed 'I See You' (ICU) is targeting customers of more than 170 U.S. banks and credit unions using 818 look-alike domains. The operation, detailed by KELA, primarily uses the .icu TLD and impersonates regional and community banks. Victims receive SMS or email lures with fake security alerts, directing them to cloned login pages hosted on a commercial phishing kit. The campaign aims to harvest online banking credentials ahead of the holiday season. Researchers were able to trace one of the campaign's servers to a suspected operator and have shared the information with law enforcement.

## Executive Summary
A widespread and sophisticated phishing operation named **"I See You" (ICU)** has been identified targeting the customers of over 170 U.S. financial institutions. The campaign, uncovered by cyber intelligence firm **[KELA](https://www.kelacyber.com/)**, leverages a massive infrastructure of 818 look-alike domains, many using the `.icu` top-level domain, to impersonate mostly regional and community banks. The operation uses classic social engineering lures, such as fake security alerts sent via SMS (smishing), to drive victims to high-quality clones of their bank's login page. These pages are powered by a commercial phishing-as-a-service kit designed to steal online banking credentials. In a significant development, researchers were able to de-anonymize one of the campaign's operators by correlating server data with logs from a previous malware infection, and have reported the individual to law enforcement.

---

## Threat Overview
The ICU campaign is a large-scale, systematic effort to harvest banking credentials. Its key characteristics include:
- **Massive Infrastructure:** The use of 818 registered domains demonstrates a significant investment and commitment by the operators.
- **Targeting of Smaller Banks:** The campaign focuses on regional and community banks, likely because their customers may be less prepared for such attacks and the institutions may have fewer resources for takedown efforts.
- **Phishing-as-a-Service (PaaS) Model:** The attackers are using a commercial phishing kit, which provides them with pre-built, high-fidelity bank login page templates and backend infrastructure for capturing credentials.
- **Multi-Channel Lures:** Victims are targeted through both email and SMS text messages, increasing the campaign's reach.
- **Social Engineering:** The lures are designed to create a sense of urgency, typically involving fake alerts about suspicious transactions or account lockouts.

KELA's investigation found that while many of the domains were inactive or taken down, 67 were still actively serving phishing content as of late November 2026. By analyzing the infrastructure, they were able to identify 21 origin servers behind the **[Cloudflare](https://www.cloudflare.com/)** proxy.

---

## Technical Analysis
The campaign follows a standard but effective phishing methodology. The operator attribution is the most technically interesting aspect of this case.

### MITRE ATT&CK Techniques
- **[`T1583.001 - Acquire Infrastructure: Domains`](https://attack.mitre.org/techniques/T1583.001/):** The attackers registered 818 domains to support their campaign.
- **[`T1566.002 - Spearphishing Link`](https://attack.mitre.org/techniques/T1566.002/):** The campaign uses email and SMS messages containing malicious links to lure victims.
- **[`T1598.003 - Spearphishing via Service`](https://attack.mitre.org/techniques/T1598.003/):** The use of SMS (smishing) is a key delivery vector.
- **[`T1204.002 - Malicious Link`](https://attack.mitre.org/techniques/T1204.002/):** User execution is triggered by clicking the link in the phishing message.
- **[`T1539 - Steal Web Session Cookie`](https://attack.mitre.org/techniques/T1539/):** While not explicitly stated, modern phishing kits often attempt to steal session cookies in addition to credentials to bypass MFA.
- **[`T1040 - Behavior Prevention on Endpoint`](https://attack.mitre.org/techniques/T1040/):** The phishing kit prompts for the password twice to increase the likelihood of capturing the correct credentials.

### Operator Attribution
KELA's breakthrough came from pivoting from an identified origin server to infostealer malware logs from 2021, 2023, and 2026. These logs contained data from the operator's own infected computer, which included details that allowed for their probable identification. This highlights how data from separate security incidents can be correlated to unmask threat actors.

---

## Impact Assessment
The primary impact is the direct financial risk to customers of the 170+ targeted banks. Stolen credentials can be used to drain accounts, apply for fraudulent loans, or conduct unauthorized wire transfers. For the affected banks, the campaign can lead to significant fraud losses, increased customer support costs, and reputational damage. The focus on smaller institutions can be particularly devastating, as they may have a smaller capital base to absorb fraud losses. The timing of the campaign before the holiday season is intentional, designed to capitalize on a period of high transaction volume and consumer distraction.

---

## IOCs — Directly from Articles
No specific domains, IP addresses, or hashes were provided in the source articles.

---

## Cyber Observables — Hunting Hints
Financial institutions can hunt for this activity using the following patterns:

| Type | Value | Description |
|---|---|---|
| domain | `*.icu` | A large number of domains for this campaign used the .icu TLD. Monitor for newly registered domains impersonating your brand with this TLD. | 
| certificate_subject | `CN=*yourbankname*.icu` | Monitor Certificate Transparency logs for SSL certificates issued to domains that mimic your brand's name. | 
| network_traffic_pattern | Referer headers from webmail/SMS gateways leading to your login page. | A spike in traffic from these sources could indicate a phishing campaign in progress. | 
| log_source | `Anti-phishing service reports` | Proactively monitor services that track phishing domains and takedowns for mentions of your brand. | 

---

## Detection & Response
Combating large-scale phishing requires a multi-layered approach.

### Detection Strategies
1.  **Domain Monitoring:** Proactively monitor for newly registered domains that are typosquats or combosquats of your brand name. Services can automate this process using Certificate Transparency logs and domain registration data.
2.  **DMARC, DKIM, SPF:** Implement and enforce these email authentication standards to prevent direct spoofing of your domain in email-based lures. This is a form of D3FEND's [`Sender ID Verification`](https://d3fend.mitre.org/technique/d3f:SenderIDVerification).
3.  **URL Analysis:** Use security gateways that can analyze URLs in real-time to detect and block links to known phishing sites. This aligns with D3FEND's [`URL Analysis`](https://d3fend.mitre.org/technique/d3f:URLAnalysis).

### Response Actions
-   Work with domain registrars and hosting providers to initiate takedown procedures for the identified phishing domains.
-   Report the fraudulent domains to browser blacklisting services like Google Safe Browsing and Microsoft Defender SmartScreen.
-   If a customer reports falling for the phish, immediately lock their online banking access and guide them through a secure password reset process.

---

## Mitigation
User education and technical controls are both essential for mitigating phishing risk.

### Strategic Mitigation
- **Multi-Factor Authentication (MFA):** The single most effective control against credential theft is phishing-resistant MFA (e.g., FIDO2/WebAuthn). Even less-strong forms of MFA (like TOTP apps) provide significant protection over passwords alone. This is a direct implementation of D3FEND's [`Multi-factor Authentication`](https://d3fend.mitre.org/technique/d3f:Multi-factorAuthentication).
- **Customer Awareness Campaigns:** Regularly educate customers on how to spot phishing attempts, emphasizing that the bank will never ask for their password or full account number via email or SMS.

### Tactical Mitigation
1.  **Brand Monitoring:** Subscribe to brand monitoring or digital risk protection services that specialize in detecting and taking down phishing infrastructure.
2.  **Limit Login Information:** Design login pages to not confirm whether a username is valid or not until after a password attempt, which can slow down attackers.
3.  **Session Anomaly Detection:** Implement backend systems to detect anomalous login behavior, such as logins from a new device or geographic location shortly after a password reset.

**Tags:** Phishing, ICU, Smishing, Credential Theft, Banking, Phishing-as-a-Service

## Sources
- [‘ICU’ phishing campaign targets US bank customers with 818 domains](https://cyberinsider.com/us-banks-phishing-campaign-818-fake-domains/) — Cyber Insider (2026-11-27)
- [Pre-holiday phishing: 818 fake US bank sites exposed](https://www.kelacyber.com/resources/research/icu-bank-phishing-report/) — KELA (2026-11-25)
- [“I See You” Phishing Campaign With 818 Fake Domains Target US Bank Customers](https://gbhackers.com/818-fake-banking-websites/) — GBHackers on Security (2026-11-30)
- [ICU Phishing Campaign: 818 Fake US Banking Domains](https://brandefense.io/security-news/icu-bank-phishing-campaign-818-fake-sites/) — Brandefense (2026-12-01)

---
Source: https://cyber.netsecops.io/articles/icu-phishing-campaign-uses-818-domains-to-target-us-bank-customers/
