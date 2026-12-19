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
    c["a CLI, an MCP server"] <-- "datom" --> t["its translator: every word"]
    t <-- "signal" --> n["a Nexus: no string"]
    t <-- "its calls" --> w["the programs of the world"]
    n <-- "signal, greeted" --> p["a peer: another Nexus of its place"]
    n -- "the state, then each change" --> s["a subscriber"]
    mc["the meta CLI"] -- "one value, to configure it" --> n
    n -- "kept in" --> f["its Matrix file, a signal file"]
    l["its launcher"] -- "starts, and ends" --> n
    l -- "starts, and ends" --> t
```

### Each part, in a module of its own

| Part | Module |
|---|---|
| its files, as they are written | ethos-signal, ethos-matrix, ethos-emission, ethos-meta-signal |
| its translator | nexus-translator |
| an emission: how it ends, its time | nexus-emission |
| its meta | nexus-meta |
| its start, and its launcher | nexus-start |
| its place | nexus-place |
| a peer: found, greeted | nexus-peer |
| who may speak to it | nexus-reach |
| its signal file | nexus-signal-file |
| a subscription | nexus-subscription |
| the bounds of serving | nexus-bounds |
