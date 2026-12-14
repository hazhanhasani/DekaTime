# Test Strategy

All fixtures must be synthetic. Never use real employee names, device identifiers, router logs, or attendance exports.

Priority scenarios:
1. stable device arrival and departure;
2. short Wi-Fi disconnect and reconnect;
3. internet outage while LAN remains available;
4. router reboot / gateway restart;
5. DHCP address change and private MAC behavior;
6. duplicate, delayed, and out-of-order observations;
7. incorrect device-to-employee mapping;
8. clock drift and time-zone / daylight-saving handling;
9. revoked or unrecognized device;
10. manual correction with complete audit history.

Attendance calculations must be deterministic and testable without a physical router.
