# Pods

**Status:** `migrated-draft`  
**Source period:** 2022  
**Technical review:** pending

## Commands preserved from the legacy notes

### Create / apply

```bash
kubectl run hello --image=adv4000/k8sphp:latest --port=80
kubectl apply -f pod.yaml
```

### Inspect / troubleshoot

```bash
kubectl describe pods hello
kubectl logs hello
kubectl exec hello date
kubectl exec -it hello sh
```

### Access

```bash
kubectl port-forward hello 7788:80
```

### Delete

```bash
kubectl delete pods hello
```

## Concepts captured in the notes

- Pod manifests use metadata and labels.
- `kubectl apply -f ...` was used in the notes as the declarative workflow.
- `describe`, `logs` and `exec` were explicitly called out as useful during troubleshooting.
- The notes emphasize that a Pod located on an unavailable server/node becomes unavailable.

## Visual operational flow

```mermaid
flowchart TD
    S[Something is wrong with a Pod]
    S --> D[kubectl describe]
    S --> L[kubectl logs]
    S --> E[kubectl exec]
    S --> P[kubectl port-forward when useful]
```

## Review backlog

- Separate Pod lifecycle concepts from command reference.
- Add status/conditions/restarts troubleshooting.
- Add requests/limits and container-level diagnostics.
- Replace course-specific image names/examples with neutral examples.
