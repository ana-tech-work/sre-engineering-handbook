# Networking

**Status:** `migrated-draft`

The legacy Network page contains fundamentals, network classification/topologies/standards, OSI/TCP-IP material and several diagrams.

## Current structure

```mermaid
flowchart TD
    N[Networking]
    N --> F[Fundamentals]
    F --> B[Basic concepts]
    F --> O[OSI / TCP-IP]
    N -. backlog .-> T[Topologies]
    N -. backlog .-> S[Standards]
    N -. backlog .-> TR[Troubleshooting]
```

- [Network fundamentals](fundamentals/network-fundamentals.md)
- [OSI and TCP/IP](fundamentals/osi-and-tcp-ip.md)

Original Notion images are not included in v0.1. They should be redrawn as diagrams-as-code when the corresponding page is reviewed.
