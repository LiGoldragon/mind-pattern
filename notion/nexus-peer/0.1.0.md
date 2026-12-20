---
type: notion
name: nexus-peer
edition: "{ Nexus First Main }"
version: 0.1.0
status: proposed
dependencies: [notion:nexus:2, notion:nexus-place:0]
---

### Between two Nexuses

```mermaid
sequenceDiagram
    participant A as a Nexus
    participant B as another Nexus
    A->>B: one connection, dialed
    A->>B: Signal
    B-->>A: Signal, on that connection
    Note over A,B: never text
```

### A peer, found

```mermaid
flowchart LR
    b["the Place a Nexus was started with"] -- "its runtime, then the peer's name" --> a["/example/run/nexus/main/capsule.sock"]
    c["the peer's name"] -- "written once, in the peer's own contract, and brought in" --> a
    m["a path to a peer: on meta, in a contract, in the Bootstrap"] -. "none" .-> a
```

### The greeting

```mermaid
flowchart LR
    s["a Signal: its inputs, its outputs"] --> r["every type they reach, its own or brought in"]
    r -- "digested" --> g["its greeting, first on a connection"]
    g -- "a peer whose greeting differs" --> x["refused"]
    o["a type of a contract it brings from, that the Signal does not reach"] -. "no part of" .-> g
    o -- "changes" --> k["the greeting stays, and no peer moves"]
```
