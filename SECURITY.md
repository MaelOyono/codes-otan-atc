# Security Policy — OTAN ATC

## Supported Versions

Only the latest production release deployed on GitHub Pages (`main` branch) receives active security updates and vulnerability patches.

| Version | Supported          |
| ------- | ------------------ |
| 3.0.x   | :white_check_mark: |
| 2.x.x   | :x:                |
| < 2.0   | :x:                |

---

## Security Architecture & Data Protection

OTAN ATC implements defense-in-depth protections for user accounts, learning logs, and in-app purchases:

1. **Transport & Encryption:** All communications between the client web/PWA application, GitHub Pages, Supabase, and Stripe are strictly enforced over **HTTPS / TLS 1.3**.
2. **Irreversible Password Hashing:** User passwords are never stored or logged in plaintext. Authentication credentials are hashed server-side using industry-standard cryptographic algorithms (**bcrypt / Argon2**) via Supabase Auth.
3. **Optional Two-Factor Authentication (2FA):** Users can enable Time-based One-Time Password (**TOTP MFA**) compatible with Google Authenticator, Apple Passwords, and Authy.
4. **Row Level Security (RLS):** Every database table (`user_progress`, `user_entitlements`) enforces strict PostgreSQL **Row Level Security** policies (`auth.uid() = user_id`), ensuring users can only access their own records.
5. **Tamper-Proof In-App Purchases:** Paid subscriptions and lifetime entitlements (`user_entitlements`) are read-only from the client browser and can only be provisioned server-side via verified Stripe payment webhooks.

---

## Reporting a Vulnerability

If you discover a security vulnerability, authentication flaw, or data exposure issue in **OTAN ATC**, please report it responsibly **before any public disclosure**:

- **Contact Email:** `otan.atc@gmail.com`
- **Subject Line:** `[SECURITY] OTAN ATC Vulnerability Report`
- **Include:** Steps to reproduce, affected URL or component, and potential impact.

### Response Timeline
- **Acknowledgment:** Within **48 hours** of receiving your report.
- **Triage & Assessment:** Within **5 business days**.
- **Patch & Deployment:** Critical vulnerabilities are patched and deployed to `main` as soon as verified, and you will be notified once resolved.
