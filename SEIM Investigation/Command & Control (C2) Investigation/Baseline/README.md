# Baseline Network Investigation

This folder contains the reference investigation used to compare ordinary observed network activity with the simulated C2 case.

## Contents

- [Report](Report/Investigation%20Baseline.md) — scope, methodology, observed connection details, analysis, and verdict.
- [Screenshots](Screenshots/README.md) — Splunk and Wireshark evidence captured during the investigation.

## Summary

The report reviews Windows Security Event ID 5156 and Wireshark Ethernet captures for outbound TCP connections from `192.168.1.12` to `20.42.179.192:443`, involving `taskshow.exe`. The available evidence did not establish that the activity was malicious or conclusively prove it was benign. The process path, signature, hash, and destination context were not verified.

Use this case as a comparison point, not as a guarantee that similar traffic is always safe.
