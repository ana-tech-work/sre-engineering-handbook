# Kubernetes

**Status:** `migrated-draft`

The old Kubernetes page already had a useful internal split: cluster architecture, etcd, API server, controller manager, Pods, Deployments, Services, Ingress and Helm. v0.1 keeps that conceptual split but removes course-day pages and external bookmark clutter.

## Map

```mermaid
flowchart TD
    K[Kubernetes]
    K --> A[Architecture]
    A --> O[Cluster overview]
    A --> E[etcd]
    A -. backlog .-> API[API Server]
    A -. backlog .-> CM[Controller Manager]
    K --> W[Workloads]
    W --> P[Pods]
    W --> D[Deployments]
    K --> N[Networking]
    N --> S[Services]
    N --> I[Ingress]
    K --> PKG[Packaging]
    PKG --> H[Helm]
```

## Pages

### Architecture
- [Cluster architecture](architecture/overview.md)
- [etcd](architecture/etcd.md)

### Workloads
- [Pods](workloads/pods.md)
- [Deployments](workloads/deployments.md)

### Networking
- [Services](networking/services.md)
- [Ingress](networking/ingress.md)

### Packaging
- [Helm](packaging/helm.md)

## Migration backlog

The legacy page also contains Kube API Server and Kube Controller Manager pages plus "Day 1 / Day 2" course notes. Architecture pages belong in the active handbook; course-day notes should be archived or discarded after review.
