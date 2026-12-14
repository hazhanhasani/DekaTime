# Attendance Event Lifecycle

## Separate observations from attendance decisions

A network observation is evidence, not an attendance record. Store the original observation before deriving a check-in or check-out.

Suggested observation fields:
- unique observation ID;
- source adapter and gateway ID;
- enrolled device reference (nullable until confidently matched);
- observation type;
- observed-at timestamp and gateway-received timestamp;
- source quality / confidence;
- diagnostic metadata with secrets and personal data removed.

## Suggested state model

- `unknown`: no reliable current signal;
- `arrival_candidate`: a possible arrival is being evaluated;
- `present_confirmed`: required evidence has remained valid for the configured window;
- `departure_candidate`: a possible departure is being evaluated;
- `network_degraded`: router, LAN, gateway, or internet health is uncertain;
- `review_required`: evidence is contradictory or insufficient.

The exact transition rules and time windows must be configured and validated during the pilot. Do not hard-code a departure time based only on a short disconnect.

## Event processing requirements

- Idempotent processing: replaying an observation must not create duplicate attendance.
- Ordering: tolerate delayed and out-of-order observations.
- Debounce: transient disconnections must not create false departures.
- Health awareness: router/gateway outages must be represented separately from employee departure.
- Auditability: preserve raw observations and the reason for every derived decision.
- Manual correction: append a correction record; never overwrite the original observation.

## Time handling

Store timestamps in UTC and retain the configured branch time zone for display and workday calculations. Record both event-observed time and server-received time. Monitor gateway clock synchronization.

## Pilot acceptance

Before using records operationally, compare automatic results with a trusted manual process over a representative period. Measure false arrivals, false departures, missed events, delayed events, and manual-review rate.
