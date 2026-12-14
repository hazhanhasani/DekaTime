# ADR 0002: Presence Detection Strategy

- Status: Proposed / hardware validation required
- Date: 2026-12-14

## Context

The branch has a D-Link DSL-124 router. Staff use both Android and iPhone. A Windows computer remains on during the shift and connects to the router over Ethernet.

## Decision direction

Prefer a branch-local Windows gateway that consumes router signals through a replaceable adapter. Do not make continuous mobile Wi-Fi scanning the primary detection mechanism.

## Important limitations

- The installed DSL-124 firmware may expose only a current client list, not reliable association/disassociation events.
- Android and iOS restrict background execution and Wi-Fi metadata access differently.
- Private Wi-Fi addresses can change and must not be treated as a stable employee identity.
- Wi-Fi signal coverage may extend beyond the premises.
- A disconnected device may indicate a phone sleep state, roaming, interference, router restart, or a real departure.

## Validation required

1. Inspect hardware revision and firmware at the actual branch.
2. Observe available client tables and system logs during controlled connect/disconnect tests.
3. Test with real Android and iOS devices using private Wi-Fi addressing enabled.
4. Verify how a staff-app enrollment can be securely correlated with a router-observed client.
5. Measure false-positive and false-negative rates before enabling automatic attendance decisions.

## Fallback

If the router cannot provide sufficiently reliable evidence, use a deliberate in-app check-in/out or another approved branch-local signal. Do not silently infer attendance from incomplete data.
