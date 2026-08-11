# OSI and TCP/IP

**Status:** `migrated-draft`  
**Source period:** 2023  
**Technical review:** pending

The old Network page contains a long-form explanation and several images for the OSI and TCP/IP models.

For v0.1, only the structure is retained. The original diagrams were not copied.

## Legacy OSI outline

The notes explicitly discuss physical layer, data-link layer, MAC addressing, Ethernet and Wi-Fi, encapsulation and layered communication concepts.

## Planned visual rewrite

```mermaid
flowchart TB
    L7[Application]
    L6[Presentation]
    L5[Session]
    L4[Transport]
    L3[Network]
    L2[Data Link]
    L1[Physical]
    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

## Review backlog

- Rebuild the OSI ↔ TCP/IP comparison from scratch.
- Replace legacy images with owned diagrams-as-code.
- Add a packet/request flow example.
- Add links from network troubleshooting pages once they exist.
