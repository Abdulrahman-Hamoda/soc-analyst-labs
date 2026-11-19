# Command and Control (C2) Investigation Report

## Investigation Scope
- The investigation examined Windows Security logs and Wireshark Ethernet captures to identify network connection events.
- The investigation covered events recorded on November 10, 2026.
- The investigation focused on Event ID 5156 and source and destination addresses.

## Scenario
- Several unexpected outbound network connection events were identified during the investigation.
- The objective was to determine whether the observed connection was authorized or associated with simulated C2 activity.
- The activity was identified during a review of network connection events and Wireshark packet captures.

## Investigation Methodology
- The investigation was conducted using Splunk searches for Windows Security Event ID 5156 and Wireshark display filters, including `ip.addr == 192.168.1.4` and `tcp.stream eq 3`.
- The investigation included reviewing Source Address, Source Port, Destination Address, Destination Port, Application Name, and TCP flags.

## Evidence
- The logs recorded an allowed outbound network connection from `192.168.1.12` to `192.168.1.4` involving `rundll32.exe`.
- Wireshark recorded TCP segments containing `[PSH, ACK]` and `[ACK]` flags in both directions.

The relevant fields and packets showed:

- Source Address: `192.168.1.12`
- Source Port: `57569`
- Destination Address: `192.168.1.4`
- Destination Port: `8080`
- Application Name: `rundll32.exe`
- Direction: `Outbound`
- TCP Flags: `[PSH, ACK]`, `[ACK]`
- TCP Payload Length: `128 bytes`

- A network connection event occurred at 11:55:17.515 AM involving `rundll32.exe`.

## Analysis
- The logs recorded an allowed outbound TCP connection from the Windows host to the Kali host involving `rundll32.exe`.
- Wireshark confirmed bidirectional TCP communication containing payload data.
- The observed connection is consistent with the simulated C2 activity performed in the lab, based on the known source, destination, port, and application context.

## Verdict
- The available evidence supports identifying the connection as part of the simulated C2 activity in the lab.
- The investigation does not establish whether the same activity would be authorized in a production environment.

## Recommended Actions
- Investigate blocked network connections (Event ID 5157) for unsuccessful connection attempts.
- Correlate network activity with process creation events (Event ID 4688).
- Review application listening events (Event IDs 5154 and 5155) to identify unexpected listening services.
- Identify unexpected destinations, ports, and applications.