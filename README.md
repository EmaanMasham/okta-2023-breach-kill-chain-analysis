# Okta Customer Support System Breach (2023) — Kill Chain & Trust Boundary Analysis

A structured incident analysis of the September–October 2023 breach of Okta's customer support case management system, mapping the intrusion across the Cyber Kill Chain and MITRE ATT&CK framework, identifying crossed trust boundaries, and outlining technical mitigations.

📄 **[Read the Full Incident Analysis Report (PDF)](./Okta-2023-Support-Breach-Analysis.pdf)**

---

## Attack Stages Summary

| Stage | Activity & Mechanism | MITRE ATT&CK |
| :--- | :--- | :--- |
| **Reconnaissance** | Identified Okta support staff and compromised an employee's personal Google profile. | `T1591`, `T1586` |
| **Delivery** | Extracted corporate support service account credentials synced via Chrome Browser Profile Sync. | `T1078` |
| **Exploitation** | Accessed support tickets and extracted live session cookies/tokens from customer-uploaded HAR files. | `T1539` |
| **Actions on Objectives** | Exfiltrated HAR files for 134 customers (including 1Password, Cloudflare, and BeyondTrust), attempted session hijacking at 5 customer environments, and downloaded a directory of all support system users. | `T1539`, `T1591` |

*(Note: Weaponization, Installation, and Command & Control were not required as the attacker leveraged valid credentials and bearer session tokens directly.)*

---

## Trust Boundaries Crossed

* **Personal Cloud vs. Corporate Endpoint:** Unmanaged Chrome profile sync bridged an untrusted personal Google account with a corporate-managed laptop.
* **Vendor Support Tier vs. Customer Production Tenants:** Unsanitized HAR files carried live authentication tokens from a vendor ticketing portal into downstream customer admin consoles.
* **Authentication vs. Session Persistence:** Replaying stolen session tokens bypassed primary passwords and MFA enforcement.

---

## Key Mitigations

* **Browser Isolation:** Enforce Chrome Enterprise policies (`BrowserSignin` / `RestrictSigninToPattern`) to block personal Google profile sign-ins on corporate devices.
* **Session Binding & Network Zones:** Bind admin session tokens to IP/network context so token replay from a new IP triggers re-authentication, and restrict service accounts to allowlisted network zones.
* **HAR Sanitization & Secrets Management:** Strip `Cookie`, `Set-Cookie`, and `Authorization` headers from HAR files prior to upload/storage, and ban browser-saved service account credentials.
