---
type: notion
name: design-handover
version: 0.6.0
status: integrated
roles: [Design]
dependencies: [intent:context-kinds:1]
description: One section, spirit first.
---

### One

```mermaid
flowchart LR
    t["a design thread"] -- "writes it whole, in place of the one before" --> h["its one handover"]
    h -- "once, in its start, and nowhere else" --> n["the thread that follows"]
```

### What it holds

```mermaid
flowchart LR
    s["the spiritual, still to land: what the master spirit wants, what he has judged"] --> h["the handover"]
    p["the psychic"] -. "none to reread" .-> h
```

```ethos sketch
Types
[ Wanted.String
  Judged.String
  Path.String
  Undrafted.{ Wanted Option<Judged> }
  File.{ Path Wanted Option<Judged> }
  OfWill.{ Will ⟦File⟧ }
  Handover.{ ⟦Undrafted⟧ ⟦OfWill⟧ } ]
```

```markdown
# His word, not yet in a draft

- What he wants. What he has judged of it.

# Will

- `path` What it says he wants. What he has judged of it.
```

### Still to land

```mermaid
flowchart LR
    d["a design thread, as it writes its handover"] -- "reads, in each file it carries" --> s["its status"]
    s -- "proposed or approved" --> k["kept in"]
    s -- "integrated" --> o["left out"]
```
