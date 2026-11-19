# Command and Control (C2) Investigation

This lab documents a comparison between expected network activity and a known simulated command-and-control (C2) connection. It contains two investigation tracks:

- [Baseline](Baseline/README.md) — reference network activity and its evidence.
- [Suspicious](Suspicious/README.md) — the simulated C2 activity and its evidence.

## Folder Structure

```text
Command & Control (C2) Investigation/
├── Baseline/
│   ├── Report/
│   └── Screenshots/
└── Suspicious/
    ├── Report/
    └── Screenshots/
```

## Investigation Workflow

1. Review the report and supporting screenshots for each track.
2. Compare the source host, destination, port, process, direction, and packet evidence.
3. Base conclusions on the available evidence; a port number or process name alone does not prove benign or malicious intent.

The suspicious activity is identified as simulated C2 within this lab context. Findings should not be treated as proof that similar activity is unauthorized in another environment.
