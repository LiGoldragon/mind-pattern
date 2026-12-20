---
type: notion
name: ethos-succession
edition: "{ Ethos First Main }"
version: 0.2.0
status: proposed
dependencies: [notion:edition:0]
---

```mermaid
flowchart TB
    o["all the syntax in use now"] -- "takes" --> n["no edition"]
    w["an edition for it"] -. "goes to waste" .-> n
    f["{ Ethos First Main }"] -- "isolates" --> m["the modules that are about the new Ethos"]
    o -- "started from, and changed" --> f
    o -- "everything in it, traits too" --> f
    f -- "changes" --> c["type declarations are in a map; the kind of a file is in its file extension; the outer delimiter of any file is omitted"]
    f -- "makes no Nexus yet" --> x["the Nexus: a project of its own"]
    t["the seat"] -- "names one module: vision ethos" --> a["its dependencies load the rest of its edition"]
```

### The syntax in use now

```ethos
Types
[ LockId.Integer
  LockName.String
  Lock.{ LockId LockName } ]
```

### The First edition

```types
LockId.Integer
LockName.Name
Lock.{ LockId LockName }
```
