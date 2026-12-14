# Windows Gateway Agent

Proposed runtime: .NET Worker Service installed on the branch Windows computer.

Current target environment:
- Windows 10 computer;
- Ethernet (LAN) connection to the D-Link DSL-124;
- computer remains powered on during the branch shift.

Responsibilities:
- report gateway health and clock synchronization;
- read router signals through a replaceable adapter;
- maintain a local event queue during internet outages;
- process connection changes with debounce and duplicate suppression;
- synchronize signed events with the API when available.

Important:
- The DSL-124's exact firmware and event capabilities are unknown until inspected at the branch.
- Start with a read-only diagnostic tool. Do not automate router configuration or store router credentials in source code.
- A router client-list snapshot is not equivalent to a reliable connect/disconnect event stream.
- The gateway must distinguish router failure, Wi-Fi outage, internet outage, and an individual device departure.

No Windows service code has been generated yet.
