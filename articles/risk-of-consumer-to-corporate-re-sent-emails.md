# Employee Email Rules Let Phishing Bypass Corporate Security Gateways

**Severity:** medium | **Category:** Phishing,Threat Intelligence,Security Operations | **Updated:** 2026-12-04 | **Reading time:** 10 min

Unit 42 research reveals a significant security blind spot where employees' automated email re-sending rules from personal to corporate accounts allow phishing campaigns to bypass Secure Email Gateways (SEGs). A study of 37 organizations found that 90% of malicious emails routed this way evaded detection. Unlike forwarding, re-sending preserves original email headers, tricking security filters that rely on sender authentication. This creates an unmonitored entry point for threats directly into the corporate environment.

## Executive Summary

A new threat vector has been identified by **[Palo Alto Networks](https://www.paloaltonetworks.com/)**' **[Unit 42](https://unit42.paloaltonetworks.com/)** research team, exposing how employee-configured email rules can inadvertently create a significant backdoor for phishing attacks. When employees set up automated "re-sending" or "redirecting" rules on personal email accounts (e.g., Gmail, Yahoo) to their corporate inboxes, they create a channel that bypasses most corporate Secure Email Gateways (SEGs). Research across 37 organizations revealed that a staggering 90% of phishing emails sent through this vector successfully reached their targets' corporate mailboxes.

This technique abuses the `Resent-*` email header fields, which preserve the original sender's authentication data, making the email appear legitimate to many security filters. The threat is not theoretical; it is actively being used to deliver phishing lures into otherwise secured networks. This poses a direct risk of credential theft, malware deployment, and subsequent data breaches. The risk is magnified by the rise of internal AI tools, which could automatically process and act upon malicious content from these seemingly legitimate emails.

## Threat Overview

The core of this threat lies in the distinction between traditional email "forwarding" and "re-sending" (often labeled as "redirecting" in email clients like **[Microsoft](https://www.microsoft.com/)** **[Outlook](https://www.microsoft.com/en-us/microsoft-365/exchange/)**). While employees may use this feature for convenience to consolidate inboxes, they are unknowingly creating a high-risk entry point.

- **Standard Forwarding:** Creates a new email, wrapping the original message. The sender is the employee's personal account, and it is clearly marked as a forwarded message. SEGs can properly attribute the source.
- **Re-sending/Redirecting:** This mechanism, governed by RFC 5322, does not create a new message. Instead, it prepends `Resent-*` headers (`Resent-From`, `Resent-To`, `Resent-Date`) and passes the original email along. The original `From`, `To`, and `Subject` headers, along with their cryptographic signatures (e.g., SPF, DKIM), remain intact.

Because the re-sent email retains the original sender's authentication and appears to come from a trusted source (the employee's personal mail provider), it often satisfies the reputation and authentication checks of corporate SEGs. This allows consumer-targeted phishing campaigns to slip past enterprise defenses, arriving in a corporate inbox without any visual cues that it was forwarded. The recipient may believe the email was sent directly to their work address, and any reply will go directly to the original attacker, not the employee who redirected it.

## Technical Analysis

The bypass mechanism is rooted in how SEGs evaluate incoming mail. Many filters heavily weigh sender reputation and authentication signals like SPF, DKIM, and DMARC. The re-sending process is designed to preserve these signals.

When a personal mail server (e.g., `gmail.com`) re-sends an email to a corporate server (e.g., `corp.com`), the following occurs:
1.  An attacker sends a phishing email to `employee@gmail.com`.
2.  The employee has a rule to redirect all mail to `employee@corp.com`.
3.  The `gmail.com` server adds `Resent-*` headers to the original email and sends it to the `corp.com` mail server.
4.  The `corp.com` SEG inspects the email. It sees the original sender's headers are intact and may have valid SPF/DKIM records. The relaying server (`gmail.com`) is also highly reputable.
5.  The SEG, assessing these signals as legitimate, allows the email to pass through to the user's inbox.

The key artifacts for detection are the `Resent-*` headers, which are not typically present in direct person-to-person corporate email and serve as a clear indicator of this activity.

### MITRE ATT&CK Mapping
This attack technique involves several tactics:
- **[[T1566] Phishing](https://attack.mitre.org/techniques/T1566/):** This is the initial access vector used to deliver the malicious email to the employee's personal account.
- **[[T1566.002] Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/):** A common payload within the phishing email, designed to steal credentials or deliver malware.
- **[[T1562] Impair Defenses](https://attack.mitre.org/techniques/T1562/):** The core of the technique is a form of defense evasion, as it leverages a legitimate email feature to bypass security controls like SEGs.
- **[[T1078] Valid Accounts](https://attack.mitre.org/techniques/T1078/):** The threat actor abuses a legitimate, user-configured rule on the employee's personal account to facilitate entry into the corporate network.

## Impact Assessment

The business impact of this threat vector is significant. A successful phishing attack initiated through this channel can lead to:

- **Credential Compromise:** Attackers can steal corporate usernames and passwords, leading to unauthorized access to sensitive systems and data.
- **Malware and Ransomware Infection:** Malicious attachments or links can deploy malware, including ransomware, that can spread across the corporate network.
- **Data Breaches:** Compromised accounts can be used to exfiltrate sensitive corporate data, intellectual property, and customer information.
- **Financial Fraud:** Business Email Compromise (BEC) attacks can be facilitated once an attacker gains a foothold.
- **Compromise of AI Systems:** A novel risk highlighted by Unit 42 is that malicious content ingested via this vector could be indexed and acted upon by internal AI-driven workflows and assistants, potentially automating malicious actions without human intervention.

Because the entry point is a user's personal account configuration, it is outside the direct control of corporate IT and security teams, making it a challenging blind spot to manage without specific detection and policy measures.

## IOCs — Directly from Articles

No specific Indicators of Compromise (IOCs) such as IP addresses, domains, or file hashes were provided in the source article, as it describes a technique rather than a specific campaign.

## Cyber Observables — Hunting Hints

Security teams can proactively hunt for this activity by searching for the presence of specific email headers in their mail logs. The following patterns could indicate related activity:

| Type | Value | Description |
|---|---|---|
| String Pattern | `Resent-From:` | Header field indicating the email was redirected by a user. Its presence is anomalous in direct corporate email. |
| String Pattern | `Resent-To:` | Header field indicating the final recipient of a redirected email. |
| String Pattern | `Resent-Date:` | Header field providing the timestamp of the redirection. |
| Log Source | Email Headers | The raw headers of an email are the definitive source for identifying this redirection mechanism. |

## Detection & Response

Detecting this threat requires shifting focus from sender reputation alone to include analysis of email metadata and headers. 

### Detection Strategies
1.  **SIEM/Log Analysis:** Create detection rules in your SIEM to alert on any inbound emails containing `Resent-From`, `Resent-To`, or `Resent-Date` headers. This is a high-fidelity indicator that an email was not sent directly to the corporate recipient.

    ```yaml
    title: Inbound Email with Resent-* Headers Detected
    description: 'Detects inbound emails containing Resent-* headers, which indicates the message was redirected from another account and may have bypassed some security checks.'
    logsource:
      product: email_gateway
      service: smtp
    detection:
      keywords:
        - 'Resent-From:'
        - 'Resent-To:'
        - 'Resent-Date:'
      condition: keywords
    level: medium
    ```

2.  **Mail Flow Rule Configuration:** Configure your mail server (e.g., Microsoft Exchange, Google Workspace) with transport rules to identify and action these emails. Options include:
    - Quarantining the message for manual review.
    - Prepending a warning banner to the email body (e.g., "CAUTION: This email was redirected from a personal account and may not be safe.").
    - Increasing the spam confidence level (SCL) score.

### Response Actions
- Upon detection, investigate the original sender and the nature of the email.
- If malicious, block the original sender's domain/IP and remove the phishing email from all user inboxes.
- Notify the employee whose rule was abused and advise them to disable the redirecting feature in favor of safer alternatives or manual checks.

Relevant **D3FEND** techniques for detection include `Protocol Metadata Anomaly Detection` and `Network Traffic Analysis`.

## Mitigation

Mitigation requires a combination of policy, user education, and technical controls.

### Strategic Recommendations
- **[[M1017] User Training](https://attack.mitre.org/mitigations/M1017/):** Educate employees on the significant security difference between "forwarding" and "redirecting" emails. Discourage the use of automated redirection from personal accounts to work accounts.
- **Corporate Policy:** Establish a clear Acceptable Use Policy (AUP) that prohibits the automatic redirection of external, non-corporate email accounts to company-managed inboxes.

### Tactical Recommendations
1.  **[[M1037] Filter Network Traffic](https://attack.mitre.org/mitigations/M1037/):** Implement the mail flow rules described in the Detection & Response section to technically filter, block, or flag emails containing `Resent-*` headers. This is the most effective technical control.
2.  **[[M1047] Audit](https://attack.mitre.org/mitigations/M1047/):** Regularly audit mail logs for the presence of `Resent-*` headers to identify employees using this feature and assess the scope of the risk within the organization.
3.  **Defense-in-Depth:** Do not rely solely on email gateway security. Ensure robust endpoint protection (EDR), web filtering, and user authentication controls ([MFA](https://www.nist.gov/itl/glossary/multi-factor-authentication)) are in place to contain the impact if a phishing email does get through.

Relevant **D3FEND** countermeasures include `Inbound Traffic Filtering` and hardening application configurations.

**Tags:** Phishing, Email Security, Secure Email Gateway, Defense Evasion, Email Headers, RFC 5322, Threat Research

## Sources
- [The Risk of Consumer-to-Corporate Re-Sent Emails](https://unit42.paloaltonetworks.com/resent-email-phishing-bypass/) — Unit 42 (2026-12-03)

---
Source: https://cyber.netsecops.io/articles/risk-of-consumer-to-corporate-re-sent-emails/
