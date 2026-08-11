# Kubernetes cluster architecture

**Status:** `migrated-draft`  
**Source period:** 2022  
**Technical review:** required

> This page is intentionally a faithful structural migration of an old learning note, not a current Kubernetes architecture reference.

## Components captured in the old note

```mermaid
flowchart TD
    API[Kube API Server]
    SCH[Scheduler]
    CTRL[Controllers]
    ETCD[etcd]
    KUBELET[Kubelet on node]
    PROXY[Kube Proxy]
    API <--> ETCD
    API --> SCH
    API --> CTRL
    API --> KUBELET
    KUBELET --> PROXY
```

The legacy note associates the following responsibilities:

| Component | Responsibility described in the old note |
|---|---|
| etcd | Stores cluster information in a key-value store |
| Scheduler | Selects a node for a workload |
| Node Controller | Handles node-related control |
| Replication-related controller | Keeps the desired number of workload instances |
| Kube API Server | Primary management/orchestration interface |
| Kubelet | Agent running on each node |
| Kube Proxy | Cluster/service communication |

## Why this needs review

The source note uses terminology from an older learning context and should not be treated as current documentation until rewritten against current upstream Kubernetes concepts.
