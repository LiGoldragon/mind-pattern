---
type: notion
name: user-capabilities
version: 0.3.0
status: proposed
description: What a user turns on for themself on one node.
---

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
    LocalMount ]
  UserPubKey.{
    NodeName
    SshPubKey
    Keygrip
    ⟦ UserCapability ⟧ } ]
```

### A local mount, an option of the user's entry for one node

```mermaid
flowchart TB
    e["a user's entry for one node, in the cluster data"] -- "none, one or many: each a LocalMount among its capabilities" --> l["a LocalMount: a directory of the user's Home, seen at another place in the same Home"]
    l -- "the user chooses" --> a["its Access: ReadOnly or ReadWrite"]
    e -- "no LocalMount" --> n["nothing is mounted"]
```

A user's entry for one node, two mounts, the names an example:

```datom
{ ouranos
  AAAAC3NzaC1lZDI1NTE5AAAAIHEtxRF2wjSD1DzlYCW9BivOsz9X0P95msrbXvGATy/p
  7FAFE190D2C749B222B249E54E5A7AD71C1BDDBD
  [ AgentStack
    CodexCandidate
    LocalMount.{ Code primary/Code ReadWrite }
    LocalMount.{ Music media/Music ReadOnly } ] }
```

### From the cluster data to the mount

```mermaid
flowchart TB
    c["the cluster data: the user's LocalMounts on the node"] -- "read and checked by" --> h["Horizon"]
    h -- "gives Nix, for each user on the node" --> v["each mount: its two paths whole, and whether it is writable"]
    v -- "the system mounts it, not the user's Home" --> b["a bind mount: no process runs, nothing is copied, a change made through either path is seen through both"]
    b -- "on the event that its Source and the directory around its Destination are there" --> m["mounted; its Destination, where missing, made an empty directory of the user's"]
    b -- "told to stop: at shutdown, or when its declaration is gone" --> u["unmounted at once, lazily where in use"]
```

What Nix receives, tentative:

```json
{
  "user": {
    "localMounts": [
      { "source": "/home/li/Code", "destination": "/home/li/primary/Code", "writable": true },
      { "source": "/home/li/Music", "destination": "/home/li/media/Music", "writable": false }
    ]
  }
}
```

### Its Access

```mermaid
flowchart TB
    a{"its Access, the user's choice"} -- "ReadOnly" --> r["nothing done at the Destination reaches the Source"]
    a -- "ReadWrite" --> w["the Source written, and deleted, through either path"]
```

### Refused, or not mounted

```mermaid
flowchart TB
    x["a LocalMount"] -- "Horizon refuses it where" --> h["a path is empty, absolute or holds ..; one path lies inside the other; two mounts share a Destination; its Destination lies in a tree Unison keeps"]
    x -- "the system does not mount it where" --> c["a path leaves the Home through a link; its Destination holds anything"]
```
