# Linux processes

**Status:** `migrated-draft`  
**Source period:** 2023  
**Technical review:** pending

## Mental model from the legacy notes

```mermaid
flowchart TD
    Program[Program + data loaded into memory] --> Process[Process]
    Process --> Child[Child process]
    Process --> Thread[Thread]
    Thread --> Shared[Shares process memory/data/file descriptors]
```

The old notes distinguish:

- **process** — a running program and its data in memory;
- **child process** — a process created by another process;
- **thread** — execution that shares memory/data/file descriptors with its process.

## Inspecting processes

The legacy notes use:

```bash
ps
ps -eF
```

### Fields captured in the old notes

| Field | Legacy meaning |
|---|---|
| `UID` | User running the process |
| `PID` | Process identifier |
| `PPID` | Parent process identifier |
| `C` | CPU usage indicator |
| `SZ` | Process size |
| `RSS` | Resident memory |
| `PSR` | CPU core |
| `STIME` | Start time |
| `TTY` | Associated terminal |
| `TIME` | CPU time |
| `CMD` | Command |
| `LWP` | Lightweight process/thread identifier |
| `NLWP` | Number of threads |

## Process attributes captured in the notes

- PID
- open file descriptors
- signal handlers
- current working directory
- environment variables
- return code

## Common signals in the legacy material

| Signal | Code | Legacy note summary |
|---|---:|---|
| `SIGHUP` | 1 | Hangup / terminal or connection closed |
| `SIGINT` | 2 | Interrupt |
| `SIGQUIT` | 3 | Quit |
| `SIGKILL` | 9 | Unconditional termination |
| `SIGTERM` | 15 | Termination request |

## Review backlog

This page intentionally does not normalize or expand the old notes yet. Before marking it reviewed:

- verify signal descriptions and terminal shortcuts;
- verify the exact meaning of `ps -eF` fields;
- add `/proc` and process-state diagrams;
- separate "concept" from "troubleshooting processes".
