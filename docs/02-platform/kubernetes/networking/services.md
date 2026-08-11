# Kubernetes Services

**Status:** `migrated-draft`  
**Source period:** 2022  
**Technical review:** required

## Service types listed in the legacy notes

| Type | Legacy description |
|---|---|
| `ClusterIP` | Reachable inside the cluster; default |
| `NodePort` | Exposes a port on worker nodes |
| `ExternalName` | DNS CNAME-style mapping |
| `LoadBalancer` | External load balancer integration in supported environments |

## Commands preserved from the notes

```bash
kubectl expose deployment test-deployment --type=ClusterIP --port 80
kubectl expose deployment test-deployment --type=NodePort --port 80
kubectl expose deployment test-deployment --type=LoadBalancer --port 80

kubectl get services
kubectl get svc
kubectl delete services my-webserver
```

## Selector mental model

```mermaid
flowchart LR
    S[Service] -->|selector / labels| P1[Pod]
    S -->|selector / labels| P2[Pod]
    S -->|selector / labels| P3[Pod]
```

The old page also includes a combined Deployment + autoscaling + LoadBalancer manifest copied from course material. It is **not** migrated into the active handbook because authorship/provenance is explicitly external in the snippet.

## Review backlog

- Add neutral, owned manifests.
- Verify API versions.
- Explain endpoints/EndpointSlices during review.
- Link to Service troubleshooting when that section exists.
