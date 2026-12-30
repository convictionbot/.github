# Security Policy

This policy covers the Discord and Telegram bots, APIs, authentication systems, and community infrastructure at Conviction.bot.

## Reporting a Vulnerability

**Please do not open public GitHub issues for security vulnerabilities.**

Use GitHub's **Private Vulnerability Reporting** on the affected repository:

- [Report a vulnerability privately in `convictionbot/scanny`](https://github.com/convictionbot/scanny/security/advisories/new)

Include as much of the following as you safely can:

- Affected repository, component, endpoint, or commit SHA
- Clear reproduction steps or proof of concept
- Potential security impact (e.g., auth bypass, secret exposure, privilege escalation, XSS/CSRF, webhook spoofing)
- Any suggested remediation

Please never include real private keys, seed phrases, production tokens, or personal user data in reports.

## Response Targets

- **Acknowledgment:** within 72 hours
- **Triage & severity assessment:** within 5 business days
- **Coordinated disclosure:** we ask for reasonable time to ship and verify a fix before public disclosure

## Scope

In scope for `convictionbot` repositories:

- Authentication and authorization (Ed25519 vault wallet proof, admin session handling, CORS/origin checks)
- Webhook signature verification (HMAC replay/timing flaws) and scoped export token boundaries
- Discord and Telegram bot command handling and privilege boundaries
- Dashboard and shareable card rendering (XSS, SSRF, injection)
- CI/CD workflows, GitHub Actions supply chain, and dependency vulnerabilities

Out of scope:

- On-chain token price movements, third-party token rugs, or third-party API/RPC outages
- Social engineering, phishing, or denial-of-service against third-party platforms
- Reports without a reproducible security impact

## Architecture Boundaries

Public `convictionbot` repositories are read-only analytics and bot codebases. They do not hold live trading signers, vault private keys, or production credentials.
