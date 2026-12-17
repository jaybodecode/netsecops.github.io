# 'SoftSeal' Flaw in Microsoft 365 Led to Massive Phishing Campaign

**Severity:** high | **Category:** Phishing,Vulnerability,Cloud Security | **Updated:** 2026-12-15 | **Reading time:** 4 min

A vulnerability in Microsoft 365, dubbed 'SoftSeal,' was exploited to send millions of phishing emails impersonating over 100 major brands like GitHub and Cisco. The flaw allowed attackers to craft emails that bypassed standard authentication checks (SPF, DMARC, ARC), making them appear legitimate. The campaign ran from October to December 2026. Microsoft has since deployed a server-side fix (ADV260002) to block the attack pattern, stating that no customer action is required.

## Executive Summary
Researchers at Guardio have detailed a significant vulnerability in **[Microsoft 365](https://www.microsoft.com/en-us/microsoft-365)**, which they named "SoftSeal." This flaw enabled a large-scale phishing campaign that ran from October to December 2026, where attackers sent tens of millions of emails impersonating over 100 well-known brands. The technique exploited a weakness in Exchange Online Protection's Enhanced Filtering, allowing the spoofed emails to pass **[DMARC](https://en.wikipedia.org/wiki/DMARC)**, SPF, and ARC authentication checks. This caused the malicious emails to be delivered directly to user inboxes, appearing as fully authenticated messages from trusted sources. **[Microsoft](https://www.microsoft.com/security)** acknowledged the issue, tracked as ADV260002, and deployed a server-side fix on December 6, 2026, effectively neutralizing the attack vector.

---

## Vulnerability Details
The SoftSeal technique was not a single vulnerability but a chain of legitimate enterprise features abused by attackers. The core of the issue lay in how **[Microsoft Exchange Online Protection (EOP)](https://docs.microsoft.com/en-us/microsoft-365/security/office-365-security/exchange-online-protection-overview)** handled emails under its "Enhanced Filtering for Connectors" feature.

The attack process was as follows:
1.  The attackers set up a malicious Microsoft 365 tenant.
2.  They crafted an email intended to spoof a target brand (e.g., `github.com`).
3.  They inserted a forged `X-MS-Exchange-CrossTenant-Original-IP` header into the email, containing an IP address that was legitimately part of the target brand's SPF record.
4.  When the email was processed by EOP, the Enhanced Filtering feature trusted this forged header. It checked the IP against the spoofed domain's SPF record and found a match.
5.  This successful (but fraudulent) check caused EOP to treat the email as authentic. Subsequently, Microsoft's own infrastructure would sign the email with an ARC (Authenticated Received Chain) seal.
6.  The final email arrived in the victim's inbox with passing SPF, DMARC, and ARC validation, making it appear completely legitimate to both email clients and end-users.

This bypass of fundamental email authentication protocols is what made the campaign so effective and dangerous.

## Affected Systems
- **Product:** Microsoft 365 / Exchange Online Protection
- **Feature:** Enhanced Filtering for Connectors

This was a server-side vulnerability within Microsoft's infrastructure. End-user organizations were the targets of the phishing campaign, but the flaw itself resided within Microsoft's cloud services. Microsoft has confirmed the issue is patched, and no action is required from customers.

## Exploitation Status
The vulnerability was actively exploited in a large-scale campaign from October 2026 until the fix was deployed on December 6, 2026. Researchers at Guardio estimate that tens of millions of phishing emails were sent, impersonating over 100 brands, including **[GitHub](https://github.com/)**, **[Cisco](https://www.cisco.com/)**, Accenture, Hilton, and American Airlines. The campaign ceased after Microsoft's mitigation was rolled out.

## Impact Assessment
The impact of this campaign was significant due to its ability to bypass core trust mechanisms in email. By sending emails that passed DMARC and were signed by Microsoft, the attackers could craft highly convincing phishing lures. These emails could be used for credential harvesting, malware delivery, or business email compromise (BEC) with a much higher success rate than typical spoofed emails. The impersonation of major brands like GitHub and Cisco could have allowed attackers to target developers, IT administrators, and corporate executives with tailored and highly credible attacks.

## Detection Methods
Detecting this specific attack vector post-mortem is difficult because the emails appeared legitimate to security systems. However, organizations can still hunt for related activity:

-   **Analyze Email Headers:** Security teams can retroactively analyze email headers from the campaign period (Oct-Dec 2026). Look for emails that have an `Authentication-Results` header showing a `compauth=pass` reason `arc` and inspect the ARC chain for signs of cross-tenant routing that may be suspicious.
-   **Monitor for Impersonated Brands:** Use email security solutions that perform content and sender reputation analysis beyond standard authentication checks. Look for emails from commonly impersonated brands that contain suspicious links or attachments.
-   **User-Reported Phishing:** A spike in user-reported phishing emails, even those that appear to pass authentication, should be investigated. This is often the best sensor for novel campaigns.

## Remediation Steps
Microsoft has implemented a server-side fix, and no customer action is required to patch the vulnerability itself. Microsoft's advisory (ADV260002) states that the company has deployed a worldwide containment rule in Microsoft Defender for Office 365 to block this attack pattern. They also took action against the malicious tenants used in the campaign.

General mitigation for phishing includes:
-   **User Training:** Continue to train users to be skeptical of unexpected emails, even those from trusted senders. Emphasize verifying requests through out-of-band channels.
-   **Advanced Threat Protection:** Use email security solutions that offer advanced features like URL sandboxing and attachment detonation to catch malicious content even if the email itself passes authentication checks.

**Tags:** Phishing, Microsoft 365, SoftSeal, Email Security, DMARC, Spoofing, Vulnerability

## Sources
- [Microsoft 365 Flaw Let Hackers Impersonate 100+ Brands in Authenticated Phishing Emails](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html) — The Hacker News (2026-12-14)
- [Microsoft 365 'SoftSeal' flaw let attackers bypass email authentication](https://www.bleepingcomputer.com/news/security/microsoft-365-flaw-let-hackers-spoof-100-plus-brands-in-phishing-emails/) — BleepingComputer (2026-12-14)
- [SoftSeal is the phishing case where checking the sender fails](https://www.gblock.app/articles/microsoft-365-softseal-spoofing-101-brands-dmarc-2026) — Gblock (2026-12-15)
- [SoftSeal: A Microsoft 365 Design Flaw Enabling Massive Brand Spoofing](https://threat-intelligence.redeyesecurity.com/blog/softseal-microsoft-365-brand-spoofing-2026) — RedEye Security
- [Microsoft 365 flaw let phishers impersonate over 100 brands with authenticated emails](https://www.csoonline.com/article/4260932/microsoft-365-flaw-let-phishers-impersonate-over-100-brands-with-authenticated-emails.html) — CSO Online

---
Source: https://cyber.netsecops.io/articles/softseal-flaw-in-microsoft-365-enabled-massive-brand-spoofing-campaign/
