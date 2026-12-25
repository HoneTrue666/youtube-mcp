# Security Policy

## Reporting a vulnerability

If you discover a security issue in the Google MCP service, please email **support@honetrue.top** with:

- a description of the issue and potential impact
- steps to reproduce (proof of concept if possible)
- your contact details

Please do not open a public issue for security reports. We aim to acknowledge within 2 business days.

## Scope

This repository contains public documentation only. The hosted service at https://honetrue.top handles Google OAuth tokens and authorization codes. Relevant controls include:

- Google OAuth 2.0 only; Google passwords are never collected
- OAuth tokens encrypted at rest with AES-256-GCM
- Authorization codes stored as SHA-256 hashes only (plaintext shown once)
- Automatic revocation of old codes when a member binds a different Google account
- Per-code rate limits and audit logging
- Security headers (CSP, HSTS, X-Frame-Options DENY, nosniff, Referrer-Policy)
