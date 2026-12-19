---
type: notion
name: nexus-reach
version: 0.2.0
status: proposed
dependencies: [notion:nexus:1, notion:translator:0]
description: Who may speak to a Nexus, and how a Nexus knows a peer.
---

### Who may speak

```mermaid
flowchart LR
    h["the host: its users, its file modes"] -- "settles who can reach" --> p["the place's runtime directory: its user's alone, 0700, made so at each start"]
    p -- "holds" --> s["every socket of the Nexus and of its translator"]
    s -- "whoever reaches one" --> a["is answered: nobody is kept out"]
    l["the nexus library"] -. "keeps no refusal: ends no connection unanswered, refuses no subscription" .-> a
```

### No caller in a signal

```mermaid
flowchart LR
    c["a CLI, an MCP server"] -- "datom" --> t["the translator"]
    t -- "the signal, no Caller with it" --> n["the Nexus"]
    d["a Nexus that dials"] -- "the signal, no Caller with it" --> n
    n -- "where it must tell one direct peer from another" --> k["the connection's own credentials, from the kernel: its user, its process"]
    k -- "matched to" --> b["a peer set on meta"]
    k -- "the kernel names none" --> q["a peer not known: served as any other, and matched to no peer set on meta"]
    b -- "what the Nexus then does" --> o["its own: an output of its Signal, never silence"]
    q --> o
```

### What the Caller decided

| What the Caller decided | What decides it |
|---|---|
| a caller through the translator is the Nexus's own user | the place, its user's alone |
| a direct peer is the peer set on meta | the connection's own credentials |
| a direct peer declares what the kernel already says | nothing: gone |
