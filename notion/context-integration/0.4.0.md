---
type: notion
name: context-integration
version: 0.4.0
status: proposed
---

### Its status

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Proposed: amended in place
    Proposed --> Refused: the master spirit refuses
    Proposed --> Approved: the master spirit approves
    Approved --> Integrated: it is integrated
    Proposed --> Integrated: it lands as Notion
    Integrated --> Disintegrated: it is disintegrated from all
```

### Written in its file

```mermaid
flowchart LR
    h["the thread that hears the master spirit's word on it"] -- "writes" --> s["its status, in its file"]
    i["the thread that integrates it"] -- "writes" --> s
    s -- "read by" --> d["its design thread, before it changes the draft"]
```

### Landed as Notion

```mermaid
flowchart LR
    p["a proposal, landed as Notion"] -- "the thread that lands it changes, in its file" --> t["its type, to notion"]
```

### Made Will

```mermaid
flowchart TB
    w["the master spirit says a Notion becomes Will"] --> q{"which kind of Will"}
    q -- "he names one" --> n["the kind he names"]
    q -- "its module stands as Vision or Intent" --> k["the kind it stands as"]
    q -- "by default" --> v["Vision"]
    n --> t["its type, in its file"]
    k --> t
    v --> t
```

### Its file

```mermaid
flowchart LR
    p["proposed"] --> s["the file stays"]
    r["refused"] --> s
    a["approved"] --> s
    i["integrated"] --> s
    d["disintegrated"] --> s
    s --> h["history"]
```

### Integrated

```mermaid
flowchart TB
    d["integrate it"] -- "all of it" --> l["the module at its head"]
    d -- "a part" --> p["the part its notice names"]
```

### Disintegrated

```mermaid
flowchart TB
    d["disintegrate it"] -- "from all" --> a["out of what every thread loads"]
    d -- "from some" --> p["out of what the threads its notice names load"]
```

### No word on it

```mermaid
flowchart LR
    n["no word on it"] --> k["stays proposed"]
    k --> h["in the handover: not commented on"]
```
