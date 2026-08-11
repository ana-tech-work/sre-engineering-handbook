# Network fundamentals

**Status:** `migrated-draft`  
**Source period:** 2023  
**Technical review:** pending

The legacy notes define several basic terms.

| Term | Meaning captured in the notes |
|---|---|
| Service | What a layer provides |
| Protocol | Rules/conventions used for peer communication at a layer |
| Interface | Operations a lower layer provides to an upper layer |
| Network architecture | A set of network layers and protocols |
| Protocol stack | Hierarchically organized protocols sufficient for communication |
| Encapsulation | Placing an upper-layer message inside a lower-layer message |

## Message model in the legacy notes

```mermaid
flowchart LR
    H[Header] --> D[Data]
    D --> T[Trailer - optional]
```

## Migration backlog

The original Network area also contains separate pages for network classification, network topologies and network standards. Those pages are inventoried but not yet migrated into v0.1.
