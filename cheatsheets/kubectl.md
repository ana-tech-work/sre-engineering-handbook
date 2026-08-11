# kubectl quick reference

**Status:** `migrated-draft`

## Pods

```bash
kubectl describe pods <pod>
kubectl logs <pod>
kubectl exec <pod> <command>
kubectl exec -it <pod> sh
kubectl port-forward <pod> <local-port>:<pod-port>
```

## Deployments

```bash
kubectl get deployments
kubectl get rs
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout restart deployment/<name>
```

## Services

```bash
kubectl get services
kubectl get svc
```

> Review command syntax against the Kubernetes version used in your environment before relying on this page operationally.
