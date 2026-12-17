# Ledger Wallet Flaw Leaks Private Keys for Taproot Accounts

**Severity:** critical | **Category:** Vulnerability,Other | **Updated:** 2026-12-13 | **Reading time:** 5 min

Cryptocurrency hardware wallet maker Ledger has confirmed a critical vulnerability in its Bitcoin app that can leak the private key of a Taproot account. The flaw affects users who sent transactions from a Taproot address (starting with 'bc1p') using a Ledger Bitcoin app version older than 2.6.0. The issue is rooted in a randomness bug in a shared SDK used for transaction signing. Ledger has urged affected users to immediately update their app and, most importantly, move their funds from the compromised Taproot account to a new, secure one. Other account types and seven other device apps are also affected by the SDK bug, with updates available.

## Executive Summary
On December 11, 2026, **[Ledger](https://www.ledger.com/)**, a leading manufacturer of cryptocurrency hardware wallets, confirmed a **critical vulnerability** that could lead to the exposure of users' private keys. The flaw specifically impacts users of **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)** Taproot accounts (addresses starting with `bc1p`) who have signed an outgoing transaction using a **[Ledger](https://www.ledger.com/)** Bitcoin app with a version older than 2.6.0. The root cause is a bug related to insufficient randomness in a shared software development kit (SDK) used by the device apps for cryptographic signing. This flaw means that a portion of the private key could be calculated from the public signature data. **[Ledger](https://www.ledger.com/)** has issued an urgent two-part remediation plan: users must update their Bitcoin app and then immediately transfer all funds from the potentially compromised Taproot account to a newly generated account. The same SDK bug also affects seven other unnamed device apps.

## Vulnerability Details
*   **Product:** **[Ledger](https://www.ledger.com/)** Bitcoin App & other device apps
*   **Affected Versions:** Bitcoin app versions prior to 2.6.0
*   **Vulnerability Type:** Insufficiently Random Values (CWE-330)
*   **Impact:** Private Key Disclosure

The vulnerability lies in the process of generating a signature for a transaction. Cryptographic signatures require a random number (a 'nonce') to be secure. If this number is not truly random or is reused, it becomes possible for an attacker to solve for the private key using the publicly available transaction data (the signature and the public key).

In this case, the **[Ledger](https://www.ledger.com/)** SDK had a flaw that resulted in a predictable or non-unique nonce being used when signing a transaction from a Taproot account. By analyzing just one such transaction signature, an attacker could derive the user's private key and gain full control of their funds. The vulnerability is triggered only when *sending* funds *from* a Taproot account, as this is the action that requires a signature.

## Affected Systems
*   **[Ledger](https://www.ledger.com/)** hardware wallet users who have created a **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)** Taproot account (address starts with `bc1p`).
*   The vulnerability is only exposed if the user has signed at least one transaction *from* that account using a vulnerable app version (before 2.6.0).
*   Users of seven other unnamed device apps that rely on the same faulty SDK are also affected.
*   Native SegWit, nested SegWit, and legacy **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)** accounts are NOT affected by this specific flaw.

## Exploitation Status
It is unclear if this vulnerability has been exploited in the wild. However, now that it is public, any vulnerable transaction on the blockchain is a target. Attackers can retroactively scan the **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)** blockchain for transactions signed by vulnerable **[Ledger](https://www.ledger.com/)** app versions and attempt to derive the private keys. The urgency of **[Ledger](https://www.ledger.com/)'s** advice to move funds indicates that exploitation is considered practical and a serious risk.

## Impact Assessment
The impact for an affected user is total and irreversible loss of all cryptocurrency held in the compromised Taproot account. Once a private key is exposed, an attacker can sign transactions to transfer all funds to their own wallet. There is no recourse to recover stolen funds on a decentralized blockchain like **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)**. This incident severely damages user trust in the security of the **[Ledger](https://www.ledger.com/)** ecosystem, as the core promise of a hardware wallet is to keep private keys secure at all times, even during transaction signing.

## Cyber Observables — Hunting Hints
This vulnerability is not something that can be hunted for on a network or endpoint. The 'hunting' is done by attackers on the public blockchain. Users can check their own potential exposure:

| Type | Value | Description |
|---|---|---|
| Other | Bitcoin Address Prefix `bc1p` | Check if you have a Bitcoin account with an address starting with `bc1p`. |
| Other | Ledger Bitcoin App Version | Check if you have ever used a version of the Ledger Bitcoin app older than 2.6.0. |
| Other | Outgoing Transaction History | Check if you have ever sent a transaction *from* that `bc1p` account. If you have only received funds to it, you are not vulnerable. |

## Detection Methods
Detection is a matter of self-auditing. A user is potentially compromised if all three of the following conditions are true:
1.  They use a **[Ledger](https://www.ledger.com/)** device.
2.  They have a Taproot (`bc1p`) **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)** account.
3.  They have sent at least one transaction from that account at any point in the past while the app version was older than 2.6.0.

If these conditions are met, the user must assume their private key is compromised or at high risk of being compromised.

## Remediation Steps
**[Ledger](https://www.ledger.com/)** has provided a clear, two-step remediation process that must be followed exactly:

1.  **Update:** First, connect your **[Ledger](https://www.ledger.com/)** device to Ledger Live and update the **[Bitcoin](https://en.wikipedia.org/wiki/Bitcoin)** app to version 2.6.0 or newer. This prevents future transactions from being vulnerable.

2.  **Migrate Funds (CRITICAL):** This is the most important step. Updating the app does NOT fix the old, vulnerable signature that is already on the blockchain. The private key associated with that signature is potentially compromised forever. **You must create a new, fresh Bitcoin account and immediately transfer all funds from the old, vulnerable Taproot account to the new one.** This new account will have a new private key that has never been used and is therefore secure.

> **Warning:** Simply updating the app is not enough. Failure to move funds to a new account leaves them vulnerable to theft.

**Tags:** Cryptocurrency, Hardware Wallet, Private Key, Taproot, Randomness, Nonce

---
Source: https://cyber.netsecops.io/articles/ledger-wallet-flaw-leaks-private-keys-for-taproot-accounts/
