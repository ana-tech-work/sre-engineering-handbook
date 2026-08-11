# etcd

**Status:** `migrated-draft`  
**Source period:** 2022  
**Technical review:** required

The legacy note describes etcd as a distributed key-value store used to keep Kubernetes cluster information.

## Mental model retained from the notes

```mermaid
flowchart LR
    K[Kubernetes control-plane state] --> E[(etcd)]
    E --> KV[Key / value data]
```

The old note lists examples of stored information such as nodes, pods, configuration, secrets, accounts, roles and bindings. It also records port `2379`.

## Legacy CLI examples

```bash
etcdctl backup
etcdctl cluster-health
etcdctl set

etcdctl snapshot save
etcdctl endpoint health
etcdctl get
etcdctl put
```

The notes also mention selecting an API mode using an `ETCDCTL_API` environment variable.

## Review warning

These commands come from 2022 learning notes. They are preserved here only as migration evidence and must be checked against the current etcd version before practical use.
