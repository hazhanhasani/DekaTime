# DekaTime

**Single-branch employee attendance system** for the DekaPost branch.

DekaTime is being designed around a branch-local attendance gateway, staff mobile apps, and an administration panel.

> **Status:** Repository scaffold and architecture planning. No production attendance data is stored here. Router behavior and mobile background-detection feasibility are not yet validated on real devices.

## Initial environment

| Component | Current environment |
|---|---|
| Scope | One branch |
| Router | D-Link DSL-124 (exact hardware and firmware to be inspected) |
| Gateway host | Windows 10 computer connected by Ethernet (LAN) |
| Staff devices | Android and iPhone |
| Product language | Persian (RTL) as the primary UI language |

## Goals

- Record attendance events for staff at one branch.
- Provide a staff app and an administration panel.
- Keep working during temporary internet outages by storing events locally and synchronizing later.
- Provide attendance reports, exception handling, authorized corrections, and an audit trail.
- Isolate router-specific behavior behind an adapter so the router can be replaced later.

## Proposed technology direction

These are candidate technologies, not a final implementation commitment. Validate them before generating production projects:

- Mobile: Flutter
- Admin web: React + TypeScript
- API: ASP.NET Core on .NET 10 LTS
- Windows gateway: .NET Worker Service
- Local persistence: SQLite, with a documented synchronization strategy

## Non-negotiable engineering constraints

1. **Wi-Fi association is not proof of physical presence.** A signal can be received outside the premises; devices can disconnect briefly, randomize their private MAC address, or be shared.
2. **Do not assume the DSL-124 exposes reliable association/disassociation events.** Inspect its hardware revision, firmware, client list, and logs at the branch before choosing an integration.
3. **Android and iOS background execution differ.** Do not promise fully automatic background detection on both platforms until a real-device prototype proves it.
4. **A short network interruption must not become a clock-out.** Use debouncing, gateway health checks, outage states, and reviewable event timestamps.
5. **Do not use MAC address as the only employee identity.** Device enrollment and identity-to-network-device correlation must be explicitly designed and tested.
6. **Protect employee privacy.** Minimize collection, restrict access, document retention, and keep personal data out of source control.

## Repository layout

```text
apps/
  mobile/                 Staff app (Android and iOS)
  admin/                  Branch administration web panel
services/
  api/                    Attendance API
  windows-agent/          Windows gateway and router adapters
database/
  migrations/             Schema changes
docs/
  architecture/           System design and event lifecycle
  decisions/              Architecture decision records
  security/               Privacy and security requirements
  deployment/              Setup and deployment notes
tests/                    Test strategy and synthetic fixtures
scripts/                  Developer and maintenance scripts
.github/                  Repository templates and CI
```

## Development sequence

1. Inspect the branch router hardware/firmware and test what client and system events it actually exposes.
2. Build a read-only Windows LAN diagnostic prototype using synthetic test devices/events.
3. Validate Android/iOS enrollment, network reachability, and background-execution constraints on real devices.
4. Implement the event processor, local persistence, deduplication, debouncing, clock integrity, and audit trail.
5. Build the API and administration panel.
6. Build the staff app and complete device enrollment.
7. Pilot with staff awareness and compare results against a trusted manual process before relying on it for payroll or disciplinary decisions.

## Security and privacy

- Never commit router passwords, API keys, signing keys, employee identifiers, attendance exports, or production database files.
- Use synthetic data in tests and screenshots.
- Review [SECURITY.md](SECURITY.md) before reporting a vulnerability.
- Read [docs/security/privacy.md](docs/security/privacy.md) before collecting staff data.

## Documentation

- [Architecture overview](docs/architecture/overview.md)
- [Attendance event lifecycle](docs/architecture/attendance-event-lifecycle.md)
- [Technology decision record](docs/decisions/0001-technology-direction.md)
- [Presence-signal decision record](docs/decisions/0002-presence-detection.md)
- [Windows gateway setup notes](docs/deployment/windows-gateway.md)

## Language and conventions

The product UI is expected to support Persian (RTL) as its primary language. Source code, identifiers, API field names, and commit messages use English.
