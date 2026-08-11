# Deployments

**Status:** `migrated-draft`  
**Source period:** 2022  
**Technical review:** required

## Inspection

```bash
kubectl get deployments
kubectl get rs
kubectl describe deployments test-deployment
```

## Create / scale

```bash
kubectl create deployment test-deployment --image httpd:latest
kubectl scale deployment test-deployment --replicas 4
kubectl autoscale deployment test --min=10 --max=15 --cpu-percent=80
```

## Rollout commands preserved in the notes

```bash
kubectl rollout status deployment/test-deployment
kubectl rollout history deployment/test-deployment
kubectl rollout undo deployment/test-deployment
kubectl rollout undo deployment/test-deployment --to-revision=2
kubectl rollout restart deployment/test-deployment
```

The old notes also contain an image-update example using `kubectl set image ... --record`.

## Delete

```bash
kubectl delete deployments test-deployment
```

## Conceptual flow

```mermaid
flowchart LR
    D[Deployment] --> RS[ReplicaSet]
    RS --> P1[Pod]
    RS --> P2[Pod]
    RS --> P3[Pod]
```

## Review warning

CLI flags and rollout examples are retained from old notes and should be validated against the Kubernetes version used for future labs.
