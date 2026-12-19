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

### Around a Nexus

```mermaid
flowchart LR
    c["a CLI, the meta CLI, an MCP server"] <-- "datom" --> t["its translator: every word"]
    t <-- "signal" --> n["a Nexus: no string"]
    c -. "never directly" .-> n
    t <-- "its calls" --> w["the programs of the world"]
    n <-- "signal, greeted" --> p["a peer: another Nexus of its place"]
    n -- "the state, then each change" --> s["a subscriber"]
    d["its configuration, in datom"] -- "compiled, before the start" --> f["a signal archive, at a deterministic location, or several"]
    f -- "read by the Nexus, at the start" --> n
    l["its launcher"] -- "starts, and ends" --> n
    l -- "starts, and ends" --> t
```
