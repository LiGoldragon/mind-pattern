---
type: notion
name: ethos-succession
edition: "{ Ethos First Main }"
version: 0.2.1
status: proposed
---

```mermaid
flowchart LR
    o["all the syntax in use now"] -- "started from, and changed" --> n["the new Ethos"]
    o -- "everything in it, traits too" --> n
```

### The syntax in use now

```ethos
Types
[ LockId.Integer
  LockName.String
  Lock.{ LockId LockName } ]
```

### The new Ethos

```types
LockId.Integer
LockName.Name
Lock.{ LockId LockName }
```
