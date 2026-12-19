---
type: notion
name: ethos-digest
version: 0.2.0
status: integrated
dependencies: [notion:ethos-signal:0, notion:ethos-meta-signal:0, notion:nexus:1]
description: What the digest of a type is, and so what the greeting of a Signal covers; in 0.2.0, a type of a layer below signal bears none.
---

### The digest of a type

```mermaid
flowchart LR
    t["a type"] -- "its declaration, as it prints" --> d["its digest"]
    t -- "each type it names, in the order written" --> n["that type's digest"]
    n --> d
    c["a type it has already entered"] -- "is named, not entered again" --> d
```

### `signal.ethos`, of the Source Nexus

```ethos
Signal
[ :nexus:[ Unobserved ] ]
[ Track.{ Repository Reference } ]
[ Tracked.Revision
  Unresolved.Integer
  Unobserved ]
[ Git.String
  Repository.String
  Reference.String
  Revision.String ]
```

### What it reaches

```mermaid
flowchart LR
    i["Input"] --> t["Track"]
    t --> a["Repository"]
    t --> b["Reference"]
    o["Output"] --> k["Tracked"]
    k --> c["Revision"]
    o --> u["Unresolved"]
    o --> v["Unobserved, brought in"]
    g["Git"] -. "reached by neither" .- i
```

### The greeting of a Signal

```mermaid
flowchart LR
    i["the digest of Input"] --> g["its greeting"]
    o["the digest of Output"] --> g
    f["the digest of a whole file, and of every contract it names"] -. "in its place" .-> g
```

### Git changes

```mermaid
flowchart LR
    c["Git, declared anew"] --> s["signal.ethos does not reach it: its greeting stays"]
    c --> m["meta.ethos reaches it: its greeting moves"]
```

```ethos
Signal
[ signal:[ Git ] ]
[ Configure.Git ]
[ Configured.Git ]
```

### A type brought in

```mermaid
flowchart LR
    u["Unobserved, of nexus"] -- "bears" --> d["its own digest, made where it is declared"]
    d --> g["the greeting of the Signal that reaches it"]
    r["the rest of nexus"] -. "no part of" .-> g
```

### A type of a layer below signal

```mermaid
flowchart LR
    s["signal"] -- "holds" --> w["what a digest is"]
    l["the layers below it: protos, datom codec"] -. "cannot bear one" .-> w
    e["a type of theirs: Error, of protos"] -- "its name stands for it" --> b["as a built-in's does"]
```

```ethos
Library
[]
[ Failure.{ :protos:Error String } ]
```
