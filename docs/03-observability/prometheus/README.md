# Prometheus

**Status:** `rewrite`

The legacy Prometheus area contains two child pages:

1. Fundamentals
2. Concepts

The currently retrieved parent page does not contain the detailed content of those child pages, so v0.1 preserves only the intended structure and does not fill missing technical material from general knowledge.

## Planned structure

```text
prometheus/
├── fundamentals.md
├── concepts.md
├── promql/
├── alerting/
└── troubleshooting/
```

## Intended visual approach

Future pages should prefer metric lifecycle diagrams, label/cardinality tables, PromQL examples with expected shapes, alert → evidence → runbook links, and troubleshooting decision trees.
