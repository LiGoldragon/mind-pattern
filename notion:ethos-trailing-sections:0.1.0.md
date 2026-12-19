---
type: notion
name: ethos-trailing-sections
version: 0.1.0
status: integrated
dependencies: [notion:ethos-matrix:0, notion:ethos-emission:0]
description: The empty sections at the end of a file are not written.
---

```mermaid
flowchart LR
    f["a file"] -- "its sections" --> p["each at its place"]
    e["the empty ones at its end"] -- "are" --> o["omitted"]
    m["an empty one before a written one"] -- "is written" --> k["[], holding the place"]
```

### A matrix: its records, and nothing after

```ethos
Matrix
[ signal:[ Git Repository Reference Revision ] ]
[ Git
  Pins.⟦ Pin ⟧
  Pin.{ Repository Reference Revision } ]
```

### An emission that declares no type

```ethos
Emission
[ signal:[ Git Repository Reference Revision ] ]
[ Resolve.{ Git Repository Reference } ]
[ Resolution.[
    Resolved.Revision
    Unresolved.Integer ] ]
```

### A library that imports nothing: the place is held

```ethos
Library
[]
[ RowCount.Integer ]
```

### That matrix, by ethos-zero 32.2.2

```datom
Rejected.{ …/matrix.ethos { 1 7 } Conceptual.{ [ 1 ] Arity.{ 5 2 } } }
```
