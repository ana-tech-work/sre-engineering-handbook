# Ingress

**Status:** `migrated-draft`  
**Source period:** 2022  
**Technical review:** pending

The legacy Ingress page contains an external comparison spreadsheet for ingress controllers and one architecture image. Neither is copied into this repository in v0.1.

## Placeholder for the reviewed version

```mermaid
flowchart LR
    C[Client] --> IC[Ingress Controller]
    IC --> S1[Service A]
    IC --> S2[Service B]
```

## Rewrite backlog

- Explain the difference between an Ingress resource and an ingress controller.
- Add a minimal owned example.
- Add request-routing diagram.
- Add troubleshooting flow for routing/TLS/backend failures.
- Record versions/controller assumptions explicitly.
