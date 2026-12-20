---
type: notion
name: edition
version: 0.4.0
status: proposed
description: For redesigns built side by side, as Ethos zero and Ethos one.
---

```ethos sketch
Types
[ Project.Name
  Ordinal.[ First Second Third Fourth Fifth Sixth Seventh Eighth Ninth ]
  BranchName.Name
  Edition.{ Project Ordinal BranchName } ]
```

```datom sketch
{ Ethos First Main }
{ Nexus First Main }
```

### A version, in two parts

```mermaid
flowchart LR
    v["a module's version"] -- "its edition, where it is part of one" --> e["{ Ethos First Main }"]
    v -- "its own version" --> n["0.3.2"]
```

### No edition

```mermaid
flowchart LR
    p["what came before a project's first edition"] -- "takes" --> n["no edition"]
    m["a module with no edition"] -- "is of" --> o["the old version"]
```

### A thread

```mermaid
flowchart LR
    t["a thread"] -- "is of" --> p["one project"]
    t -- "is loaded from" --> e["one edition of it"]
```

### A branch, over Main

```mermaid
flowchart LR
    t["a thread on a branch"] -- "a module the branch has its own of" --> b["the branch's"]
    t -- "every other module" --> m["Main's"]
```
