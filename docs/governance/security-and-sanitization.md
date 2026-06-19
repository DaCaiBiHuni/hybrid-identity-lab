# Security and Sanitization Standard

## Purpose

Prevent sensitive lab and cloud information from entering version control.

## Scope

Markdown, code, configuration exports, logs, command output, screenshots, diagrams, and Git history.

## Never commit

- Passwords, API keys, client secrets, certificates with private keys, recovery codes, or tokens
- Real tenant IDs, subscription IDs, public IPs, personal email addresses, or device identifiers unless deliberately public and risk-reviewed
- Raw configuration exports or logs before inspection and sanitization
- Screenshots showing credentials, session tokens, personal details, or billing information

## Approved placeholders

Use values such as `<TENANT_ID>`, `<SUBSCRIPTION_ID>`, `<DOMAIN_FQDN>`, `10.0.0.0/24`, and `admin@example.invalid`.

## Validation

Before each commit, inspect the staged diff and search for common secret patterns. If a secret is committed, revoke or rotate it first; removing it from the latest file is not sufficient.
