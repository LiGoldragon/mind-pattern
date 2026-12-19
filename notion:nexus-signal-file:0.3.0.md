---
type: notion
name: nexus-signal-file
edition: "{ Nexus First Main }"
version: 0.3.0
status: proposed
dependencies: [notion:nexus:2]
description: "In 0.3.0, the one piece writes a file whole or not at all, and clears what its own writing left."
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
    l["what a writing left unfinished, when its Nexus was ended"] -- "never read, never taken for the file" --> q["removed by that same piece, at the next read"]
    o["a writer of a Nexus's own, beside that piece"] -. "none: written once, for every Nexus" .-> p
```
