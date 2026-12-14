# Windows Gateway Deployment Notes

## Current branch environment

- Windows 10 computer, powered on during the shift.
- Ethernet (LAN) connection to D-Link DSL-124.
- Router hardware revision and firmware still to be inspected.

## Initial diagnostic phase

Do not install a production service yet. First:
1. Record Windows version/build and gateway LAN IP.
2. Record router hardware revision and firmware from its status page.
3. Check whether the router exposes a read-only connected-client list and system logs.
4. Run controlled tests with synthetic device names and test phones.
5. Confirm Windows firewall rules and whether the phone can reach a local gateway endpoint, if needed.

## Production service requirements

- Run under a dedicated least-privilege Windows service account.
- Start automatically after reboot.
- Use a reserved LAN address or DHCP reservation.
- Expose only required local ports; never expose router administration to the public internet.
- Persist a local queue and recover safely after power loss.
- Monitor clock synchronization and gateway health.
- Provide signed, auditable updates and a documented rollback procedure.

## Windows 10 lifecycle

Standard Windows 10 support ended on 2025-10-14. Confirm the device has an eligible security-update path or plan a move to a supported Windows version before production use.
