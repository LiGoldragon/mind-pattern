---
type: notion
name: usage-balance
version: 0.2.0
status: proposed
roles: [Direction]
description: OpenAI is used as Claude is.
---

### The heartbeat

```mermaid
sequenceDiagram
    participant H as the heartbeat
    participant C as Claude
    participant O as OpenAI
    participant D as Direction System
    loop every three hours by default, faster when the master spirit says so
        H->>C: checks the usage
        H->>O: checks the usage
        H->>D: a report of both
        Note over D: decides
    end
```

### What is decided

```mermaid
flowchart LR
    g["the usage is good"] -- "the heartbeat decides" --> n["nothing is done: usage is not spent just to keep using"]
    u["one of the two is underused"] -- "Direction System ramps up" --> r["its threads' work on it"]
    u -- "and switches" --> s["some threads to it"]
```

### Implementing

```mermaid
flowchart LR
    i["implementing"] -- "runs on" --> s["Sol, at high or extra high effort"]
```
