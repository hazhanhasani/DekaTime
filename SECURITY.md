# Security Policy

## Scope

DekaTime is an attendance system and may eventually process employee identity and work-time records. Treat security, privacy, and integrity as release-blocking requirements.

## Reporting a vulnerability

Do not publish exploit details, credentials, personal data, or sensitive logs in a public issue.

Until a private security contact is configured for this repository, contact the repository owner through GitHub's private contact options. Include:
- affected component and version/commit;
- impact and prerequisites;
- safe reproduction steps using synthetic data;
- suggested mitigation, if known.

## Secrets and sensitive data

Never commit:
- router or Wi-Fi credentials;
- API tokens, signing keys, certificates, or passwords;
- employee names, phone numbers, device identifiers, or attendance records;
- production database files, exports, or unredacted logs.

If a secret is committed, revoke or rotate it immediately. Deleting it in a later commit does not make it safe.

## Security expectations

- Use least-privilege service accounts and network access.
- Authenticate and authorize every administrative operation.
- Protect local gateway-to-API communication.
- Encrypt sensitive data in transit and protect local backups.
- Record administrative corrections in an append-only audit history.
- Do not rely on MAC addresses as authentication.
- Do not expose router administration interfaces to the public internet.
