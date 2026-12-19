---
type: notion
name: ethos-matrix
edition: "{ Ethos First Main }"
version: 0.1.0
status: integrated
topic: ethos
dependencies: [notion:ethos-signal:0, notion:ethos-meta-signal:0]
description: The matrix file of a Nexus, in the syntax that runs now.
---

### A matrix file

```mermaid
flowchart LR
    f["matrix.ethos"] -- "first" --> i["its imports"]
    f -- "second" --> r["its records: what the Nexus remembers"]
    f -- "third, fourth, fifth" --> x["written empty: what stands between signal and matrix is written by hand"]
    i -- "bring in" --> s["the types of its signal"]
    r -- "are made of" --> s
```

### `matrix.ethos`, of the Source Nexus

```ethos
Matrix
[ signal:[ Git Repository Reference Revision ] ]
[ Git
  Pins.⟦ Pin ⟧
  Pin.{ Repository Reference Revision } ]
[]
[]
[]
```

### Pins, as data

```datom
[ { «https://example.org/ethos.git» main 4f2a9c1 } ]
```

### Where each record comes from, and goes

```mermaid
flowchart LR
    m["meta: Configure, with a Git"] -- "kept as" --> g["Git"]
    t["signal: Track, once resolved"] -- "kept as" --> p["a Pin, in Pins"]
    g --> e["an emission carries it out: Resolve"]
    p --> o["an output is read from it: Tracked"]
```

### Declared once

```mermaid
flowchart LR
    t["Repository"] -- "declared" --> s["once, in signal.ethos"]
    t -- "named" --> m["in matrix.ethos"]
    t -- "named" --> e["in emission.ethos"]
```
