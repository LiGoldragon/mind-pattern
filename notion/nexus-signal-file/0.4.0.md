---
type: notion
name: nexus-signal-file
edition: "{ Nexus First Main }"
version: 0.4.0
status: proposed
dependencies: [notion:nexus:2]
description: "In 0.4.0, what a writing left is cleared at the start alone, once the file is held for that Nexus's whole life."
---

### Read

```mermaid
flowchart LR
    p["one piece, in signal, beside the frame"] -- "writes the digest, then the value: reads the digest, then the value" --> f["a signal file: a Nexus's Matrix file"]
    f -- "begins with" --> g["the digest of the type it holds, as a connection begins with its greeting"]
    g -- "the Nexus's own" --> r["read"]
    g -- "any other" --> x["refused, as a peer is: the Nexus does not start"]
    b["bytes after its value"] --> x
    d["a value that will not decode, under the Nexus's own digest"] --> x
    t["read as one type, then as another, to see which fits"] -. "never" .-> f
```

### Written

```mermaid
flowchart LR
    p["that one piece"] -- "writes beside the file, then puts it in its place" --> w["the file is whole, or as it was"]
    o["a writer of a Nexus's own, beside that piece"] -. "none: written once, for every Nexus" .-> p
```

### Held, at the start

```mermaid
flowchart LR
    s["a Nexus's start"] -- "first, by that one piece" --> h["the file is held for that Nexus alone, its whole life"]
    h -- "another Nexus holds it" --> x["refused: the Nexus does not start, and has touched nothing"]
    h -- "held" --> c["what a writing left unfinished is removed, never read, never taken for the file"]
    c -- "then" --> r["the file is read"]
    l["a read while the Nexus runs"] -. "removes nothing: what stands beside the file may be its own writing" .-> c
    w["a second writer of a Matrix file"] -. "never: kept by the piece itself, and no longer by the launcher alone" .-> h
```
