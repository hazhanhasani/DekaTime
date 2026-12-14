# ADR 0001: Proposed Technology Direction

- Status: Proposed
- Date: 2026-12-14
- Scope: Single-branch pilot

## Context

The system needs a cross-platform staff app, a browser-based admin panel, a Windows gateway service, and a local data store.

## Proposed direction

- Flutter for Android and iOS staff app.
- React + TypeScript for the admin panel.
- ASP.NET Core on .NET 10 LTS for the API.
- .NET Worker Service for the Windows gateway.
- SQLite for initial local persistence.

## Rationale

This stack offers shared C# skills across the API and Windows service, a cross-platform mobile UI, and a conventional web admin interface.

## Consequences and validation

This is not yet an irreversible decision. Before production scaffolding:
- verify developer tooling and deployment constraints;
- test Windows service installation and update behavior;
- validate Flutter support for required mobile permissions and background behavior;
- define local-to-server synchronization and backup/restore;
- confirm licensing and long-term maintenance needs.

Revisit this ADR if any constraint fails.
