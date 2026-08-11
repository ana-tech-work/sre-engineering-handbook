# Migration Plan

## Objective

Transform the old Notion knowledge base into a long-lived engineering handbook rather than performing a 1:1 export.

## Migration states

| State | Meaning |
|---|---|
| `migrated-draft` | Content moved into the new structure but not technically reviewed |
| `reviewed` | Content checked for technical correctness and current relevance |
| `rewrite` | Useful source material exists, but it should be substantially rewritten |
| `merge` | Several old pages should become one handbook page |
| `archive` | Learning/history material worth preserving but not part of the active handbook |
| `skip` | Obsolete, duplicate or low-value material |

## v0.1 migrated areas

- Linux / Unix: basic commands, processes
- Networking: fundamentals, OSI/TCP-IP outline
- Kubernetes: architecture overview, etcd, pods, deployments, services, ingress, Helm placeholder
- Prometheus: section index
- Quick-reference cheat sheets
- Content templates

## Important migration rule

Old notes were created mostly in 2022–2023 and may contain outdated CLI flags or API versions, course examples, external images with unclear provenance, external links/videos, copied snippets whose original authorship is unclear, and statements that require technical re-validation.

For that reason, **migration does not equal verification**.

## Images

Notion-hosted images were not copied into this repository in v0.1.

Reasons:

1. Notion file URLs are temporary/signed.
2. Some images may originate from courses or external sources.
3. Source ownership is not consistently recorded.
4. The new handbook should prefer diagrams-as-code where practical.

Target replacement:

```text
legacy image
    ↓
understand the model
    ↓
redraw as Mermaid / D2 / PlantUML
    ↓
review
    ↓
commit source + rendered result if needed
```

## Suggested next migration order

1. Linux filesystems and storage
2. systemd / systemctl
3. SSH
4. Docker
5. Kubernetes remaining architecture notes
6. Prometheus fundamentals and concepts
7. Bash / awk
8. Git
9. Ansible
10. OpenShift
11. ELK / Loki
12. CI/CD / Jenkins
13. Certificates
14. Cloud notes
15. Old training/exam material → archive

See [`sources/notion-inventory.md`](sources/notion-inventory.md).
