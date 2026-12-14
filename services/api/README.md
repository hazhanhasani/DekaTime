# Attendance API

Proposed backend: ASP.NET Core on .NET 10 LTS.

Responsibilities:
- employee and administrator authentication;
- device enrollment and revocation;
- attendance event ingestion and deduplication;
- branch-local gateway synchronization;
- attendance queries and reporting;
- correction requests and immutable audit records.

Design requirements:
- validate event signatures / gateway identity;
- use idempotency keys for event ingestion;
- distinguish event time from server-received time;
- expose health and synchronization endpoints;
- enforce authorization on every employee and admin resource.

The API contract and authentication model are not finalized. Do not add production endpoints until the event model and threat model are reviewed.
