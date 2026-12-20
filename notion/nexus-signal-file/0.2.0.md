---
type: notion
name: nexus-signal-file
edition: "{ Nexus First Main }"
version: 0.2.0
status: proposed
dependencies: [notion:nexus:2]
description: "In 0.2.0, a value that will not decode is refused as the others are."
---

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
