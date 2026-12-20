---
type: notion
name: nexus-simplicity
version: 0.1.0
status: proposed
description: A Nexus is a simple tool.
---

### An operation

```mermaid
flowchart LR
    o["an operation of a Nexus"] -- "does" --> t["the one thing it is called for"]
    e["an edit"] -- "changes" --> i["what is in the Nexus, and that alone"]
```

### What follows an edit

```mermaid
sequenceDiagram
    participant T as a thread
    participant N as the Nexus
    participant F as the files outside it
    T->>N: an edit
    T->>N: another operation, by standard protocol
    N->>F: what that operation writes
```

### What a Nexus does

```mermaid
flowchart LR
    w["the master spirit's word"] -- "alone adds to" --> b["what a Nexus does"]
```
