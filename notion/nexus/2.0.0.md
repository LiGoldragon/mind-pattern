---
type: notion
name: nexus
edition: "{ Nexus First Main }"
version: 2.0.0
status: proposed
description: The general architecture of a Nexus.
---

### Three dialects of Ethos

```mermaid
mindmap
  root((a Nexus))
    Signal
    Matrix
    Emission
```

### The Source Nexus, tracking

```mermaid
flowchart TB
    subgraph si["Signal, input"]
        t["Track"]
    end
    subgraph em["Emission"]
        r["Resolve"]
    end
    subgraph ma["Matrix"]
        p["Pin, in Pins"]
    end
    subgraph so["Signal, output"]
        o["Tracked"]
        u["Unresolved"]
        n["Unobserved"]
    end
    t --> r
    r -- "Resolved" --> p
    p --> o
    r -- "Unresolved" --> u
    r -- "no outcome" --> n
```

### The axis

```mermaid
flowchart LR
    w["the world"] <-- "datom, calls" --> t["its translator: all the string logic"]
    t <-- "signal" --> n["a Nexus: no string logic"]
    n <-- "signal" --> p["a peer"]
```

### The world's side

```mermaid
flowchart LR
    c["a CLI, the meta CLI, an MCP server"] <-- "datom" --> t["its translator"]
    w["the programs of the world"] <-- "its calls" --> t
    c -. "never directly" .-> n["a Nexus"]
```

### The signal side

```mermaid
flowchart LR
    n["a Nexus"] <-- "signal, greeted" --> p["a peer: another Nexus of its place"]
    n -- "the state, then each change" --> s["a subscriber"]
```

### The start

```mermaid
flowchart LR
    d["its configuration, in datom"] -- "compiled, before the start" --> f["a signal archive, at a deterministic location, or several"]
    f -- "read, at the start" --> n["a Nexus"]
    l["its launcher"] -- "starts, and ends" --> n
    l -- "starts, and ends" --> t["its translator"]
```
