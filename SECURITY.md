# Security policy

This repository contains public LINKDGER product information and documentation links. It is not the application source repository.

## Please do not disclose vulnerabilities publicly

If you believe you have found a security vulnerability affecting LINKDGER:
- Do not publish exploit details, credentials, tokens, private customer data or proof-of-concept attacks in a public GitHub issue.
- Do not access, modify, download or share data belonging to other users.
- Stop testing if it could affect real users, availability or data integrity.
- Use the official LINKDGER website or in-product support route to request a private security contact.

## Secrets and private information

Never commit:
- Passwords, API keys, access tokens or private keys
- Database credentials or server configuration
- Customer, supplier or employee personal data
- Private screenshots, invoices, ledgers or order records
- Internal-only implementation details

If a secret is accidentally committed, deleting it in a later commit is not sufficient. Revoke or rotate the exposed credential immediately and follow the relevant provider's incident guidance.
