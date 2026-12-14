# Contributing

## Before changing code

1. Read the root README and relevant architecture decision records.
2. Keep the first release scoped to one branch.
3. Do not introduce real employee data, secrets, or live router credentials.
4. For changes to attendance decisions, add tests for false arrivals, false departures, network outages, duplicate events, and clock drift.

## Code conventions

- Use English for source code, identifiers, API contracts, and commit messages.
- Keep user-facing strings localizable; Persian (RTL) is the primary product locale.
- Prefer small, reviewable changes.
- Document new configuration values in an example file without real secrets.
- Do not silently change persisted data formats; add a migration and recovery note.

## Commit messages

Use concise conventional-style messages, for example:
- `feat: add device enrollment flow`
- `fix: ignore short gateway disconnects`
- `docs: describe router event adapter`
- `test: cover duplicate attendance events`

## Pull requests

Include purpose, scope, test evidence, screenshots for UI changes, migration notes, and privacy/security impact. Never include actual employee or router credentials in screenshots or logs.
