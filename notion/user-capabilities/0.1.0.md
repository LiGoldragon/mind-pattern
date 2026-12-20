---
type: notion
name: user-capabilities
version: 0.1.0
status: proposed
dependencies: [vision:user-capabilities:0]
description: What a user turns on for themself on one node.
---

### A LocalMount, one more UserCapability

```ethos sketch
Types
[ HomePath.String
  Access.[ ReadOnly ReadWrite ]
  LocalMount.{
    Source.HomePath
    Destination.HomePath
    Access }
  UserCapability.[
    AgentStack
    CodexCandidate
    StableCodex
    NexusDevelopment
    LocalMount ] ]
```

A user's entry for one node, in the cluster data. Tentative:

```datom
{ ouranos AAAAC3NzaC1lZDI1NTE5AAAAIHEtxRF2wjSD1DzlYCW9BivOsz9X0P95msrbXvGATy/p 7FAFE190D2C749B222B249E54E5A7AD71C1BDDBD [ AgentStack CodexCandidate LocalMount.{ Code primary/Code ReadOnly } ] }
```

### A local mount

```mermaid
flowchart TB
    l["a LocalMount, in a user's entry for one node"] -- "on that node" --> s["its Source, seen at its Destination: two paths written from the user's Home"]
    s -- "by a mount, not a link" --> r["the Destination is a real path"]
```

```mermaid
flowchart TB
    h["Horizon"] -- "gives Nix, for each user on the node" --> v["each LocalMount: its two paths whole, and its Access"]
    v -- "the system mounts it, not the user's Home" --> b["a bind mount: no process runs, nothing is copied, a change made through either path is seen through both"]
    b -- "on the event that its Source and the directory around its Destination are there" --> m["mounted; its Destination, where missing, made an empty directory of the user's"]
    b -- "told to stop: at shutdown, or when its declaration is gone" --> u["unmounted at once, lazily where in use"]
```

```mermaid
flowchart TB
    a{"its Access"} -- "ReadOnly" --> r["nothing done at the Destination reaches the Source"]
    a -- "ReadWrite" --> w["the Source written through either path"]
```

```mermaid
flowchart TB
    x["a LocalMount"] -- "Horizon refuses it where" --> h["a path is empty, absolute or holds ..; one path lies inside the other; two mounts share a Destination; its Destination lies in a tree Unison keeps"]
    x -- "the system does not mount it where" --> c["a path leaves the Home through a link; its Destination holds anything"]
```
