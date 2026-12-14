# Employee Privacy and Data Handling

DekaTime may process employee identity, device enrollment, work-time events, and administrative corrections. Treat these as sensitive workplace records.

## Data minimization

Collect only the data needed to authenticate staff, establish attendance evidence, calculate work time, and investigate corrections. Do not collect continuous GPS location, contact lists, photos, or unrelated device data.

## Transparency and authorization

Before a pilot:
- explain what is collected and why;
- identify who can view individual and aggregate records;
- define how employees can review and dispute records;
- obtain any notices, approvals, or consent required by applicable workplace law and company policy.

## Access control

- Staff can access only their own records.
- Branch administrators receive only the permissions required for their role.
- Administrative corrections require a reason and create an audit entry.
- Support access must be time-limited and logged.

## Retention and deletion

The retention period is not yet decided. Define it with the business owner and applicable law before production. Avoid indefinite retention by default. Backups must follow the same retention and access policy.

## Security controls

- TLS for remote synchronization.
- Authenticated gateway identity and revocable staff-device enrollment.
- Secure local storage and protected backups.
- No credentials or personal records in logs, screenshots, test fixtures, or Git.
