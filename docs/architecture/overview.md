# Architecture Overview

## Scope

The first release serves one physical branch. It uses one Windows gateway computer connected to the branch router by Ethernet. Staff devices include Android and iPhone.

## Components

1. **Staff app** — employee authentication, device enrollment, status, personal history, and fallback workflows.
2. **Router adapter** — reads only the signals the installed router demonstrably exposes.
3. **Windows gateway** — observes signals, records local timestamps, queues events, and synchronizes with the API.
4. **Attendance API** — authenticates devices/gateway, deduplicates events, stores normalized records, and serves authorized queries.
5. **Admin panel** — staff management, exceptions, reports, corrections, and audit trail.

## Data flow

```text
Staff device
   |  enrollment / local challenge (method to validate)
   v
Branch Wi-Fi ---- Router adapter
                       |
                       v
                Windows gateway
                 |           |
          local event DB     | secure sync when online
                 |           v
                 +------> Attendance API
                              |
                              v
                         Admin panel
```

## Reliability principles

- Local gateway time must be monitored; store both observed time and received/synchronized time.
- Use event IDs and idempotency keys to make retries safe.
- Keep raw observations separate from derived attendance sessions.
- Debounce brief disconnects and preserve uncertain states for review.
- Gateway failure must not be interpreted as every employee leaving.
- A router snapshot is not a reliable event stream unless tests establish otherwise.

## Open questions

- Exact DSL-124 hardware revision and firmware.
- Whether the router exposes client association/disassociation events or only current client snapshots.
- How the staff app is securely correlated with a router-observed device on both mobile platforms.
- Whether local service discovery and firewall configuration are feasible in the branch network.
- Retention period, administrator roles, and employee correction workflow.
