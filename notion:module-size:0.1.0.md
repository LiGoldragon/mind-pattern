---
type: notion
name: module-size
version: 0.1.0
status: proposed
roles: [Design]
description: So that a module stays easy to review and to maintain.
---

### The gauge

```mermaid
flowchart LR
    m["a module"] -- "a rough gauge of its size" --> g["twelve blocks: each a chart, a table or a piece of code"]
    g -- "at that size" --> b["it is broken up"]
```

### Broken up

```mermaid
flowchart TB
    b["a module at the gauge"] --> h["a high-level module: the view of the whole, naming its parts"]
    b --> p["a module of its own for each part: the detailed view of that part"]
```
