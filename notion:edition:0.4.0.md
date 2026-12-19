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
```

### A version, in two parts

```mermaid
flowchart LR
    v["a module's version"] -- "its edition, where it is part of one" --> e["{ Ethos First Main }"]
    v -- "its own version" --> n["0.3.2"]
```

### Each edition, its modules

```mermaid
flowchart TB
    subgraph a["{ Ethos First Main }"]
        am["its modules"]
    end
    subgraph b["{ Ethos Second Main }"]
        bm["its modules"]
    end
    subgraph c["{ Ethos Second Trial }"]
        cm["its modules"]
    end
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
