# Network Connection Baseline Investigation

## Investigation Scope
- The investigation examined Windows Security logs to identify network connection events.
- The investigation covered events recorded on November 9, 2026.
- The investigation focused on identifying potentially suspicious external connections.

## Scenario
- The logs recorded several network connection events.
- The objective was to determine whether the observed network activity was expected or suspicious.

## Investigation Methodology
- The investigation was conducted using Splunk searches for Windows Security Event ID 5156 and Wireshark Ethernet captures to examine network connections.
- The investigation included reviewing Source IP, Source Port, Destination IP, Destination Port, Direction, and Application Name.

## Evidence
The logs recorded the following network activity:

- Source IP: `192.168.1.12`
- Source Ports: `53773`, `53717`
- Destination IP: `20.42.179.192`
- Destination Port: `443`
- Direction: `Outbound`
- Application Name: `taskshow.exe`
- Protocol: `TCP`

- Two outbound TCP connections were observed using different ephemeral source ports: 53773 and 53717.

## Analysis
- The logs recorded outbound TCP connections from the source host using ephemeral source ports to destination port 443.
- Destination port 443 is commonly associated with HTTPS traffic; however, the port number alone does not confirm the application-layer protocol.
- However, the process name and destination port alone are insufficient to establish that the activity is benign.
-  The legitimacy of taskshow.exe was not established because its file path, digital signature, and hash were not verified.

## Verdict
- The available evidence does not establish that the observed connections were malicious.
- No conclusive evidence of C2 activity was identified within the reviewed logs.
- Further investigation may be required to establish the process legitimacy and destination context.