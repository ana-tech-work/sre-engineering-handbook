# SRE Engineering Handbook

A visual, structured and operations-oriented personal knowledge base for Site Reliability Engineering.

This handbook is being rebuilt from an older personal Notion knowledge base created during infrastructure, Unix/Linux, Kubernetes, networking, observability and DevOps studies. The goal is **not** to preserve the old notes verbatim. The goal is to curate them into a handbook that is easier to navigate, review, visualize and use during real engineering work.

> **v0.1 status:** migration draft. Material migrated from 2022–2023 notes is intentionally marked as **unverified legacy content** until it is technically reviewed.

## Design principles

1. **Structure first.**
2. **Prefer diagrams, decision trees, tables and commands over walls of text.**
3. **Separate concepts, how-to guides, troubleshooting, runbooks and cheat sheets.**
4. **Keep operational knowledge close to the commands and evidence used to apply it.**
5. **Do not treat old learning notes as authoritative documentation until reviewed.**
6. **Curate instead of blindly migrating.**

## Knowledge map

```mermaid
flowchart TD
    H[SRE Engineering Handbook]
    H --> F[Foundations]
    H --> P[Platform]
    H --> O[Observability]
    H --> A[Automation & Delivery]
    H --> OP[Operations]
    H --> R[Reliability]
    F --> L[Linux / Unix]
    F --> N[Networking]
    P --> K[Kubernetes]
    O --> PR[Prometheus]
    OP --> T[Troubleshooting]
    OP --> C[Useful commands]
    R --> RB[Runbooks]
    R --> FM[Failure modes]
```

## Current content

### Foundations

- [Linux / Unix](docs/01-foundations/linux/README.md)
  - [Basic commands](docs/01-foundations/linux/commands/basic-commands.md)
  - [Processes](docs/01-foundations/linux/processes/processes.md)
- [Networking](docs/01-foundations/networking/README.md)
  - [Network fundamentals](docs/01-foundations/networking/fundamentals/network-fundamentals.md)
  - [OSI and TCP/IP](docs/01-foundations/networking/fundamentals/osi-and-tcp-ip.md)

### Platform

- [Kubernetes](docs/02-platform/kubernetes/README.md)
  - [Cluster architecture](docs/02-platform/kubernetes/architecture/overview.md)
  - [etcd](docs/02-platform/kubernetes/architecture/etcd.md)
  - [Pods](docs/02-platform/kubernetes/workloads/pods.md)
  - [Deployments](docs/02-platform/kubernetes/workloads/deployments.md)
  - [Services](docs/02-platform/kubernetes/networking/services.md)
  - [Ingress](docs/02-platform/kubernetes/networking/ingress.md)
  - [Helm](docs/02-platform/kubernetes/packaging/helm.md)

### Observability

- [Prometheus](docs/03-observability/prometheus/README.md)

### Quick reference

- [Linux cheat sheet](cheatsheets/linux.md)
- [kubectl cheat sheet](cheatsheets/kubectl.md)

## Content types

| Type | Purpose | Template |
|---|---|---|
| Concept | Build a mental model | [`templates/concept.md`](templates/concept.md) |
| How-to | Execute a repeatable task | [`templates/how-to.md`](templates/how-to.md) |
| Troubleshooting | Investigate symptoms systematically | [`templates/troubleshooting.md`](templates/troubleshooting.md) |
| Runbook | Respond to an operational signal | [`templates/runbook.md`](templates/runbook.md) |
| Cheat sheet | Fast command reference | [`templates/cheatsheet.md`](templates/cheatsheet.md) |

## Migration

See [MIGRATION.md](MIGRATION.md) for migration rules, current coverage and backlog.

The original top-level knowledge base included Unix/Linux, Bash, SSH, Python, Docker, Kubernetes, VMware, networking, ELK, cloud platforms, SQL, Apache/NGINX, OpenShift, Prometheus/Loki, Git, Ansible, Jenkins, Checkmk, ITIL and other operational notes. Only a curated subset is in v0.1.

## License

No open-source license has been selected yet. Add a license before inviting external contributions or reuse.
