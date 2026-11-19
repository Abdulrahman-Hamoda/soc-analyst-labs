# Suspicious C2 Investigation

This folder contains the investigation of the lab's simulated command-and-control (C2) activity.

## Contents

- [Report](Report/Investigation%20C2.md) — scope, investigation method, evidence, analysis, verdict, and recommended follow-up.
- [Screenshots](Screenshots/README.md) — Splunk and Wireshark evidence captured during the investigation.

## Summary

The report documents an allowed outbound connection from `192.168.1.12:57569` to `192.168.1.4:8080`, involving `rundll32.exe`. Wireshark showed bidirectional TCP communication with payload data. In the context of this lab, the evidence supports identifying the connection as part of the simulated C2 activity.

This conclusion is specific to the known lab scenario. It does not by itself establish that the same behavior would be unauthorized in a production environment.
