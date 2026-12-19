---
type: notion
name: nexus-place
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2, notion:nexus-start:0]
---

### A place, shared

```mermaid
flowchart TB
    p["a place, named once for every Nexus at it: main, next"] --> r["its runtime directory"]
    p --> s["its state directory"]
    r -- "each Nexus's four sockets, named after it" --> k["source.sock, source-meta.sock, source-translator.sock, source-meta-translator.sock"]
    s -- "each Nexus's one signal file, its Matrix, named after it" --> f["source-matrix.signal"]
    w["what follows the Nexus's name"] -- "written once, in the nexus library, the same for every Nexus" --> k
    w --> f
    n["a directory of one Nexus's own"] -. "none: each makes and removes only its own, inside" .-> p
```
