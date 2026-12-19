---
type: notion
name: edition
version: 0.3.0
status: integrated
description: For redesigns built side by side, as Ethos zero and Ethos one.
---

```ethos sketch
Types
[ Project.[ Nexus Ethos ]
  Ordinal.[ First Second Third Fourth Fifth Sixth Seventh Eighth Ninth ]
  BranchName.Name
  Edition.{ Project Ordinal BranchName } ]
```

```datom sketch
{ Ethos First Main }
```

### Which modules

```mermaid
flowchart LR
    p["Nexus and Ethos"] -- "which modules are in which edition" --> w["theirs to work out"]
```

### A version, in two parts

```mermaid
flowchart LR
    v["a module's version"] -- "its edition, where it is part of one" --> e["{ Ethos First Main }"]
    v -- "its own version" --> n["0.3.2"]
```

### Modules, grouped by edition

```mermaid
flowchart TB
    subgraph f["Ethos, First"]
        fm["{ Ethos First Main }: its modules"]
    end
    subgraph s["Ethos, Second"]
        sm["{ Ethos Second Main }: its modules"]
        sb["{ Ethos Second, a branch }: its modules"]
    end
    t["a thread"] -- "of one project, is loaded from one edition" --> sm
```

### A branch, over Main

```mermaid
flowchart LR
    t["a thread on a branch"] -- "a module the branch has its own of" --> b["the branch's"]
    t -- "every other module" --> m["Main's"]
```
